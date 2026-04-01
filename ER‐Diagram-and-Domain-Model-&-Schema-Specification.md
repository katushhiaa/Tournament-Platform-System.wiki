```mermaid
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
        int id PK
        string name UK
        string description
        boolean is_active
    }

    USER {
        int id PK
        string full_name
        string password_hash
        boolean is_organizer
        int account_state_id FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "nullable"
    }

    USER_DETAILS {
        int id PK
        int user_id FK "unique"
        string email
        date date_of_birth
        timestamp created_at
        timestamp updated_at
    }

    USER_PHONE {
        int id PK
        int user_id FK
        string phone_number
        timestamp created_at
        timestamp deleted_at "nullable, hard-delete on user soft-delete"
    }

    TOURNAMENT_THEME {
        int id PK
        string name UK
    }

    TOURNAMENT {
        int id PK
        string name
        int organizer_id FK "nullable after user delete"
        int theme_id FK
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
        int id PK
        string name
        int tournament_id FK
        boolean is_disqualified "default: false, immutable"
        timestamp created_at
        timestamp updated_at
        "UK: (name, tournament_id)"
    }

    USER_TEAM {
        int id PK
        int user_id FK
        int team_id FK
        timestamp created_at
        "UK: (user_id, team_id), immutable membership, cascade hard-delete with team"
    }

    MATCH {
        int id PK
        int tournament_id FK
        int team_a_id FK
        int team_b_id FK
        int winner_id FK "nullable, one of team_a_id or team_b_id"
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