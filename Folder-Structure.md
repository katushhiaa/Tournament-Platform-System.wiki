## Структура папок клієнтської частини

Клієнтська частина знаходиться в директорії `client/src/`.

### Загальна схема

client/src/

├── api/

├── assets/

│   └── icons/

├── components/

│   ├── dashboard/

│   ├── forms/

│   ├── modals/

│   ├── tournament/

│   └── ui/

├── hooks/

├── router/

├── services/

├── stores/

├── types/

├── utils/

└── views/

### Опис директорій

**api/** — конфігурація Axios. Містить `axiosInstance.ts` з налаштуванням базового URL, інтерцепторів токена та обробки помилок.

**assets/** — статичні ресурси: зображення та SVG-іконки (`icons/`).

**components/** — перевикористовувані Vue-компоненти, розбиті за доменами:

- `dashboard/` — компоненти дашборду: `RoleDashboard.vue`, `DashboardHeader.vue`
- `forms/` — форми: `LoginForm.vue`, `RegisterForm.vue`, `CreateTournamentForm.vue`, `EditTournamentForm.vue`
- `modals/` — модальні вікна: `AddPlayersModal.vue`, `MatchResultModal.vue`, `ConfirmModal.vue`
- `tournament/` — компоненти сторінки турніру: `TournamentBracket.vue`, `TournamentHeader.vue`, `TournamentOverview.vue`, `TournamentParticipants.vue`, `TournamentTabs.vue`, `TournamentOtherEvents.vue`, `TournamentSkeleton.vue`, `TournamentError.vue`, `GenerateBracketButton.vue`
- `ui/` — базові UI-компоненти: `AppToast.vue`, `ConfirmModal.vue`
- Кореневі компоненти: `AppHeader.vue`, `SiteFooter.vue`, `TournamentCard.vue`

**hooks/** — кастомні Vue composables.

**router/** — конфігурація Vue Router (`index.ts`). Містить маршрути, navigation guards, ролеву логіку та онбординг редірект.

**services/** — сервіси для роботи з API:

- `authService.ts` — авторизація
- `tournamentService.ts` — турніри
- `bracketService.ts` — сітка турніру
- `matchService.ts` — матчі
- `participationService.ts` — участь у турнірах
- `userService.ts` — користувачі

**stores/** — глобальний стан через Pinia. Наразі один стор: `authStore.ts`.

**types/** — TypeScript інтерфейси та типи: `Auth.ts`, `Tournament.ts`, `Match.ts`, `Bracket.ts`, `Participant.ts`.

**utils/** — утиліти: `buildBracket.ts` (побудова сітки турніру), `sortByPreferences.ts` (сортування за вподобаннями користувача).

**views/** — сторінки додатку, кожна відповідає маршруту у роутері.

| Файл | Маршрут |
|---|---|
| `HomePage.vue` | `/` |
| `LoginPage.vue` | `/login` |
| `RegisterPage.vue` | `/register` |
| `TournamentsPage.vue` | `/tournaments` |
| `ViewTournament.vue` | `/tournaments/:id` |
| `CreateTournamentPage.vue` | `/tournaments/create` |
| `EditTournamentPage.vue` | `/tournaments/:id/edit` |
| `OrganizerDashboardPage.vue` | `/organizer/dashboard` |
| `PlayerDashboardPage.vue` | `/player/dashboard` |
| `MyTournamentsPage.vue` | `/my-tournaments` |
| `JoinTournamentPage.vue` | `/join/:id` |
| `SportSelectionPage.vue` | `/onboarding/sports` |
| `NotFoundPage.vue` | `/:pathMatch(.*)*` |
