WBS 2: Декомпозиція Епіків на Підзадачі

## Контекст проєкту
- **Backend:** .NET / ASP.NET Core
- **Frontend:** Vue 3 + TypeScript (Vite)
- **Database:** PostgreSQL
- **Структура:** Монорепозиторій (client, server, shared, deploy)
- **Команда:** 5 розробників (PM, Backend, DB Engineer, Frontend, QA)
- **Архітектура:** API-first (.NET backend) + Frontend консюмери

---

# Епік 1: Створення та налаштування турніру

## 1.1 Схема бази даних та ініціалізація

- [ ] 1.1.1 Створити таблицю `tournaments` зі всіма полями (name, organizer_id, theme_id, start_date, registration_deadline, end_date, description, conditions, max_teams, min_teams, status ENUM, created_at, updated_at)
- [ ] 1.1.2 Створити таблицю `tournament_themes` (довідник) та заповнити тестовими даними
- [ ] 1.1.3 Створити тригери для аудиту (автоматичне оновлення updated_at)
- [ ] 1.1.4 Додати CHECK обмеження (registration_deadline ≤ start_date, end_date ≥ start_date)
- [ ] 1.1.5 Створити індекси: (organizer_id), (status), (start_date), (registration_deadline)
- [ ] 1.1.6 Оновити скрипти міграцій PostgreSQL у `/deploy`

## 1.2 Бекенд моделі та DTO (.NET)

- [ ] 1.2.1 Створити доменну модель `Tournament.cs` (властивості в PascalCase: Id, Name, OrganizerId, ThemeId, StartDate, RegistrationDeadline, EndDate, Description, Conditions, MaxTeams, MinTeams, Status, CreatedAt, UpdatedAt)
- [ ] 1.2.2 Створити доменну модель `TournamentTheme.cs`
- [ ] 1.2.3 Створити перелік `TournamentStatus` (Draft, RegistrationOpen, RegistrationClosed, InProgress, Completed)
- [ ] 1.2.4 Створити DTO:
  - [ ] 1.2.4a `CreateTournamentRequest` (обов'язкові/опціональні поля, атрибути валідації)
  - [ ] 1.2.4b `UpdateTournamentRequest`
  - [ ] 1.2.4c `TournamentDetailsDto` (усі поля)
  - [ ] 1.2.4d `TournamentSummaryDto` (резюме)
- [ ] 1.2.5 Додати атрибути валідації до DTO ([Required], [StringLength], [Range], тощо)

## 1.3 Рівень доступу до даних (.NET)

- [ ] 1.3.1 Створити інтерфейс `ITournamentRepository` з методами: GetById, GetByOrganizerId, GetAll, Create, Update, Delete
- [ ] 1.3.2 Реалізувати `TournamentRepository.cs` з інтеграцією DbContext
- [ ] 1.3.3 Створити інтерфейс `IThemeRepository`
- [ ] 1.3.4 Реалізувати `ThemeRepository.cs`
- [ ] 1.3.5 Написати unit-тести для репозиторію (mock DbContext, тестування CRUD операцій)

## 1.4 Рівень сервісів (.NET)

- [ ] 1.4.1 Створити інтерфейс `ITournamentService` з методами:
  - [ ] 1.4.1a `CreateTournamentAsync(CreateTournamentRequest)`
  - [ ] 1.4.1b `GetTournamentByIdAsync(int)`
  - [ ] 1.4.1c `UpdateTournamentAsync(int, UpdateTournamentRequest)`
  - [ ] 1.4.1d `GetOrganizerTournamentsAsync(int)`
  - [ ] 1.4.1e `GetAllTournamentsAsync()`
  - [ ] 1.4.1f `DeleteTournamentAsync(int)`
- [ ] 1.4.2 Реалізувати `TournamentService.cs`
- [ ] 1.4.3 Реалізувати логіку валідації (перевірка дат, полів)
- [ ] 1.4.4 Реалізувати обробку помилок (вибросити кастомні винятки: TournamentNotFoundException, ValidationException)
- [ ] 1.4.5 Зареєструвати залежність у Program.cs: `services.AddScoped<ITournamentService, TournamentService>()`
- [ ] 1.4.6 Написати unit-тести для сервісу (mock репозиторію, тестування бізнес-логіки)

## 1.5 Бекенд API контролери (.NET)

- [ ] 1.5.1 Створити `TournamentsController.cs` у `/server/Controllers`
- [ ] 1.5.2 Реалізувати POST `/api/tournaments` endpoint:
  - [ ] 1.5.2a Маршрут: `[HttpPost("")]`
  - [ ] 1.5.2b Прийняти `CreateTournamentRequest`
  - [ ] 1.5.2c Повернути 201 Created з `TournamentDetailsDto`
  - [ ] 1.5.2d Авторизація: [Authorize] з перевіркою is_organizer
- [ ] 1.5.3 Реалізувати GET `/api/tournaments/{id}` endpoint:
  - [ ] 1.5.3a Маршрут: `[HttpGet("{id:int}")]`
  - [ ] 1.5.3b Повернути 200 OK з `TournamentDetailsDto`
- [ ] 1.5.4 Реалізувати GET `/api/tournaments` endpoint:
  - [ ] 1.5.4a Query параметри: page, limit, status, organiserId
  - [ ] 1.5.4b Повернути paginated response
- [ ] 1.5.5 Реалізувати PATCH `/api/tournaments/{id}` endpoint:
  - [ ] 1.5.5a Маршрут: `[HttpPatch("{id:int}")]`
  - [ ] 1.5.5b Прийняти `UpdateTournamentRequest`
  - [ ] 1.5.5c Перевірка авторизації: організатор є власником турніру
- [ ] 1.5.6 Реалізувати DELETE `/api/tournaments/{id}` endpoint (тільки організатор)
- [ ] 1.5.7 Додати обробку помилок middleware (повернути 400/403/404 з повідомленнями про помилку)
- [ ] 1.5.8 Написати integration-тести для контролера

## 1.6 Управління статусом турніру (.NET)

- [ ] 1.6.1 Створити інтерфейс `ITournamentStatusService` з методами:
  - [ ] 1.6.1a `TransitionStatusAsync(int tournamentId, TournamentStatus newStatus)`
  - [ ] 1.6.1b `AutoTransitionDraftToOpenAsync()` (запланована задача)
  - [ ] 1.6.1c `AutoTransitionOpenToClosedAsync()` (запланована задача)
- [ ] 1.6.2 Реал��зувати `TournamentStatusService.cs`
- [ ] 1.6.3 Реалізувати валідацію: запобігти невалідним переходам статусу
- [ ] 1.6.4 Створити hosted background service (`TournamentStatusTransitionBackgroundService`) для запланованих задач
- [ ] 1.6.5 Зареєструвати у Program.cs: `services.AddHostedService<TournamentStatusTransitionBackgroundService>()`
- [ ] 1.6.6 Реалізувати endpoint ручного переходу статусу: POST `/api/tournaments/{id}/status` (тільки організатор)
- [ ] 1.6.7 Написати тести для переходів статусу

## 1.7 Сервіс генерації сітки (.NET)

- [ ] 1.7.1 Створити інтерфейс `IBracketGenerationService` з методами:
  - [ ] 1.7.1a `GenerateBracketAsync(int tournamentId)`
  - [ ] 1.7.1b `CalculateBracketStructure(int participantCount)` (повертає структуру сітки)
  - [ ] 1.7.1c `ValidateBracketGenerationAsync(int tournamentId)` (перевіряє можливість генерації)
- [ ] 1.7.2 Реалізувати `BracketGenerationService.cs`
- [ ] 1.7.3 Реалізувати алгоритм single elimination:
  - [ ] 1.7.3a Розрахувати кількість раундів
  - [ ] 1.7.3b Призначити рівні (0=фінал, -1=матч за 3-тє місце, 1,2,3...=ранні раунди)
  - [ ] 1.7.3c Призначити order_number всередину рівнів
- [ ] 1.7.4 Реалізувати логіку bye для непарної кількості учасників
- [ ] 1.7.5 Реалізувати валідацію: кількість учасників >= min_teams
- [ ] 1.7.6 Написати unit-тести з різною кількістю учасників (2, 3, 4, 5, 8, 15, 16)

## 1.8 Фронтенд моделі та типи (Vue 3 + TypeScript)

- [ ] 1.8.1 Створити `types/Tournament.ts` з інтерфейсами:
  - [ ] 1.8.1a `ITournament` (усі поля)
  - [ ] 1.8.1b `ITournamentCreate` (для форми)
  - [ ] 1.8.1c `ITournamentUpdate`
  - [ ] 1.8.1d `ITournamentTheme`
  - [ ] 1.8.1e `TournamentStatus` (enum типу)
- [ ] 1.8.2 Створити `types/ApiResponse.ts` з типами: `IApiResponse<T>`, `IApiError`
- [ ] 1.8.3 Додати константи: `TOURNAMENT_STATUS_LABELS`, `TOURNAMENT_STATUS_COLORS`

## 1.9 Фронтенд сервіс API (Vue 3 + TypeScript)

- [ ] 1.9.1 Створити `services/tournamentService.ts` з методами (camelCase):
  - [ ] 1.9.1a `createTournament(data: ITournamentCreate): Promise<ITournament>`
  - [ ] 1.9.1b `getTournamentById(id: number): Promise<ITournament>`
  - [ ] 1.9.1c `updateTournament(id: number, data: ITournamentUpdate): Promise<ITournament>`
  - [ ] 1.9.1d `getAllTournaments(page?: number, limit?: number): Promise<IApiResponse<ITournament[]>>`
  - [ ] 1.9.1e `getOrganizerTournaments(organizerId: number): Promise<ITournament[]>`
  - [ ] 1.9.1f `deleteTournament(id: number): Promise<void>`
- [ ] 1.9.2 Реалізувати обробку помилок (перехват 400, 403, 404 помилок)
- [ ] 1.9.3 Додати логування запитів (для налагодження)
- [ ] 1.9.4 Реалізувати retry-логіку для failed запитів (опціонально)

## 1.10 Фронтенд форма створення турніру (Vue 3)

- [ ] 1.10.1 Створити компонент `CreateTournamentForm.vue` у `/client/src/components/forms`
- [ ] 1.10.2 Поля форми:
  - [ ] 1.10.2a Назва турніру (required, max 255)
  - [ ] 1.10.2b Тема (dropdown з options)
  - [ ] 1.10.2c Дата початку (datetime picker)
  - [ ] 1.10.2d Дата закриття реєстрації (datetime picker)
  - [ ] 1.10.2e Дата завершення (datetime picker)
  - [ ] 1.10.2f Макс. учасників (number input, required, >= min_teams)
  - [ ] 1.10.2g Мін. учасників (number input, required)
  - [ ] 1.10.2h Опис (textarea)
  - [ ] 1.10.2i Умови (textarea)
- [ ] 1.10.3 Реалізувати валідацію форми (client-side):
  - [ ] 1.10.3a Перевірка обов'язкових полів
  - [ ] 1.10.3b Перевірка дат (registration_deadline ≤ start_date)
  - [ ] 1.10.3c Перевірка макс >= мін для учасників
  - [ ] 1.10.3d Показати помилки під полями
- [ ] 1.10.4 Реалізувати submit:
  - [ ] 1.10.4a Loading state на кнопці
  - [ ] 1.10.4b Виклик tournamentService.createTournament()
  - [ ] 1.10.4c Показати success повідомлення
  - [ ] 1.10.4d Перенаправити на сторінку деталей турніру
- [ ] 1.10.5 Реалізувати обробку помилок (show toast/alert)
- [ ] 1.10.6 Додати з'яву (стилізація, responsive design)

## 1.11 Фронтенд сторінка деталей турніру (Vue 3)

- [ ] 1.11.1 Створити `TournamentDetailsPage.vue` у `/client/src/pages`
- [ ] 1.11.2 Секції сторінки:
  - [ ] 1.11.2a Заголовок: назва, статус-бейдж, організатор
  - [ ] 1.11.2b Ключова інформація: дати, тема, поточна кількість учасників
  - [ ] 1.11.2c Таби: Overview, Учасники, Сітка, Результати
- [ ] 1.11.3 Реалізувати Overview таб:
  - [ ] 1.11.3a Опис та умови турніру
  - [ ] 1.11.3b Статус реєстрації: "Відкрита до [дата]" або "Закрита"
  - [ ] 1.11.3c Прогрес учасників: "[поточна] / [макс]" з progress bar
  - [ ] 1.11.3d Кнопки дій (Join, Edit, тощо)
- [ ] 1.11.4 Завантажити дані з API (useEffect/onMounted)
- [ ] 1.11.5 Додати loading skeleton під час завантаження
- [ ] 1.11.6 Додати error state (показати повідомлення про помилку)
- [ ] 1.11.7 Реалізувати real-time updates (poll або WebSocket - опціонально)
- [ ] 1.11.8 Додати responsive дизайн (мобільний)

## 1.12 Фронтенд сторінка редагування турніру (Vue 3)

- [ ] 1.12.1 Створити `EditTournamentPage.vue` або переповторити форму
- [ ] 1.12.2 Завантажити дані турніру
- [ ] 1.12.3 Заповнити форму поточними значеннями
- [ ] 1.12.4 Реалізувати submit з обновленням
- [ ] 1.12.5 Показати validation помилки
- [ ] 1.12.6 Заблокувати редагування після закриття реєстрації (read-only)

## 1.13 Тестування та документація

- [ ] 1.13.1 Написати unit-тести для TournamentService (.NET)
- [ ] 1.13.2 Написати unit-тести для TournamentStatusService
- [ ] 1.13.3 Написати integration-тести для TournamentsController
- [ ] 1.13.4 Написати component-тести для CreateTournamentForm.vue
- [ ] 1.13.5 Написати E2E тести для повного потоку (створення турніру)
- [ ] 1.13.6 Оновити API документацію (Swagger/OpenAPI)
- [ ] 1.13.7 Оновити wiki/README з прикладами

---

# Епік 2: Реєстрація та аутентифікація користувачів

## 2.1 Схема бази даних

- [ ] 2.1.1 Створити таблицю `users` (full_name, password_hash, is_organizer, account_state_id, created_at, updated_at, deleted_at)
- [ ] 2.1.2 Створити таблицю `account_states` (lookup)
- [ ] 2.1.3 Створити таблицю `user_details` (email, date_of_birth)
- [ ] 2.1.4 Створити таблицю `user_phones` (phone_number)
- [ ] 2.1.5 Додати унікальний індекс на email
- [ ] 2.1.6 Додати CASCADE delete для user_details та user_phones
- [ ] 2.1.7 Створити мігарцію PostgreSQL

## 2.2 Бекенд моделі (.NET)

- [ ] 2.2.1 Створити `User.cs` доменну модель
- [ ] 2.2.2 Створити `AccountState.cs`
- [ ] 2.2.3 Створити `UserDetails.cs`
- [ ] 2.2.4 Створити `UserPhone.cs`
- [ ] 2.2.5 Створити DTO:
  - [ ] 2.2.5a `RegisterUserRequest` (email, password, full_name, phone, date_of_birth, role)
  - [ ] 2.2.5b `LoginRequest` (email, password)
  - [ ] 2.2.5c `LoginResponse` (accessToken, refreshToken, user)
  - [ ] 2.2.5d `UserDto` (public info)

## 2.3 Сервіс автентифікації (.NET)

- [ ] 2.3.1 Створити `IAuthenticationService` інтерфейс
- [ ] 2.3.2 Реалізувати `AuthenticationService.cs` з методами:
  - [ ] 2.3.2a `RegisterAsync(RegisterUserRequest)`
  - [ ] 2.3.2b `LoginAsync(LoginRequest)`
  - [ ] 2.3.2c `RefreshTokenAsync(string refreshToken)`
  - [ ] 2.3.2d `LogoutAsync(string userId)`
- [ ] 2.3.3 Реалізувати хешування пароля (bcrypt)
- [ ] 2.3.4 Реалізувати валідацію пароля (мінімум 8 символів, спеціальні символи)
- [ ] 2.3.5 Реалізувати генерацію JWT токенів
- [ ] 2.3.6 Написати unit-тести

## 2.4 Бекенд контролер автентифікації (.NET)

- [ ] 2.4.1 Створити `AuthController.cs` у `/server/Controllers`
- [ ] 2.4.2 Реалізувати POST `/api/auth/register` endpoint
- [ ] 2.4.3 Реалізувати POST `/api/auth/login` endpoint
- [ ] 2.4.4 Реалізувати POST `/api/auth/refresh` endpoint
- [ ] 2.4.5 Реалізувати POST `/api/auth/logout` endpoint
- [ ] 2.4.6 Реалізувати GET `/api/auth/me` endpoint (поточний користувач)
- [ ] 2.4.7 Додати обробку помилок (400, 401, 409)
- [ ] 2.4.8 Написати integration-тести

## 2.5 Фронтенд типи та моделі (Vue 3 + TypeScript)

- [ ] 2.5.1 Створити `types/Auth.ts` з інтерфейсами:
  - [ ] 2.5.1a `IUser`
  - [ ] 2.5.1b `ILoginRequest`
  - [ ] 2.5.1c `IRegisterRequest`
  - [ ] 2.5.1d `IAuthResponse`
- [ ] 2.5.2 Створити константи для ролей: `ROLE_ORGANIZER`, `ROLE_PLAYER`

## 2.6 Фронтенд сервіс API (Vue 3)

- [ ] 2.6.1 Створити `services/authService.ts` з методами:
  - [ ] 2.6.1a `register(data: IRegisterRequest): Promise<IAuthResponse>`
  - [ ] 2.6.1b `login(data: ILoginRequest): Promise<IAuthResponse>`
  - [ ] 2.6.1c `logout(): Promise<void>`
  - [ ] 2.6.1d `getCurrentUser(): Promise<IUser>`
  - [ ] 2.6.1e `refreshToken(): Promise<IAuthResponse>`
- [ ] 2.6.2 Реалізувати зберігання токена (localStorage)
- [ ] 2.6.3 Реалізувати встановлення Authorization header у запитах
- [ ] 2.6.4 Реалізувати перехват помилок (401 → redirect на login)

## 2.7 Фронтенд Pinia/Vuex store (Vue 3)

- [ ] 2.7.1 Створити `stores/authStore.ts` (або Pinia)
- [ ] 2.7.2 State: currentUser, isAuthenticated, token, isLoading
- [ ] 2.7.3 Getters: isOrganizer, isPlayer
- [ ] 2.7.4 Actions: register, login, logout, refreshToken
- [ ] 2.7.5 Написати unit-тести для store

## 2.8 Фронтенд форма реєстрації (Vue 3)

- [ ] 2.8.1 Створити `RegisterForm.vue` у `/client/src/components/forms`
- [ ] 2.8.2 Поля:
  - [ ] 2.8.2a Email (required, email format)
  - [ ] 2.8.2b Пароль (required, min 8 chars)
  - [ ] 2.8.2c Підтвердження пароля (required, match)
  - [ ] 2.8.2d ПІБ (required)
  - [ ] 2.8.2e Телефон (required або optional за правилом)
  - [ ] 2.8.2f Дата народження (required)
  - [ ] 2.8.2g Роль (radio: Організатор / Гравець)
- [ ] 2.8.3 Реалізувати client-side валідацію
- [ ] 2.8.4 Реалізувати async email uniqueness check
- [ ] 2.8.5 Реалізувати password strength meter
- [ ] 2.8.6 Реалізувати submit та error handling
- [ ] 2.8.7 Редирект на login сторінку після успіху

## 2.9 Фронтенд форма входу (Vue 3)

- [ ] 2.9.1 Створити `LoginForm.vue`
- [ ] 2.9.2 Поля: Email, Пароль
- [ ] 2.9.3 Реалізувати submit
- [ ] 2.9.4 Реалізувати обробку помилок (invalid credentials, account locked)
- [ ] 2.9.5 Додати "забув пароль" лінк (для майбутнього)
- [ ] 2.9.6 Додати "remember me" checkbox (опціонально)

## 2.10 Фронтенд сторінки (Vue 3)

- [ ] 2.10.1 Створити `RegisterPage.vue`
- [ ] 2.10.2 Створити `LoginPage.vue`
- [ ] 2.10.3 Додати маршрути у `router/index.ts`
- [ ] 2.10.4 Додати auth guards (перенаправляти авторизованих з login на dashboard)

## 2.11 Тестування та документація

- [ ] 2.11.1 Unit-тести для AuthenticationService
- [ ] 2.11.2 Integration-тести для AuthController
- [ ] 2.11.3 Component-тести для форм
- [ ] 2.11.4 E2E тести для повного потоку реєстрації та входу
- [ ] 2.11.5 Оновити Swagger документацію

---

# Епік 3: Управління учасниками турніру

## 3.1 Схема бази даних

- [ ] 3.1.1 Створити таблицю `teams` (name, tournament_id, is_disqualified)
- [ ] 3.1.2 Створити таблицю `user_teams` (user_id, team_id)
- [ ] 3.1.3 Додати CASCADE delete від tournaments до teams
- [ ] 3.1.4 Додати CASCADE delete від teams до user_teams
- [ ] 3.1.5 Додати UNIQUE (name, tournament_id)
- [ ] 3.1.6 Додати UNIQUE (user_id, team_id)
- [ ] 3.1.7 Створити тригер для запобігання видаленню teams

## 3.2 Бекенд моделі (.NET)

- [ ] 3.2.1 Створити `Team.cs` доменну модель
- [ ] 3.2.2 Створити DTO:
  - [ ] 3.2.2a `CreateTeamRequest`
  - [ ] 3.2.2b `TeamDto`
  - [ ] 3.2.2c `ParticipantDto`

## 3.3 Бекенд сервіс учасників (.NET)

- [ ] 3.3.1 Створити `IParticipantService` інтерфейс
- [ ] 3.3.2 Реалізувати `ParticipantService.cs` з методами:
  - [ ] 3.3.2a `AddParticipantAsync(int tournamentId, int userId)`
  - [ ] 3.3.2b `RemoveParticipantAsync(int tournamentId, int userId)`
  - [ ] 3.3.2c `GetTournamentParticipantsAsync(int tournamentId)`
  - [ ] 3.3.2d `ValidateParticipantLimitAsync(int tournamentId)`
- [ ] 3.3.3 Реалізувати валідацію (макс учасників, дублювання)
- [ ] 3.3.4 Написати unit-тести

## 3.4 Бекенд контролер учасників (.NET)

- [ ] 3.4.1 Створити `ParticipantsController.cs`
- [ ] 3.4.2 Реалізувати POST `/api/tournaments/{id}/participants` (добавити)
- [ ] 3.4.3 Реалізувати DELETE `/api/tournaments/{id}/participants/{userId}` (видалити)
- [ ] 3.4.4 Реалізувати GET `/api/tournaments/{id}/participants` (список)
- [ ] 3.4.5 Додати авторизацію (тільки організатор)
- [ ] 3.4.6 Написати integration-тести

## 3.5 Фронтенд типи

- [ ] 3.5.1 Створити `types/Participant.ts`

## 3.6 Фронтенд сервіс API

- [ ] 3.6.1 Створити `services/participantService.ts`

## 3.7 Фронтенд компонент списку учасників

- [ ] 3.7.1 Створити `ParticipantsList.vue`
- [ ] 3.7.2 Показати таблицю з учасниками
- [ ] 3.7.3 Кнопки дій (видалити для організатора)
- [ ] 3.7.4 Реалізувати pagination/фільтрування
- [ ] 3.7.5 Real-time updates

## 3.8 Фронтенд компонент добавлення учасника

- [ ] 3.8.1 Створити `AddParticipantForm.vue`
- [ ] 3.8.2 Пошук користувача по email
- [ ] 3.8.3 Добавити кнопка
- [ ] 3.8.4 Обробка помилок

## 3.9 Тестування та документація

- [ ] 3.9.1 Unit-тести для ParticipantService
- [ ] 3.9.2 Integration-тести для ParticipantsController
- [ ] 3.9.3 Component-тести для компонентів
- [ ] 3.9.4 E2E тести

---

# Епік 4: Автоматична генерація турнірної сітки

## 4.1 Схема бази даних

- [ ] 4.1.1 Створити таблицю `matches` (tournament_id, team_a_id, team_b_id, winner_id, level, order_number, team_a_score, team_b_score, is_valid, status, created_at, updated_at)
- [ ] 4.1.2 Додати CHECK: team_a_id != team_b_id
- [ ] 4.1.3 Додати CHECK: winner_id IN (team_a_id, team_b_id) OR NULL
- [ ] 4.1.4 Додати UNIQUE (tournament_id, level, order_number)
- [ ] 4.1.5 Додати CASCADE delete від tournaments до matches

## 4.2 Бекенд моделі (.NET)

- [ ] 4.2.1 Створити `Match.cs` доменну модель
- [ ] 4.2.2 Створити `MatchStatus` enum (Scheduled, InProgress, Completed)
- [ ] 4.2.3 Створити DTO:
  - [ ] 4.2.3a `MatchDto`
  - [ ] 4.2.3b `BracketStructureDto`

## 4.3 Бекенд сервіс генерації сітки (.NET)

- [ ] 4.3.1 Створити `IBracketGenerationService` інтерфейс
- [ ] 4.3.2 Реалізувати `BracketGenerationService.cs` з методами:
  - [ ] 4.3.2a `GenerateBracketAsync(int tournamentId)`
  - [ ] 4.3.2b `CalculateBracketStructure(int participantCount)`
  - [ ] 4.3.2c `ValidateBracketGenerationAsync(int tournamentId)`
- [ ] 4.3.3 Реалізувати single elimination алгоритм
- [ ] 4.3.4 Реалізувати bye ло��іку
- [ ] 4.3.5 Написати unit-тести (різні кількості учасників)

## 4.4 Бекенд контролер сітки (.NET)

- [ ] 4.4.1 Створити `BracketController.cs`
- [ ] 4.4.2 Реалізувати POST `/api/tournaments/{id}/bracket/generate`
- [ ] 4.4.3 Реалізувати GET `/api/tournaments/{id}/bracket`
- [ ] 4.4.4 Написати integration-тести

## 4.5 Фронтенд типи

- [ ] 4.5.1 Створити `types/Bracket.ts`

## 4.6 Фронтенд сервіс API

- [ ] 4.6.1 Створити `services/bracketService.ts`

## 4.7 Фронтенд компонент візуалізації сітки

- [ ] 4.7.1 Створити `BracketVisualization.vue`
- [ ] 4.7.2 Відобразити матчі по рівнях
- [ ] 4.7.3 Показати команди, результати
- [ ] 4.7.4 Real-time updates

## 4.8 Фронтенд компонент генерації

- [ ] 4.8.1 Створити `GenerateBracketButton.vue`
- [ ] 4.8.2 Кнопка для генерації
- [ ] 4.8.3 Confirm діалог
- [ ] 4.8.4 Обробка помилок

## 4.9 Тестування та документація

- [ ] 4.9.1 Unit-тести для BracketGenerationService
- [ ] 4.9.2 Integration-тести
- [ ] 4.9.3 E2E тести

---

# Епік 5: Внесення результатів матчів

## 5.1 Схема бази даних

- [ ] 5.1.1 Таблиця matches (уже в епіці 4)
- [ ] 5.1.2 Додати колонку `status` (Scheduled, InProgress, Completed)

## 5.2 Бекенд моделі (.NET)

- [ ] 5.2.1 DTO:
  - [ ] 5.2.1a `SubmitMatchResultRequest` (team_a_score, team_b_score, winner_id)
  - [ ] 5.2.1b `MatchResultDto`

## 5.3 Бекенд сервіс результатів (.NET)

- [ ] 5.3.1 Створити `IMatchResultService` інтерфейс
- [ ] 5.3.2 Реалізувати `MatchResultService.cs` з методами:
  - [ ] 5.3.2a `SubmitMatchResultAsync(int matchId, SubmitMatchResultRequest)`
  - [ ] 5.3.2b `AdvanceWinnerAsync(int matchId)`
  - [ ] 5.3.2c `ValidateMatchResultAsync(int matchId, SubmitMatchResultRequest)`
- [ ] 5.3.3 Реалізувати логіку просування переможця
- [ ] 5.3.4 Реалізувати логіку завершення турніру
- [ ] 5.3.5 Написати unit-тести

## 5.4 Бекенд контролер результатів (.NET)

- [ ] 5.4.1 Створити `MatchResultsController.cs`
- [ ] 5.4.2 Реалізувати POST `/api/tournaments/{id}/matches/{matchId}/result`
- [ ] 5.4.3 Написати integration-тести

## 5.5 Фронтенд типи

- [ ] 5.5.1 Створити `types/MatchResult.ts`

## 5.6 Фронтенд сервіс API

- [ ] 5.6.1 Створити `services/matchResultService.ts`

## 5.7 Фронтенд форма внесення результату

- [ ] 5.7.1 Створити `MatchResultForm.vue`
- [ ] 5.7.2 Поля: Score A, Score B, Winner selection
- [ ] 5.7.3 Submit з validation
- [ ] 5.7.4 Error handling

## 5.8 Тестування та документація

- [ ] 5.8.1 Unit-тести
- [ ] 5.8.2 Integration-тести
- [ ] 5.8.3 E2E тести

---

# Епік 6: Перегляд деталей турніру

## 6.1 Бекенд endpoints (.NET)

- [ ] 6.1.1 GET `/api/tournaments/{id}` (уже в епіці 1)
- [ ] 6.1.2 GET `/api/tournaments/{id}/participants` (уже в епіці 3)
- [ ] 6.1.3 GET `/api/tournaments/{id}/bracket` (уже в епіці 4)
- [ ] 6.1.4 GET `/api/tournaments/{id}/matches` (список матчів)

## 6.2 Фронтенд таби сторінки

- [ ] 6.2.1 `TournamentDetailsPage.vue` (уже в епіці 1)
- [ ] 6.2.2 Таб Overview
- [ ] 6.2.3 Таб Учасники (ParticipantsList компонент)
- [ ] 6.2.4 Таб Сітка (BracketVisualization компонент)
- [ ] 6.2.5 Таб Результати (MatchResults компонент)

## 6.3 Фронтенд компонент результатів

- [ ] 6.3.1 Створити `MatchResults.vue`
- [ ] 6.3.2 Показати список матчів з результатами
- [ ] 6.3.3 Фільтрування/сортування

## 6.4 Real-time updates

- [ ] 6.4.1 Додати WebSocket або polling для real-time
- [ ] 6.4.2 Оновлювати данні на фронтенді

## 6.5 Тестування

- [ ] 6.5.1 Component-тести
- [ ] 6.5.2 E2E тести

---

# Епік 7: Користувач приєднується до турніру

## 7.1 Бекенд моделі (.NET)

- [ ] 7.1.1 DTO:
  - [ ] 7.1.1a `JoinTournamentRequest`
  - [ ] 7.1.1b `JoinTournamentResponse`

## 7.2 Бекенд сервіс (.NET)

- [ ] 7.2.1 Створити `ITournamentParticipationService` інтерфейс
- [ ] 7.2.2 Реалізувати `TournamentParticipationService.cs` з методами:
  - [ ] 7.2.2a `JoinTournamentAsync(int tournamentId, int userId)`
  - [ ] 7.2.2b `LeaveParticipationAsync(int tournamentId, int userId)`
  - [ ] 7.2.2c `ValidateTournamentAvailabilityAsync(int tournamentId)`
- [ ] 7.2.3 Реалізувати валідацію (статус, дедлайн, макс учасників)
- [ ] 7.2.4 Написати unit-тести

## 7.3 Бекенд контролер (.NET)

- [ ] 7.3.1 Створити `TournamentParticipationController.cs`
- [ ] 7.3.2 Реалізувати POST `/api/tournaments/{id}/join`
- [ ] 7.3.3 Реалізувати DELETE `/api/tournaments/{id}/join` (leave)
- [ ] 7.3.4 Добавить авторизацію
- [ ] 7.3.5 Написати integration-тести

## 7.4 Фронтенд типи

- [ ] 7.4.1 Створити `types/TournamentParticipation.ts`

## 7.5 Фронтенд сервіс API

- [ ] 7.5.1 Створити `services/tournamentParticipationService.ts`

## 7.6 Фронтенд сторінка пошуку турнірів

- [ ] 7.6.1 Створити `TournamentsDiscoveryPage.vue`
- [ ] 7.6.2 Показати список турнірів для приєднання
- [ ] 7.6.3 Фільтрування/пошук
- [ ] 7.6.4 Карточки турнірів з інформацією

## 7.7 Фронтенд компонент карточки турніру

- [ ] 7.7.1 Створити `TournamentCard.vue`
- [ ] 7.7.2 Показати назву, тему, дати, кількість учасників
- [ ] 7.7.3 Статус реєстрації (Open, Closing soon, Closed)
- [ ] 7.7.4 Кнопка "Join" або "Already joined"

## 7.8 Фронтенд кнопка Join

- [ ] 7.8.1 Реалізувати в TournamentCard або деталях
- [ ] 7.8.2 Confirmation діалог
- [ ] 7.8.3 Обробка помилок (макс учасників, дедлайн, вже приєднаний)
- [ ] 7.8.4 Success message і оновлення стану

## 7.9 Фронтенд кнопка Leave

- [ ] 7.9.1 Показати в деталях турніру (якщо користувач приєднаний)
- [ ] 7.9.2 Confirmation діалог
- [ ] 7.9.3 Обробка помилок (турнір у прогресі, дедлайн пройшов)
- [ ] 7.9.4 Success message

## 7.10 Real-time updates

- [ ] 7.10.1 Оновлювати кількість учасників в реальному часі
- [ ] 7.10.2 Оновлювати статус "Joining" якщо макс досягнуто

## 7.11 Тестування та документація

- [ ] 7.11.1 Unit-тести для TournamentParticipationService
- [ ] 7.11.2 Integration-тести
- [ ] 7.11.3 Component-тести
- [ ] 7.11.4 E2E тести для повного потоку

