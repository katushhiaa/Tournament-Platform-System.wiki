## UI Traceability — Зв'язок User Stories з компонентами

Документ підтверджує відповідність між User Stories проекту та конкретними файлами компонентів клієнтської частини.

### Створення та налаштування турніру

| User Story | Компоненти | Сторінка |
|---|---|---|
| DEV-88 — Як організатор, я хочу створити турнір | `CreateTournamentForm.vue` | `CreateTournamentPage.vue` |
| DEV-90 — Як організатор, я хочу вказати кількість учасників | `CreateTournamentForm.vue` | `CreateTournamentPage.vue` |
| DEV-93 — Як організатор, я хочу зберегти турнір | `CreateTournamentForm.vue`, `EditTournamentForm.vue` | `CreateTournamentPage.vue`, `EditTournamentPage.vue` |

### Управління учасниками

| User Story | Компоненти | Сторінка |
|---|---|---|
| DEV-98 — Як організатор, я хочу додати учасника | `AddPlayersModal.vue`, `TournamentParticipants.vue` | `ViewTournament.vue` |
| DEV-99 — Як організатор, я хочу бачити список учасників | `TournamentParticipants.vue` | `ViewTournament.vue` |
| DEV-99 — Як організатор, я хочу дискваліфікувати учасника | `TournamentParticipants.vue`, `ConfirmModal.vue` | `ViewTournament.vue` |

### Автоматична генерація сітки

| User Story | Компоненти | Сторінка |
|---|---|---|
| DEV-80 — Як організатор, я хочу згенерувати Single Elimination сітку | `GenerateBracketButton.vue`, `TournamentBracket.vue` | `ViewTournament.vue` |
| DEV-109 — Як організатор, я хочу автоматичне просування переможця | `TournamentBracket.vue`, `MatchResultModal.vue` | `ViewTournament.vue` |

### Внесення результатів

| User Story | Компоненти | Сторінка |
|---|---|---|
| DEV-108 — Як організатор, я хочу внести результат матчу | `MatchResultModal.vue` | `ViewTournament.vue` |

### Пошук та перегляд турнірів

| User Story | Компоненти | Сторінка |
|---|---|---|
| DEV-116 — Як користувач, я хочу обрати види спорту після реєстрації | `SportSelectionPage.vue` | `/onboarding/sports` |
| DEV-114 — Як користувач, я хочу бачити Active tournaments на головній | `RoleDashboard.vue`, `TournamentCard.vue` | `OrganizerDashboardPage.vue`, `PlayerDashboardPage.vue` |
| DEV-116 — Як користувач, я хочу бачити релевантні турніри | `RoleDashboard.vue`, `TournamentCard.vue` | `OrganizerDashboardPage.vue`, `PlayerDashboardPage.vue` |

### Користувацькі дії

| User Story | Компоненти | Сторінка |
|---|---|---|
| DEV-120 — Як гравець, я хочу отримати підтвердження приєднання | `JoinTournamentPage.vue`, `AppToast.vue` | `/join/:id` |
| DEV-121 — Як гравець, я хочу бачити повідомлення про помилку | `TournamentError.vue`, `AppToast.vue` | `ViewTournament.vue` |
| DEV-115 — Як користувач, я хочу бачити секцію My tournaments | `RoleDashboard.vue`, `TournamentCard.vue` | `OrganizerDashboardPage.vue`, `PlayerDashboardPage.vue` |
| DEV-129 — Як гравець, я хочу скасувати заявку | `TournamentParticipants.vue`, `ConfirmModal.vue` | `ViewTournament.vue` |