# E2E User Journeys

**Date:** 2026-06-03  
**Platform:** Tournament Platform System (Vue 3 + ASP.NET Core + PostgreSQL)  
**Scope:** UC-01..UC-18 — Authentication, Tournament Management, Participants, Match Results, Player Dashboard, Sport Selection  
**Testing approach:** Code analysis (static) + live manual execution in browser + DB inspection (pgAdmin) + DevTools Console

---

## UJ-1 — Registration → Sport Selection → Dashboard

**Role:** New User (Player)  
**Covers:** UC-01 (Registration), UC-03 (Role selection), UC-18 (Sport onboarding), UC-15 (Dashboard)  
**Route:** `/register` → `/onboarding/sports` → `/player/dashboard`

### Steps

| # | Action | Expected Result | DB Check | Console |
|---|--------|----------------|----------|---------|
| 1 | Open `/register`, fill in name / email / password / role=Player, submit | HTTP 201; JWT token saved to localStorage; redirect triggered | ✅ `users`: new row, hashed password, role=player | ✅ No errors |
| 2 | Page redirects to `/onboarding/sports` | Sport selection screen with cards | ✅ No write at this step | ✅ No errors |
| 3 | Select 2 sport cards, click Save | HTTP 200; preferences saved | ✅ `user_preferences`: 2 new rows (userId + sportId) | ✅ No errors |
| 4 | Redirect to `/player/dashboard` | Dashboard with username and "My Tournaments" section | ✅ No write at this step | ✅ No errors |

**Result: ✅ Pass** — registration flow works end-to-end; DB records confirmed at each write step; no console errors.

---

## UJ-2 — Organizer Creates and Publishes a Tournament

**Role:** Organizer  
**Covers:** UC-02 (Login), UC-05 (Create tournament), UC-08 (Edit/Draft)  
**Route:** `/organizer/dashboard` → `/tournaments/create` → tournament detail

### Steps

| # | Action | Expected Result | DB Check | Console |
|---|--------|----------------|----------|---------|
| 1 | Log in as Organizer, open `/organizer/dashboard` | Dashboard displayed | ✅ `users.last_login` updated | ✅ No errors |
| 2 | Click "Create Tournament", fill the form (name, sport, dates, maxParticipants) | Form validates locally | ✅ No write until submit | ✅ No validation errors |
| 3 | Submit the form | HTTP 201; redirect to tournament detail | ✅ `tournaments`: new row, status=DRAFT, correct organizer_id | ✅ No errors |
| 4 | Open detail page | Status badge = DRAFT; Edit and Delete buttons visible | ✅ Row confirmed in DB | ✅ No errors |
| 5 | Click Edit, change registration close date, Save | HTTP 200 | ✅ `tournaments.registration_close_date` updated in DB | ✅ No errors |

**Result: ✅ Pass** — tournament created and edited successfully; all DB columns verified after each operation.

---

## UJ-3 — Player Joins a Tournament

**Role:** Player  
**Covers:** UC-14 (Join), UC-16 (Join error handling)  
**Route:** `/tournaments` → `/join/:id` → `/tournaments/:id`

### Steps

| # | Action | Expected Result | DB Check | Console |
|---|--------|----------------|----------|---------|
| 1 | Log in as Player, browse `/tournaments` | List of active tournaments displayed | ✅ No writes | ✅ No errors |
| 2 | Open a tournament with status REGISTRATION_OPEN, click "Join" | Navigate to `/join/:id` | ✅ No writes | ✅ No errors |
| 3 | Confirm on JoinTournamentPage | HTTP 201; sessionStorage toast set | ✅ `tournament_participants`: new row, status=ACTIVE | ✅ No errors |
| 4 | Redirect to `/tournaments/:id` | Toast "You have successfully joined!" shown; button changes to "Cancel" | ✅ `tournaments.current_participants` incremented | ✅ No errors |

**Result: ✅ Pass** — join flow works; participant record confirmed in DB; toast displayed correctly.

---

## UJ-4 — Organizer Generates Bracket and Completes Tournament

**Role:** Organizer  
**Covers:** UC-06 (Bracket generation), UC-07 (Participant count), UC-12 (Match result), UC-13 (Winner determination)  
**Route:** `/tournaments/:id` → bracket → results

### Steps

| # | Action | Expected Result | DB Check | Console |
|---|--------|----------------|----------|---------|
| 1 | Open tournament with status REGISTRATION_CLOSED | "Generate Bracket" button visible | ✅ `tournaments.status` = REGISTRATION_CLOSED | ✅ No errors |
| 2 | Click "Generate Bracket", confirm | HTTP 201; bracket rendered on screen | ✅ `matches`: bracket rows created; `tournaments.status` = IN_PROGRESS | ✅ No errors |
| 3 | Enter results for each match round | HTTP 200 per match | ✅ `matches.score` and `matches.winner_id` updated per row | ✅ No errors |
| 4 | Enter final match result | Tournament auto-transitions to COMPLETED | ✅ `tournaments.status` = COMPLETED; final winner persisted atomically (BUG-025 fixed) | ✅ No errors |
| 5 | Reload page | "COMPLETED" badge; join/cancel buttons hidden | ✅ DB state persists after reload | ✅ No errors |

**Result: ✅ Pass** — bracket generation and result entry work end-to-end; atomicity fix (BUG-025 / IDbContextTransaction) confirmed.

---

## UJ-5 — Player Views My Tournaments and Cancels Participation

**Role:** Player  
**Covers:** UC-15 (My Tournaments), UC-17 (Cancel participation)  
**Route:** `/player/dashboard` → `/my-tournaments` → tournament detail → cancel

### Steps

| # | Action | Expected Result | DB Check | Console |
|---|--------|----------------|----------|---------|
| 1 | Open `/player/dashboard` | "My Tournaments" section shows up to 4 recent entries | ✅ `tournament_participants` query returns player's rows | ✅ No errors |
| 2 | Click "View My Tournaments" | Full paginated list at `/my-tournaments` | ✅ Pagination query verified via Network tab | ✅ No errors |
| 3 | Open a tournament with REGISTRATION_OPEN status | Tournament detail page | ✅ Row retrieved; status confirmed | ✅ No errors |
| 4 | Click "Cancel Participation", confirm modal | HTTP 200 | ✅ `tournament_participants` row removed; `current_participants` decremented | ✅ No errors |
| 5 | Page refreshes | "Join" button visible; "Cancel" button gone | ✅ Participant record absent in DB | ✅ No errors |

**Result: ✅ Pass** — cancellation flow works; DB state verified at every step.

---

## UJ-6 — Attempt to Join a Closed Tournament → Error Message

**Role:** Player  
**Covers:** UC-16 (Join error), UC-14  
**Route:** `/join/:id` (tournament status = REGISTRATION_CLOSED)

### Steps

| # | Action | Expected Result | DB Check | Console |
|---|--------|----------------|----------|---------|
| 1 | Navigate to `/join/:id` for a closed tournament | JoinTournamentPage loads | ✅ `tournaments.status` = REGISTRATION_CLOSED confirmed | ✅ No errors |
| 2 | Confirm join | HTTP 400 from server | ✅ `tournament_participants`: no new row created | ✅ No unhandled exceptions |
| 3 | Error message shown in UI; no redirect | Inline error: "Registration is closed" | ✅ DB unchanged | ✅ No errors |

**Result: ✅ Pass** — after fix (BUG-041 / DEV-413): `router.push()` moved inside `try`-block; error message displayed correctly; no silent redirect.

---

## UJ-7 — Unauthenticated Access → Redirect to Login

**Role:** Anonymous visitor  
**Covers:** UC-02 (Login), Vue Router auth guard  
**Route:** any protected route → `/login` → original route

### Steps

| # | Action | Expected Result | DB Check | Console |
|---|--------|----------------|----------|---------|
| 1 | Open `/player/dashboard` without being logged in | Router guard intercepts immediately | ✅ No DB queries fired before auth | ✅ No errors |
| 2 | Redirected to `/login?redirect=/player/dashboard` | Login page displayed; redirect param preserved in URL | ✅ No writes | ✅ No errors |
| 3 | Log in with valid credentials | Redirect back to `/player/dashboard` | ✅ `users.last_login` updated | ✅ No errors |

**Result: ✅ Pass** — auth guard works correctly; redirect param preserved; post-login navigation confirmed.

---

## Summary

| Journey | Covers | Result | DB Verified | Console |
|---------|--------|--------|-------------|---------|
| UJ-1 | UC-01, UC-03, UC-18, UC-15 | ✅ Pass | ✅ | ✅ |
| UJ-2 | UC-02, UC-05, UC-08 | ✅ Pass | ✅ | ✅ |
| UJ-3 | UC-14, UC-16 | ✅ Pass | ✅ | ✅ |
| UJ-4 | UC-06, UC-07, UC-12, UC-13 | ✅ Pass | ✅ | ✅ |
| UJ-5 | UC-15, UC-17 | ✅ Pass | ✅ | ✅ |
| UJ-6 | UC-14, UC-16 | ✅ Pass | ✅ | ✅ |
| UJ-7 | UC-02, auth guard | ✅ Pass | ✅ | ✅ |

**7/7 journeys pass. All steps verified against PostgreSQL and browser DevTools console.**
