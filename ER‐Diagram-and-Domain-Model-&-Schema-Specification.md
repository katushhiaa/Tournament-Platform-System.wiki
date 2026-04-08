```mermaid
erDiagram
    erDiagram
    ACCOUNT_STATE ||--o{ USER : has
    USER ||--o{ TOURNAMENT : organizes
    USER ||--o{ USER_TEAM : "participates in"
    USER ||--|| USER_DETAILS : has
    USER ||--o{ USER_PHONE : has
    TOURNAMENT ||--|| TOURNAMENT_THEME : "belongs to"
    TOURNAMENT ||--o{ TEAM : contains
    TOURNAMENT ||--o{ MATCH : generates
    TEAM ||--o{ MATCH : "plays as Team A"
    TEAM ||--o{ MATCH : "plays as Team B"
    TEAM ||--o{ MATCH : "wins"

    ACCOUNT_STATE {
        uuid id PK
        string name UK
        string description
        boolean is_active
    }

    USER {
        uuid id PK
        string full_name
        string password_hash
        boolean is_organizer
        uuid account_state_id FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "nullable"
    }

    USER_DETAILS {
        uuid id PK
        uuid user_id FK "unique"
        string email
        date date_of_birth
        timestamp created_at
        timestamp updated_at
    }

    USER_PHONE {
        uuid id PK
        uuid user_id FK
        string phone_number
        timestamp created_at
        timestamp deleted_at "nullable, hard-delete on user soft-delete"
    }

    TOURNAMENT_THEME {
        uuid id PK
        string name UK
    }

    TOURNAMENT {
        uuid id PK
        string name
        uuid organizer_id FK "nullable after user delete"
        uuid theme_id FK
        int max_teams
        string background_img "URL to background image"
        timestamp start_date
        timestamp registration_deadline
        timestamp end_date
        string description
        string conditions
        string status "REGISTRATION_OPEN, REGISTRATION_CLOSED, IN_PROGRESS, COMPLETED"
        timestamp created_at
        timestamp updated_at
    }

    TEAM {
        uuid id PK
        string name
        uuid tournament_id FK "ON DELETE CASCADE"
        boolean is_disqualified "default: false"
        timestamp created_at
        timestamp updated_at
        "UK: (name, tournament_id)"
    }

    USER_TEAM {
        uuid id PK
        uuid user_id FK
        uuid team_id FK
        timestamp created_at
        "UK: (user_id, team_id), immutable membership, cascade hard-delete with team"
    }

    MATCH {
        uuid id PK
        uuid tournament_id FK
        uuid team_a_id FK
        uuid team_b_id FK "nullable"
        uuid winner_id FK "nullable, one of team_a_id or team_b_id"
        int level "0=finals, -1=3rd place, 1,2,3...=earlier rounds"
        int order_number "position in level"
        timestamp start_date
        int team_a_score "default: 0"
        int team_b_score "default: 0"
        boolean is_valid "default: true, immutable"
        timestamp created_at
        timestamp updated_at
        "UK: (tournament_id, level, order_number)"
    }
```

# Tournament Platform - Design Documentation

## Architecture Decisions

| Decision | Rationale | Implementation |
|----------|-----------|-----------------|
| **Account State as Table** | Lookup table pattern (like TournamentTheme) for flexibility and normalization | `account_state` table with foreign key in `user` |
| **User Soft Delete** | Audit trail + GDPR compliance (clean PII) | `deleted_at` timestamp, hard-delete UserDetails & UserPhone |
| **Team Tournament-Scoped** | Teams exist only within tournaments, prevents cross-tournament confusion | Foreign key `tournament_id` in `team`, cascades on tournament delete |
| **Match Immutability** | Historical record preservation, prevent accidental data loss | `is_valid` BOOLEAN, triggers prevent deletion, only mark invalid |
| **Team Immutability** | Historical record, prevents orphaning matches | `is_disqualified` BOOLEAN, triggers prevent deletion |
| **Winner Manual Set** | Server-level control over tie handling and override logic | `winner_id` nullable FK, validation: `winner_id IN (team_a_id, team_b_id)` |
| **Match Level & Order** | Single elimination bracket representation | Level: 0=final, -1=3rd place, 1,2,3...=earlier rounds; Order: position in level |
| **User-Phone Multiple** | Support multiple phone numbers per user | Separate `user_phone` table with cascade hard-delete |
| **User-Details Optional** | Allow delayed profile completion | Nullable fields, can be NULL in `user_details` |
| **Status Enum** | Tournament lifecycle tracking | `tournament_status` ENUM type with 4 states |
| **Immutable Membership** | Historical record of team participation | User cannot leave team, relationship persists post-tournament |
| **Password Hash Field** | Security best practice | `password_hash` VARCHAR instead of plain `password` |
| **Audit Trails** | Track creation/modification | `created_at`, `updated_at` on User, Tournament, and related entities |
| **Unique Constraints** | Data integrity | Team name unique per tournament, Match position unique per tournament, User email unique |
| **Strategic Indexes** | Query performance optimization | Indexes on FKs, status, dates, and common filter fields only |

---

## Nullability Rules

| Field | Nullable | Reason |
|-------|----------|--------|
| `user_details` | ✅ YES | Users can complete profile later |
| `user_phone` | ✅ YES | Phone is optional (emails only acceptable) |
| `user.organizer_id` (in tournament) | ✅ YES | Soft delete sets to NULL (soft orphan) |
| `match.winner_id` | ✅ YES | Ties handled server-level, winner set manually |
| `tournament.registration_deadline` | ❌ NO | Defaults to `start_date` if not provided |
| `match.start_date` | ✅ YES | Can be scheduled later |
| `user.deleted_at` | ✅ YES | NULL if active, timestamp if soft-deleted |
| `user_phone.deleted_at` | ✅ YES | NULL if active, timestamp if soft-deleted |

---

## Delete Cascade Behavior


User (soft delete)
├── Set organizer_id = NULL in tournaments
├── Hard-delete user_details (GDPR)
├── Hard-delete user_phone (GDPR)
└── Keep user_team (historical)

Tournament (delete)
├── Cascade delete teams
├── Cascade delete matches
└── Keep user_team history

Team (cannot delete)
├── Mark is_disqualified = true instead
└── Keep matches & user_team history

Match (cannot delete)
├── Mark is_valid = false instead
└── Keep score history

User-Team (cannot delete)
└── Keep permanent history


---

## Validation & Constraints

| Constraint | Type | Enforced Where |
|-----------|------|-----------------|
| `registration_deadline <= start_date` | CHECK | Database + Application |
| `end_date >= start_date` | CHECK | Database |
| `team_a_id != team_b_id` | CHECK | Database |
| `winner_id IN (team_a_id, team_b_id)` | CHECK | Database |
| `(name, tournament_id)` unique in team | UNIQUE | Database |
| `(user_id, team_id)` unique in user_team | UNIQUE | Database |
| `(tournament_id, level, order_number)` unique in match | UNIQUE | Database |
| Team/Match deletion prevention | TRIGGER | Database |
| User soft delete cascades | TRIGGER | Database |
| Password strength, score logic, tie handling | Application | Server |

---

## Query Performance Indexes

### Foreign Key Lookups (Standard)
```sql
CREATE INDEX idx_user_account_state_id ON "user"(account_state_id);
CREATE INDEX idx_tournament_organizer_id ON tournament(organizer_id);
CREATE INDEX idx_tournament_theme_id ON tournament(theme_id);
CREATE INDEX idx_team_tournament_id ON team(tournament_id);
CREATE INDEX idx_match_tournament_id ON match(tournament_id);
CREATE INDEX idx_match_team_a_id ON match(team_a_id);
CREATE INDEX idx_match_team_b_id ON match(team_b_id);
CREATE INDEX idx_match_winner_id ON match(winner_id);
```

### Common Filters
```sql
CREATE INDEX idx_user_is_organizer ON "user"(is_organizer);
CREATE INDEX idx_user_deleted_at ON "user"(deleted_at);
CREATE INDEX idx_tournament_status ON tournament(status);
CREATE INDEX idx_team_is_disqualified ON team(is_disqualified);
CREATE INDEX idx_match_is_valid ON match(is_valid);
```

### Searches
```sql
CREATE INDEX idx_user_details_email ON user_details(email);
CREATE INDEX idx_user_phone_phone_number ON user_phone(phone_number);
```


## Key Design Patterns Used

1. **Soft Delete Pattern** → User with audit trail
2. **Lookup Table Pattern** → AccountState, TournamentTheme
3. **Immutability Pattern** → Teams, Matches (mark invalid/disqualified instead of delete)
4. **Junction Table Pattern** → User-Team (many-to-many)
5. **Scoped Entity Pattern** → Team (scoped to tournament)
6. **Cascade Delete Pattern** → Tournament → Teams → Matches
7. **Audit Trail Pattern** → created_at, updated_at timestamps
8. **GDPR Compliance Pattern** → Hard-delete PII on user soft-delete
