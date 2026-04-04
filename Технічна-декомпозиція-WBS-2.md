про
## Епік 1: Створення та налаштування турніру

### US 1.1: Як організатор, я хочу створити турнір, щоб провести змагання

#### Сабтаска 1.1.1: Налаштування бази даних та доменних моделей **[2 SP]**
- [ ] Створити міграцію PostgreSQL для таблиці `tournaments`
- [ ] Додати всі колонки (id, name, organizer_id, theme_id, start_date, registration_deadline, end_date, description, conditions, max_teams, min_teams, status, created_at, updated_at)
- [ ] Додати CHECK обмеження (registration_deadline ≤ start_date, end_date ≥ start_date)
- [ ] Додати FOREIGN KEY на organizer_id (ON DELETE SET NULL)
- [ ] Додати FOREIGN KEY на theme_id
- [ ] Встановити default для status = 'DRAFT' та created_at/updated_at = CURRENT_TIMESTAMP
- [ ] Створити індекси (organizer_id, status, start_date)
- [ ] Запустити міграцію
- [ ] Створити доменну модель `Tournament.cs` з властивостями (PascalCase)
- [ ] Додати навігаційні властивості (Organizer, Theme)
- [ ] Створити доменну модель `TournamentTheme.cs`
- [ ] Налаштувати DbContext

#### Сабтаска 1.1.2: Бекенд: Repository та Service шар **[2 SP]**
- [ ] Створити інтерфейс `ITournamentRepository` з методом `CreateAsync(Tournament tournament)`
- [ ] Реалізувати `TournamentRepository.cs` з методом CreateAsync
- [ ] Написати unit-тести для TournamentRepository
- [ ] Створити інтерфейс `ITournamentService` з методом `CreateTournamentAsync(CreateTournamentRequest request, int organizerId)`
- [ ] Реалізувати `TournamentService.cs`:
  - [ ] Валідувати дати (registration_deadline ≤ start_date)
  - [ ] Встановити статус на "Draft"
  - [ ] Встановити createdAt та updatedAt на CURRENT_TIMESTAMP
  - [ ] Викликати repository.CreateAsync()
  - [ ] Обробити помилки (ValidationException, DatabaseException)
- [ ] Написати unit-тести для TournamentService
- [ ] Зареєструвати сервіси у Program.cs

#### Сабтаска 1.1.3: Бекенд: DTO та контролер **[1.5 SP]**
- [ ] Створити DTO `CreateTournamentRequest` з полями (Name, ThemeId, StartDate, RegistrationDeadline, EndDate, Description, Conditions, MaxTeams, MinTeams)
- [ ] Додати атрибути валідації ([Required], [StringLength(255)], [Range], тощо)
- [ ] Створити DTO `TournamentDetailsDto` для відповіді
- [ ] Створити контролер `TournamentsController.cs`
- [ ] Реалізувати POST `/api/tournaments` endpoint:
  - [ ] Додати [HttpPost("")] та [Authorize]
  - [ ] Витягнути organizerId з ClaimsPrincipal
  - [ ] Викликати tournamentService.CreateTournamentAsync()
  - [ ] Повернути 201 Created з TournamentDetailsDto
  - [ ] Обробити помилки (400, 401, 500)
- [ ] Написати integration-тести для контролера

#### Сабтаска 1.1.4: Фронтенд: Форма та валідація **[2 SP]**
- [ ] Створити `CreateTournamentForm.vue` у `/client/src/components/forms`
- [ ] Додати поля форми:
  - [ ] Назва турніру (text input, required, max 255)
  - [ ] Вид спорту/Тема (dropdown, required, завантажити themes з API)
  - [ ] Дата початку (datetime picker, required)
  - [ ] Дата закриття реєстрації (datetime picker, required)
  - [ ] Дата завершення (datetime picker, required)
  - [ ] Макс. учасників (number input, required, >= min_teams)
  - [ ] Мін. учасників (number input, required)
  - [ ] Опис (textarea, optional)
  - [ ] Умови (textarea, optional)
- [ ] Реалізувати client-side валідацію:
  - [ ] Обов'язкові поля
  - [ ] registration_deadline ≤ start_date
  - [ ] end_date ≥ start_date
  - [ ] max_teams >= min_teams
- [ ] Показати помилки під кожним полем
- [ ] Реалізувати submit:
  - [ ] Loading state на кнопці
  - [ ] Виклик tournamentService.createTournament()
  - [ ] Обробка помилок (show toast)
  - [ ] Success message та redirect на деталі турніру
- [ ] Додати стилізацію (responsive, гарний дизайн)

#### Сабтаска 1.1.5: Фронтенд: Сервіс API та маршрутизація **[1 SP]**
- [ ] Створити `services/tournamentService.ts` з методом:
  - [ ] `createTournament(data: ITournamentCreate): Promise<ITournament>`
  - [ ] Обробка помилок (перехват 400, 403, 500)
  - [ ] Логування запитів
- [ ] Створити типи `types/Tournament.ts`:
  - [ ] `ITournament`, `ITournamentCreate`, `ITournamentDetails`
- [ ] Додати маршрут у `router/index.ts` для CreateTournamentPage
- [ ] Створити `CreateTournamentPage.vue` що містить форму
- [ ] Налаштувати редирект на DetalePage після успіху

---

### US 1.2: Як організатор, я хочу, щоб система автоматично застосовувала формат Single Elimination

#### Сабтаска 1.2.1: Налаштування БД для матчів та алгоритм генерації сітки **[2 SP]**
- [ ] Створити міграцію PostgreSQL для таблиці `matches`
- [ ] Додати колонки (id, tournament_id, team_a_id, team_b_id, winner_id, level, order_number, team_a_score, team_b_score, is_valid, status, created_at, updated_at)
- [ ] Додати CHECK обмеження (team_a_id != team_b_id, winner_id IN (team_a_id, team_b_id) OR NULL)
- [ ] Додати UNIQUE (tournament_id, level, order_number)
- [ ] Додати CASCADE delete від tournaments
- [ ] Додати FOREIGN KEY на teams
- [ ] Створити індекси
- [ ] Запустити міграцію
- [ ] Створити інтерфейс `IBracketGenerationService`
- [ ] Реалізувати `BracketGenerationService.cs`:
  - [ ] Метод `CalculateBracketStructure(int participantCount)`:
    - [ ] Розрахувати кількість раундів: Math.Ceiling(Math.Log2(participantCount))
    - [ ] Розрахувати матчі для кожного рівня
    - [ ] Повернути структуру (кількість матчів, positions)
  - [ ] Метод `GenerateBracketAsync(int tournamentId)`:
    - [ ] Отримати учасників турніру
    - [ ] Розрахувати структуру
    - [ ] Создать Match записи у БД (транзакція)
  - [ ] Метод `ValidateBracketGenerationAsync(int tournamentId)`
- [ ] Написати unit-тести з різними кількостями (2, 4, 8, 16, 3, 5, 7)
- [ ] Задокументувати алгоритм

#### Сабтаска 1.2.2: Бекенд: Контролер та ендпоінти для сітки **[1 SP]**
- [ ] Створити `BracketController.cs`
- [ ] Реалізувати GET `/api/tournaments/{id}/bracket`:
  - [ ] Отримати турнір та його матчі
  - [ ] Структурувати в hierarchical формат
  - [ ] Повернути 200 OK
- [ ] Реалізувати POST `/api/tournaments/{id}/bracket/generate`:
  - [ ] Валідувати статус турніру (REGISTRATION_CLOSED)
  - [ ] Перевірити що сітка ще не згенерована
  - [ ] Викликати bracketGenerationService.GenerateBracketAsync()
  - [ ] Повернути 201 Created з деталями сітки
- [ ] Обробити помилки (400, 404, 409)
- [ ] Написати integration-тести

#### Сабтаска 1.2.3: Фронтенд: Візуалізація сітки та інформація про формат **[1.5 SP]**
- [ ] Створити компонент `BracketVisualization.vue` для відображення сітки
- [ ] Реалізувати відображення матчів по рівнях (ранні раунди → фінал)
- [ ] Показати позицію матчів у правильній структурі (vertical layout)
- [ ] Показати інформацію про кожен матч (Team A vs Team B)
- [ ] Створити компонент `BracketGenerateButton.vue`:
  - [ ] Кнопка видима тільки для організатора
  - [ ] Видима тільки коли статус = REGISTRATION_CLOSED
  - [ ] Confirmation діалог перед генерацією
  - [ ] Loading state під час генерації
  - [ ] Error handling
- [ ] На сторінці деталей турніру показати інформацію про формат (Single Elimination)
- [ ] Додати real-time обновлення сітки при інших змінах

#### Сабтаска 1.2.4: Фронтенд: Сервіс та типи для сітки **[0.75 SP]**
- [ ] Створити `services/bracketService.ts`:
  - [ ] `getBracket(tournamentId: number): Promise<IBracketStructure>`
  - [ ] `generateBracket(tournamentId: number): Promise<IBracketStructure>`
- [ ] Створити типи `types/Bracket.ts`:
  - [ ] `IBracketStructure`, `IMatchInfo`
- [ ] Додати обробку помилок та логування

---

### US 1.3: Як організатор, я хочу вказати кількість учасників

#### Сабтаска 1.3.1: Бекенд: Валідація та перевірка ліміту учасників **[1.25 SP]**
- [ ] До моделі Tournament додати поля `MaxTeams` та `MinTeams` (якщо не додано в US 1.1)
- [ ] Скоригувати DTO CreateTournamentRequest (якщо потрібно)
- [ ] У TournamentService.CreateTournamentAsync додати валідацію:
  - [ ] max_teams >= min_teams
  - [ ] max_teams >= 2, <= 1024
  - [ ] min_teams >= 2
- [ ] Створити сервіс `IParticipantService` з методами:
  - [ ] `GetCurrentParticipantCountAsync(int tournamentId)`
  - [ ] `ValidateParticipantLimitAsync(int tournamentId): bool`
- [ ] Реалізувати `ParticipantService.cs`:
  - [ ] Методи для отримання кількості учасників
  - [ ] Методи для перевірки ліміту
- [ ] Написати unit-тести

#### Сабтаска 1.3.2: Бекенд: Розширення ендпоінту деталей турніру **[0.75 SP]**
- [ ] До TournamentsController.GetTournamentById додати:
  - [ ] Обчислення currentParticipantCount
  - [ ] Додати в TournamentDetailsDto: MaxTeams, MinTeams, CurrentParticipantCount
- [ ] При переверці лімітів при добавленні учасників вверификувати max_teams
- [ ] Написати integration-тести

#### Сабтаска 1.3.3: Фронтенд: Поля для введення кількості учасників у формі **[1 SP]**
- [ ] У CreateTournamentForm додати поле "Максимальна кількість учасників":
  - [ ] Number input, required
  - [ ] Min 2, Max 1024
  - [ ] Client-side валідація
- [ ] Додати поле "Мінімальна кількість учасників":
  - [ ] Number input, required
  - [ ] Min 2
  - [ ] Валідація: max >= min
- [ ] Показати помилку якщо max < min
- [ ] Додати рекомендацію про степені двійки (2, 4, 8, 16, 32)

#### Сабтаска 1.3.4: Фронтенд: Відображення прогресу учасників на деталях **[1 SP]**
- [ ] На TournamentDetailsPage (Overview таб) додати:
  - [ ] Текст: "Максимум учасників: [число]"
  - [ ] Progress bar: "[поточна] / [макс]"
  - [ ] Процент заповнення
  - [ ] Колір progress bar залежно від відсотка (зелений→жовтий→червоний)
- [ ] Завантажити currentParticipantCount з API
- [ ] Real-time обновлення при приєднанні нових учасників (WebSocket/polling)

---

### US 1.4: Як організатор, я хочу зберегти турнір, щоб повернутись до нього пізніше

#### Сабтаска 1.4.1: Бекенд: GetTournamentById та UpdateTournament **[1.5 SP]**
- [ ] Додати до ITournamentRepository метод `GetByIdAsync(int id)`
- [ ] Реалізувати у TournamentRepository
- [ ] Написати unit-тести
- [ ] Додати до ITournamentService метод `GetTournamentByIdAsync(int id)`
- [ ] Реалізувати у TournamentService:
  - [ ] Повернути tournament або вибросити NotFoundException
- [ ] Написати unit-тести
- [ ] Додати до ITournamentService метод `UpdateTournamentAsync(int id, UpdateTournamentRequest request, int organizerId)`
- [ ] Реалізувати у TournamentService:
  - [ ] Отримати tournament
  - [ ] Перевірити авторизацію (organizer_id == organizerId, вибросити ForbiddenException)
  - [ ] Перевірити що дати ще валідні
  - [ ] Обновити поля (Name, Description, Conditions, тощо - але не дати після реєстрації закрита)
  - [ ] Оновити updatedAt
  - [ ] Зберегти у БД
- [ ] Написати unit-тести
- [ ] Додати до BcDatabaseLayer trigger для автоматичного оновлення updated_at

#### Сабтаска 1.4.2: Бекенд: REST endpoints для читання та редагування **[1.25 SP]**
- [ ] Реалізувати GET `/api/tournaments/{id}` в TournamentsController:
  - [ ] Атрибут [HttpGet("{id:int}")]
  - [ ] Викликати tournamentService.GetTournamentByIdAsync()
  - [ ] Повернути 200 OK з TournamentDetailsDto
  - [ ] Повернути 404 NotFound
  - [ ] Написати integration-тест
- [ ] Реалізувати PATCH `/api/tournaments/{id}`:
  - [ ] Атрибут [HttpPatch("{id:int}")]
  - [ ] Атрибут [Authorize]
  - [ ] Витягнути organizerId
  - [ ] Викликати tournamentService.UpdateTournamentAsync()
  - [ ] Повернути 200 OK
  - [ ] Обробити помилки (400, 401, 403, 404)
  - [ ] Написати integration-тест
- [ ] Створити DTO `UpdateTournamentRequest`
- [ ] Додати валідацію до DTO

#### Сабтаска 1.4.3: Фронтенд: TournamentDetailsPage та таби **[2 SP]**
- [ ] Створити `TournamentDetailsPage.vue` у `/client/src/pages`
- [ ] Реалізувати заголовок сторінки:
  - [ ] Назва турніру (великим шрифтом)
  - [ ] Статус бейдж (Draft, Registration Open, тощо)
  - [ ] Організатор (ім'я)
- [ ] Реалізувати табовану навігацію (Overview, Учасники, Сітка, Результати)
- [ ] На Overview табі показати:
  - [ ] Опис та умови турніру
  - [ ] Ключові дати (початку, реєстрації, завершення)
  - [ ] Поточна кількість учасників / максимум (progress bar)
  - [ ] Статус реєстрації ("Відкрита до [дата]" або "Закрита")
  - [ ] Дати створення та останньої зміни
  - [ ] Кнопка "Редагувати турнір" (видима тільки для організатора)
- [ ] Завантажити дані з API (useEffect/onMounted)
- [ ] Додати loading skeleton під час завантаження
- [ ] Додати error state
- [ ] Responsive дизайн для мобільних

#### Сабтаска 1.4.4: Фронтенд: EditTournamentPage **[1.25 SP]**
- [ ] Створити `EditTournamentPage.vue`
- [ ] Завантажити дані турніру з API
- [ ] Переиспользовать CreateTournamentForm (або створити EditTournamentForm)
- [ ] Заповнити форму поточними значеннями
- [ ] Блокувати редагування деяких полів (read-only):
  - [ ] Після закриття реєстрації (registration_deadline пройшла) → read-only
  - [ ] Дата початку, коли турнір почався → read-only
- [ ] Реалізувати submit (tournamentService.updateTournament)
- [ ] Показати success повідомлення
- [ ] Редирект на деталі турніру

#### Сабтаска 1.4.5: Фронтенд: Розширений сервіс API **[0.75 SP]**
- [ ] До tournamentService.ts додати методи:
  - [ ] `getTournamentById(id: number): Promise<ITournament>`
  - [ ] `updateTournament(id: number, data: ITournamentUpdate): Promise<ITournament>`
- [ ] Обробка помилок (401, 403, 404)
- [ ] Логування

---

## Епік 2: Реєстрація та аутентифікація користувачів

### US 2.1: Як гість, я хочу зареєструвати акаунт, щоб отримати доступ до платформи

#### Сабтаска 2.1.1: Налаштування БД та доменних моделей **[1.5 SP]**
- [ ] Створити міграцію PostgreSQL для таблиці `users`
- [ ] Додати колонки (id, full_name, password_hash, is_organizer, account_state_id, created_at, updated_at, deleted_at)
- [ ] Додати FOREIGN KEY на account_states
- [ ] Встановити default для account_state_id = active
- [ ] Створити таблицю `user_details`:
  - [ ] Колонки (id, user_id, email, date_of_birth, created_at, updated_at)
  - [ ] UNIQUE на email
  - [ ] CASCADE delete на user
- [ ] Створити таблицю `user_phones`:
  - [ ] Колонки (id, user_id, phone_number, created_at, deleted_at)
  - [ ] CASCADE delete на user
- [ ] Створити таблицю `account_states` (lookup):
  - [ ] Додати значення (active, inactive, suspended, banned)
- [ ] Створити індекси (email, user_id)
- [ ] Запустити міграції
- [ ] Створити доменні моделі:
  - [ ] `User.cs` з властивостями (Id, FullName, PasswordHash, IsOrganizer, AccountStateId, CreatedAt, UpdatedAt, DeletedAt)
  - [ ] `UserDetails.cs` (Id, UserId, Email, DateOfBirth, CreatedAt, UpdatedAt)
  - [ ] `UserPhone.cs` (Id, UserId, PhoneNumber, CreatedAt, DeletedAt)
  - [ ] `AccountState.cs` (Id, Name)
- [ ] Додати навігаційні властивості (User.UserDetails, User.UserPhones, тощо)

#### Сабтаска 2.1.2: Бекенд: Repository та Password Hashing **[1.5 SP]**
- [ ] Створити інтерфейс `IUserRepository` з методами:
  - [ ] `CreateAsync(User user)`
  - [ ] `GetByEmailAsync(string email)`
  - [ ] `GetByIdAsync(int id)`
  - [ ] `ExistsByEmailAsync(string email)`
- [ ] Реалізувати `UserRepository.cs`:
  - [ ] CreateAsync: Insert user + user_details + user_phones (транзакція)
  - [ ] GetByEmailAsync: SELECT з user_details JOIN user
  - [ ] GetByIdAsync: SELECT з з'язаними даними
  - [ ] ExistsByEmailAsync: SELECT COUNT
- [ ] Написати unit-тести
- [ ] Створити інтерфейс `IPasswordHasher`
- [ ] Реалізувати `BcryptPasswordHasher.cs`:
  - [ ] Установити BCrypt.Net-Next NuGet пакет
  - [ ] Метод `HashPassword(password): string`
  - [ ] Метод `VerifyPassword(password, hash): bool`
- [ ] Написати unit-тести для PasswordHasher

#### Сабтаска 2.1.3: Бекенд: Service та DTO для реєстрації **[1.5 SP]**
- [ ] Створити DTO `RegisterUserRequest`:
  - [ ] Email, Password, FullName, PhoneNumber, DateOfBirth, Role
  - [ ] Атрибути валідації ([Required], [EmailAddress], [StringLength], [MinLength(8)])
- [ ] Створити DTO `RegisterUserResponse`:
  - [ ] UserId, Email, FullName, Role
- [ ] Створити інтерфейс `IAuthenticationService` з методом `RegisterAsync`
- [ ] Реалізувати `AuthenticationService.cs`:
  - [ ] Метод RegisterAsync(RegisterUserRequest):
    - [ ] Перевірити email не займаний (ExistsByEmailAsync)
    - [ ] Перевірити пароль (мін 8 символів, бажано спеціальні символи)
    - [ ] Хешувати пароль (HashPassword)
    - [ ] Створити User (is_organizer = Role=="Organizer")
    - [ ] Створити UserDetails
    - [ ] Створити UserPhone(s)
    - [ ] Зберегти все у БД транзакцією (repository.CreateAsync)
    - [ ] Обробити помилки (ValidationException, DuplicateEmailException)
    - [ ] Повернути RegisterUserResponse
- [ ] Написати unit-тести
- [ ] Зареєструвати сервіси в Program.cs

#### Сабтаска 2.1.4: Бекенд: REST endpoint для реєстрації **[1 SP]**
- [ ] Створити контролер `AuthController.cs`
- [ ] Реалізувати POST `/api/auth/register`:
  - [ ] Атрибут [HttpPost("register")]
  - [ ] Атрибут [AllowAnonymous]
  - [ ] Викликати authenticationService.RegisterAsync()
  - [ ] Повернути 201 Created з RegisterUserResponse
  - [ ] Повернути 400 BadRequest для validation errors
  - [ ] Повернути 409 Conflict якщо email існує
  - [ ] Обробити помилки (500)
- [ ] Написати integration-тести

#### Сабтаска 2.1.5: Фронтенд: RegisterForm та валідація **[2 SP]**
- [ ] Створити `RegisterForm.vue` у `/client/src/components/forms`
- [ ] Додати поля:
  - [ ] Email (email input, required, async validation)
  - [ ] Пароль (password input, required, min 8)
  - [ ] Підтвердження пароля (password, must match)
  - [ ] ПІБ (text input, required, max 255)
  - [ ] Телефон (tel input, required або optional)
  - [ ] Дата народження (date picker, required)
  - [ ] Роль (radio buttons: Організатор / Гравець, required)
- [ ] Реалізувати client-side валідацію:
  - [ ] Обов'язкові поля
  - [ ] Email format
  - [ ] Пароль мінімум 8 символів
  - [ ] Паролі збігаються
  - [ ] Телефон формат (якщо обов'язковий)
- [ ] Реалізувати async email uniqueness check (при blur):
  - [ ] Виклик tournamentService або authService
  - [ ] Показати "Email вже зареєстрований" якщо дублюється
- [ ] Додати password strength meter (слабкий/середній/сильний):
  - [ ] Перевіряти наявність цифр, спеціальних символів, uppercase
- [ ] Реалізувати submit:
  - [ ] Валідувати на client
  - [ ] Loading state на кнопці
  - [ ] Виклик authService.register()
  - [ ] Обробка помилок (email taken, validation, server error)
  - [ ] Success message та redirect на LoginPage
- [ ] Стилізувати форму (responsive, гарний дизайн)

#### Сабтаска 2.1.6: Фронтенд: RegisterPage та маршрутизація **[0.75 SP]**
- [ ] Створити `RegisterPage.vue` у `/client/src/pages`
- [ ] Розмістити RegisterForm на сторінці
- [ ] Додати заголовок/опис сторінки
- [ ] Додати лінк "Уже маєте акаунт? Увійдіть" → на LoginPage
- [ ] Додати маршрут `/register` у `router/index.ts`
- [ ] Добавить auth guard: redirect авторизованих на `/dashboard`

#### Сабтаска 2.1.7: Фронтенд: Сервіс API та типи **[0.75 SP]**
- [ ] Створити `services/authService.ts` з методом:
  - [ ] `register(data: IRegisterRequest): Promise<IAuthResponse>`
  - [ ] POST запит на `/api/auth/register`
  - [ ] Обробка помилок (400, 409, 500)
- [ ] Створити типи `types/Auth.ts`:
  - [ ] `IRegisterRequest`, `IUser`, `IAuthResponse`
- [ ] Логування

### Юзер Сторі: Валідація та помилки форм [3 SP]
##### Сабтаска US.1: Бекенд: Стандартизований формат помилок [1 SP]

    Створити клас ApiErrorResponse:
        Властивості: code, message, errors (Dictionary)
        Приклад: { "code": "VALIDATION_ERROR", "message": "Помилка", "errors": { "email": ["Email вже існує"] } }
    Створити middleware GlobalExceptionHandlerMiddleware:
        Перехоплювати exceptions
        Повертати ApiErrorResponse з відповідним status code (400, 401, 403, 404, 500)
    Зареєструвати middleware у Program.cs

#### Сабтаска US.2: Бекенд: Server-side валідація [1 SP]

    У кожному сервісі додати базову валідацію:
        Email формат і унікальність
        Пароль мінімум 8 символів
        Дати: не у минулому, логічний порядок
        Обов'язкові поля
        Max кількість учасників >= Min
    Вибросити ValidationException з errors dict
    Unit-тести для критичних випадків

#### Сабтаска US.3: Фронтенд: Basic client-side валідація + обробка помилок [1 SP]

    У кожній формі додати:
        Required validation на обов'язкові поля
        Email format validation
        Пароль мінімум 8 символів
        Дати: не у минулому
        Cross-field: дата закриття <= дата початку
    При submit:
        Якщо невалідна → показати помилки під полями (червоний текст, червона рамка)
        Якщо валідна → відправити запит
    При error response (400):
        Показати помилки під полями з бекенда
        Fokus на перше поле з помилкою
    При submit error (500) → show toast "Помилка сервера"
    При успіху → show success toast "Успішно!"


---

### US 2.2: Як користувач, я хочу увійти в систему, щоб користуватися функціоналом

#### Сабтаска 2.2.1: Бекенд: JWT Token Generation та Login Logic **[1.5 SP]**
- [ ] Додати до IAuthenticationService метод `LoginAsync(LoginRequest)`
- [ ] Реалізувати у AuthenticationService:
  - [ ] GetByEmailAsync для знаходження користувача
  - [ ] Перевірити що користувач існує
  - [ ] Перевірити deleted_at IS NULL
  - [ ] Перевірити account_state = active (вибросити ForbiddenException)
  - [ ] VerifyPassword та порівняти з password_hash
  - [ ] Якщо невірний пароль → вибросити UnauthorizedException
- [ ] Створити утилітний клас `JwtTokenGenerator.cs`:
  - [ ] Встановити configuration для JWT (IssuerSigningKey, Issuer, Audience, Expiration)
  - [ ] Метод GenerateAccessToken(User user): string
    - [ ] Payload: userId, email, role (isOrganizer), isOrganizer
    - [ ] Expiration: 30 хв
    - [ ] Підписати токен
  - [ ] Метод GenerateRefreshToken(): string (опціонально)
- [ ] Написати unit-тести для JWT
- [ ] Додати rate limiting на login спроби (запобігти brute force)
- [ ] Додати логування login спроб (audit trail)
- [ ] Написати unit-тести

#### Сабтаска 2.2.2: Бекенд: REST endpoint та DTO для входу **[1 SP]**
- [ ] Створити DTO `LoginRequest` (Email, Password)
- [ ] Створити DTO `LoginResponse` (AccessToken, User, ExpiresIn)
- [ ] Створити DTO `UserDto` (Id, Email, FullName, IsOrganizer) - безпечна інформація
- [ ] Реалізувати POST `/api/auth/login` в AuthController:
  - [ ] Атрибут [HttpPost("login")]
  - [ ] Атрибут [AllowAnonymous]
  - [ ] Викликати authenticationService.LoginAsync()
  - [ ] Повернути 200 OK з LoginResponse
  - [ ] Повернути 401 Unauthorized для invalid credentials
  - [ ] Повернути 403 Forbidden для заблокованого акаунту
  - [ ] Обробити помилки
- [ ] Написати integration-тести

#### Сабтаска 2.2.3: Фронтенд: Auth Store (Pinia) та state management **[1.5 SP]**
- [ ] Створити `stores/authStore.ts` (Pinia):
  - [ ] State: currentUser, isAuthenticated, token, refreshToken, isLoading, error
  - [ ] Getters: isOrganizer, isPlayer, isAuthenticated, userName
  - [ ] Actions:
    - [ ] login(credentials): викликати authService.login, зберегти токен, оновити state
    - [ ] logout: очистити токен, reset state
    - [ ] initializeAuth: завантажити токен з localStorage при app init
    - [ ] setCurrentUser(user): оновити currentUser
  - [ ] Mutations: setToken, setUser, clearAuth
- [ ] Реалізувати persistence (localStorage):
  - [ ] Зберігати token та user в localStorage
  - [ ] Завантажувати при app init
- [ ] Написати unit-тести для store

#### Сабтаска 2.2.4: Фронтенд: API Interceptor та Authorization Headers **[1 SP]**
- [ ] Налаштувати axios interceptor:
  - [ ] На кожний запит додавати Authorization header: `Authorization: Bearer ${token}`
  - [ ] На помилку 401: redirect на `/login`, очистити token
  - [ ] На помилку 403: показати "Доступ заборонений"
- [ ] Створити `api/axiosInstance.ts`:
  - [ ] Ініціалізація axios з базовим URL
  - [ ] Request interceptor для додавання токена
  - [ ] Response interceptor для обробки помилок
- [ ] Тестування interceptor

#### Сабтаска 2.2.5: Фронтенд: LoginForm та сторінка входу **[1.5 SP]**
- [ ] Створити `LoginForm.vue` у `/client/src/components/forms`
- [ ] Додати поля:
  - [ ] Email (email input, required)
  - [ ] Пароль (password input, required)
- [ ] Реалізувати client-side валідацію
- [ ] Додати checkbox "Запам'ятати мене" (опціонально)
- [ ] Додати лінк "Забули пароль?" (для майбутнього)
- [ ] Реалізувати submit:
  - [ ] Loading state
  - [ ] Виклик authService.login()
  - [ ] Обробка помилок (invalid credentials, account locked, server error)
  - [ ] Store токен у authStore та localStorage
  - [ ] Redirect на `/dashboard` або на попередню сторінку
- [ ] Стилізувати форму
- [ ] Створити `LoginPage.vue` із формою
- [ ] Додати маршрут `/login`
- [ ] Auth guard: redirect авторизованих на dashboard

#### Сабтаска 2.2.6: Фронтенд: Сервіс API та глобальні обробники **[0.75 SP]**
- [ ] До authService.ts додати метод:
  - [ ] `login(credentials: ILoginRequest): Promise<IAuthResponse>`
  - [ ] POST на `/api/auth/login`
  - [ ] Обробка помилок
- [ ] Розширити типи `types/Auth.ts`:
  - [ ] `ILoginRequest`, `ILoginResponse`
- [ ] Налаштувати глобальний error handler для 401/403

---

### US 2.3: Як гість, я хочу обрати роль під час реєстрації

#### Сабтаска 2.3.1: Бекенд та фронтенд: Розширення функціонала для ролей **[0.75 SP]**
- [ ] У RegisterUserRequest вже є поле Role (з US 2.1)
- [ ] У RegisterForm додати radio buttons для вибору ролі:
  - [ ] "Організатор" (organizer)
  - [ ] "Гравець" (player)
  - [ ] Додати описи для кожної ролі
  - [ ] Required
- [ ] Передати Role у RegisterUserRequest
- [ ] У AuthenticationService.RegisterAsync встановити:
  - [ ] is_organizer = (request.Role == "organizer")
- [ ] Написати unit-тест для встановлення ролі

#### Сабтаска 2.3.2: Фронтенд: Auth Guards та RBAC **[1.25 SP]**
- [ ] Додати `router/authGuard.ts`:
  - [ ] Перевірити isAuthenticated
  - [ ] Перевірити роль користувача (isOrganizer для protected routes)
  - [ ] Redirect неавторизованих на `/login`
  - [ ] Redirect авторизованих з `/login` та `/register` на `/dashboard`
- [ ] На приватних маршрутах (CreateTournament, EditTournament) додати guard для organizers
- [ ] На приватних маршрутах (JoinTournament) додати guard для players
- [ ] Написати unit-тести для guards

#### Сабтаска 2.3.3: Фронтенд: Умовне рендерування на основі ролі **[1 SP]**
- [ ] Створити компонент `RoleBasedComponent.vue` або використовувати v-if:
  - [ ] Приховати кнопку "Створити турнір" для гравців
  - [ ] Приховати кнопку "Редагувати учасників" для гравців
  - [ ] Показати для гравців кнопку "Приєднатися до турніру"
  - [ ] Показати для організаторів панель управління
- [ ] На navbar:
  - [ ] Показати різні меню для organizer vs player
  - [ ] Показати dropdown меню користувача з ім'ям та роллю
- [ ] У auth store надати getters `isOrganizer`, `isPlayer`

#### Сабтаска 2.3.4: Бекенд: Авторизація на niveau контролера **[0.75 SP]**
- [ ] На endpoint'ах що потребують organizer (CreateTournament, UpdateTournament):
  - [ ] Додати перевірку `isOrganizer` у контролері
  - [ ] Вибросити ForbiddenException якщо не організатор
- [ ] Написати integration-тести

---

## Епік 3: Управління учасниками турніру

### US 3.1: Як організатор, я хочу додати учасника до турніру, щоб сформувати список учасників

#### Сабтаска 3.1.1: Налаштування БД для команд та учасників **[1.5 SP]**
- [ ] Створити міграцію PostgreSQL для таблиці `teams`
- [ ] Додати колонки (id, name, tournament_id, is_disqualified, created_at, updated_at)
- [ ] Додати UNIQUE (name, tournament_id)
- [ ] Додати CASCADE delete від tournaments
- [ ] Створити таблицю `user_teams`:
  - [ ] Колонки (id, user_id, team_id, created_at)
  - [ ] UNIQUE (user_id, team_id)
  - [ ] CASCADE delete від teams
- [ ] Створити індекси (tournament_id, user_id)
- [ ] Запустити міграції
- [ ] Створити доменні моделі:
  - [ ] `Team.cs` (Id, Name, TournamentId, IsDisqualified, CreatedAt, UpdatedAt)
  - [ ] `UserTeam.cs` (Id, UserId, TeamId, CreatedAt)
- [ ] Додати навігаційні властивості

#### Сабтаска 3.1.2: Бекенд: Repository та Service для учасників **[1.5 SP]**
- [ ] Створити інтерфейс `ITeamRepository` з методами:
  - [ ] `CreateAsync(Team team)`
  - [ ] `GetByIdAsync(int id)`
  - [ ] `GetByTournamentIdAsync(int tournamentId)`
- [ ] Реалізувати `TeamRepository.cs`
- [ ] Написати unit-тести
- [ ] Створити інтерфейс `IParticipantService` з методами:
  - [ ] `AddParticipantAsync(int tournamentId, int userId)`
  - [ ] `RemoveParticipantAsync(int tournamentId, int userId)`
  - [ ] `GetParticipantsAsync(int tournamentId)`
  - [ ] `GetParticipantCountAsync(int tournamentId)`
- [ ] Реалізувати `ParticipantService.cs`:
  - [ ] Валідація лімітів
  - [ ] Перевірка дублювання
  - [ ] Обробка помилок
- [ ] Написати unit-тести

#### Сабтаска 3.1.3: Бекенд: REST endpoints для управління учасниками **[1.25 SP]**
- [ ] Створити `ParticipantsController.cs`
- [ ] Реалізувати POST `/api/tournaments/{id}/participants`:
  - [ ] Валідація статусу турніру
  - [ ] Перевірка ліміту учасників
  - [ ] Добавлення користувача
  - [ ] Повернути 201 Created
- [ ] Реалізувати DELETE `/api/tournaments/{id}/participants/{userId}`:
  - [ ] Видалення користувача
  - [ ] Повернути 204 No Content
- [ ] Реалізувати GET `/api/tournaments/{id}/participants`:
  - [ ] Список з pagination
  - [ ] Повернути 200 OK
- [ ] Додати авторизацію (тільки організатор)
- [ ] Написати integration-тести

#### Сабтаска 3.1.4: Фронтенд: Форма добавлення учасника **[1.5 SP]**
- [ ] Створити компонент `AddParticipantForm.vue`
- [ ] Поля:
  - [ ] Пошук користувача (autocomplete/dropdown по email)
  - [ ] Завантажити список користувачів з API
- [ ] Реалізувати пошук користувачів (по email)
- [ ] Кнопка "Додати"
- [ ] Обробка помилок (макс досягнуто, вже додан, не знайдено)
- [ ] Success message
- [ ] Refresh списку учасників

#### Сабтаска 3.1.5: Фронтенд: Таб учасників на деталях турніру **[1.5 SP]**
- [ ] Створити компонент `ParticipantsList.vue`
- [ ] Таблиця з колонками:
  - [ ] Ім'я
  - [ ] Email
  - [ ] Дата приєднання
  - [ ] Дії (видалити для організатора)
- [ ] Pagination/infinite scroll
- [ ] Фільтрування/пошук учасників
- [ ] Кнопка "Додати учасника" (для організатора)
- [ ] Confirmation діалог перед видаленням
- [ ] Real-time обновлення

#### Сабтаска 3.1.6: Фронтенд: Сервіс API та типи **[0.75 SP]**
- [ ] Створити `services/participantService.ts`:
  - [ ] `addParticipant(tournamentId: number, userId: number)`
  - [ ] `removeParticipant(tournamentId: number, userId: number)`
  - [ ] `getParticipants(tournamentId: number)`
- [ ] Створити типи `types/Participant.ts`

---

### US 3.2: Як організатор, я хочу видалити учасника, щоб змінити склад турніру

#### Сабтаска 3.2.1: Бекенд: Логіка видалення учасника **[1 SP]**
- [ ] До ParticipantService додати метод `RemoveParticipantAsync`:
  - [ ] Перевірити що турнір не почався (status != IN_PROGRESS)
  - [ ] Перевірити що учасник існує
  - [ ] Видалити записи з user_teams
  - [ ] Вибросити exception якщо видалення не дозволено
- [ ] Написати unit-тести

#### Сабтаска 3.2.2: Бекенд: REST endpoint для видалення **[0.75 SP]**
- [ ] Реалізувати DELETE `/api/tournaments/{id}/participants/{userId}` (вже частково в 3.1.3)
- [ ] Обробка помилок (турнір у прогресі, учасник не знайдений)
- [ ] Integration-тест

#### Сабтаска 3.2.3: Фронтенд: Кнопка видалення в списку учасників **[1 SP]**
- [ ] У ParticipantsList додати кнопку "Видалити" для кожного учасника
- [ ] Видима тільки для організатора та тільки до REGISTRATION_CLOSED
- [ ] Confirmation діалог: "Видалити [ім'я] з турніру?"
- [ ] Loading state
- [ ] Error handling
- [ ] Success message та refresh списку

---

### US 3.3: Як організатор, я хочу бачити список учасників, щоб контролювати заповнення турніру

#### Сабтаска 3.3.1: Бекенд: Розширена інформація в ендпоінті **[1 SP]**
- [ ] До GET `/api/tournaments/{id}/participants` додати:
  - [ ] Сортування (по імені, по даті приєднання)
  - [ ] Пошук (по email, по імені)
  - [ ] Фільтрування (опціонально)
  - [ ] Повна інформація про кожного учасника
- [ ] Написати integration-тест

#### Сабтаска 3.3.2: Фронтенд: Розширена таблиця учасників **[1.5 SP]**
- [ ] Сортування по колонкам (клік на заголовок)
- [ ] Пошук по імені/email
- [ ] Фільтрування по даті приєднання (опціонально)
- [ ] Export до CSV (опціонально)
- [ ] Відображення загальної кількості

---

## Епік 4: Автоматична генерація турнірної сітки

### US 4.1: Як організатор, я хочу отримати автоматично згенеровану турнірну сітку, щоб не виконувати це вручну

#### Сабтаска 4.1.1: Бекенд: Сервіс генерації сітки (완료 в 1.2.1 і 1.2.2) **[2 SP]**
- [ ] Алгоритм single elimination вже реалізований
- [ ] BracketGenerationService.GenerateBracketAsync готовий
- [ ] Додати покращення:
  - [ ] Shuffle учасників перед генерацією (опціонально)
  - [ ] Seed розподіл (опціонально)
  - [ ] Логування деталей генерації

#### Сабтаска 4.1.2: Бекенд: Автоматична генерація при закритті реєстрації **[1 SP]**
- [ ] Створити hosted service `BracketGenerationBackgroundService`
- [ ] Запланована задача: кожну хвилину перевіряти турніри з:
  - [ ] registration_deadline < CURRENT_TIMESTAMP
  - [ ] status = REGISTRATION_CLOSED
  - [ ] немає матчів
- [ ] Автоматично генерувати сітку
- [ ] Обновити статус на IN_PROGRESS (опціонально)
- [ ] Написати unit-тести

#### Сабтаска 4.1.3: Фронтенд: Кнопка та UI для генерації сітки **[1.5 SP]**
- [ ] Компонент `GenerateBracketButton.vue` (вже розпочатий)
- [ ] Видима тільки для організатора
- [ ] Видима тільки коли status = REGISTRATION_CLOSED
- [ ] Реалізувати клік → Confirmation діалог
- [ ] Loading under на час генерації
- [ ] Error handling
- [ ] Success message та auto-refresh сітки

#### Сабтаска 4.1.4: Фронтенд: Таб сітки з матчами **[2 SP]**
- [ ] Компонент `BracketVisualization.vue` (вже розпочатий)
- [ ] Відображення матчів по рівнях
- [ ] Правильна позиція у дереві
- [ ] Інформація про матч (Team A vs Team B, статус)
- [ ] Можливість розширити детаілі матчу
- [ ] Real-time обновлення при змінах

---

### US 4.2: Як організатор, я хочу отримати коректну структуру матчів, щоб турнір проходив без помилок

#### Сабтаска 4.2.1: Бекенд: Валідація структури при генерації **[1.25 SP]**
- [ ] У BracketGenerationService додати валідацію:
  - [ ] Всі матчі мають unіquе (tournament_id, level, order_number)
  - [ ] Всі матчи мають валідні team_ids
  - [ ] Кількість матчів відповідає формулі
  - [ ] Всі учасники покрити матчами
- [ ] Вибросити exception якщо щось не так
- [ ] Написати unit-тести з граничними випадками

#### Сабтаска 4.2.2: Бекенд: Обробка непарної кількості учасників (Bye) **[1.5 SP]**
- [ ] У генерації розрахувати bye матчи:
  - [ ] Кількість bye = 2^n - participantCount
  - [ ] Розмістити bye у першому раунді
  - [ ] Позначити матчи з bye (team_b_id = NULL)
- [ ] Реалізувати логіку: якщо team_b = NULL → автоматичне просування team_a
- [ ] Написати unit-тести з 3, 5, 6, 7 учасниками

#### Сабтаска 4.2.3: Фронтенд: Відображення Bye матчів **[1 SP]**
- [ ] У BracketVisualization показати bye як "Автоматичний прохід"
- [ ] Відзначити bye матч (спеціальний стиль)
- [ ] Показати результат bye як вже заповнений

---

### US 4.3: Як організатор, я хочу, щоб система перевіряла кількість учасників перед генерацією

#### Сабтаска 4.3.1: Бекенд: Валідація мінімальної кількості **[0.75 SP]**
- [ ] У BracketGenerationService.ValidateBracketGenerationAsync():
  - [ ] Перевірити участниFound >= min_teams
  - [ ] Перевірити участниFound <= max_teams
  - [ ] Вибросити ValidationException якщо не пройде
- [ ] Написати unit-тести

#### Сабтаска 4.3.2: Фронтенд: Повідомлення про неможливість генерації **[0.75 SP]**
- [ ] При кліку на GenerateBracketButton перевірити валідність
- [ ] Якщо мало учасників → показати повідомлення: "Мінімум [число] учасників"
- [ ] Якщо забагато → показати: "Максимум [число] учасників"
- [ ] Неактивна кнопка + tooltip з причиною

---

## Епік 5: Внесення результатів матчів

### US 5.1: Як організатор, я хочу внести результат матчу, щоб зафіксувати результат гри

#### Сабтаска 5.1.1: Бекенд: Модель та DTO для результатів **[1 SP]**
- [ ] Розширити `Match.cs`:
  - [ ] Додати поля team_a_score, team_b_score
  - [ ] Додати поле status (Scheduled, InProgress, Completed)
- [ ] Створити DTO `SubmitMatchResultRequest`:
  - [ ] team_a_score, team_b_score, winner_id (nullable)
  - [ ] Атрибути валідації ([Range])
- [ ] Створити DTO `MatchResultDto`

#### Сабтаска 5.1.2: Бекенд: Сервіс для обробки результатів **[1.5 SP]**
- [ ] Створити інтерфейс `IMatchResultService`
- [ ] Реалізувати `MatchResultService.cs`:
  - [ ] Метод `SubmitMatchResultAsync(int matchId, SubmitMatchResultRequest)`:
    - [ ] Отримати матч
    - [ ] Перевірити статус матчу (не COMPLETED)
    - [ ] Перевірити турнір у статусі IN_PROGRESS
    - [ ] Валідувати winner_id (або NULL для tie)
    - [ ] Оновити team_a_score, team_b_score, winner_id, status = COMPLETED
    - [ ] Обновити updated_at
    - [ ] Зберегти у БД
    - [ ] Повернути оновлений матч
  - [ ] Метод `ValidateMatchResultAsync(int matchId, SubmitMatchResultRequest)`:
    - [ ] Перевіркa всіх правил
- [ ] Написати unit-тести

#### Сабтаска 5.1.3: Бекенд: REST endpoint для внесення результату **[1 SP]**
- [ ] Створити `MatchResultsController.cs`
- [ ] Реалізувати POST `/api/tournaments/{id}/matches/{matchId}/result`:
  - [ ] [Authorize] та перевірка organizer
  - [ ] Викликати matchResultService.SubmitMatchResultAsync()
  - [ ] Повернути 200 OK з оновленим матчем
  - [ ] Обробити помилки (400, 403, 404, 409)
- [ ] Написати integration-тести

#### Сабтаска 5.1.4: Фронтенд: Форма внесення результату **[1.5 SP]**
- [ ] Створити `MatchResultForm.vue`
- [ ] Поля:
  - [ ] Score Team A (number, required, >= 0)
  - [ ] Score Team B (number, required, >= 0)
  - [ ] Winner selection (dropdown: Team A / Team B / Tie)
  - [ ] Notes (textarea, optional)
- [ ] Реалізувати валідацію
- [ ] Кнопка "Зберегти результат"
- [ ] Loading state
- [ ] Error handling
- [ ] Success message

#### Сабтаска 5.1.5: Фронтенд: Модальне вікно редагування результату на сітці **[1 SP]**
- [ ] Клік на матч → модальне вікно з MatchResultForm
- [ ] Переповнити форму поточними даними (якщо результат вже внесений)
- [ ] Кнопка Submit
- [ ] Успішний результат → закрити модаль, refresh матча на сітці

---

### US 5.2: Як організатор, я хочу, щоб система автоматично визначила переможця, щоб забезпечити коректне просування турніру

#### Сабтаска 5.2.1: Бекенд: Логіка визначення та просування переможця **[1.5 SP]**
- [ ] До MatchResultService додати метод `AdvanceWinnerAsync(int matchId)`:
  - [ ] Отримати матч та його winner_id
  - [ ] Знайти наступний матч (level - 1)
  - [ ] Визначити позицію (team_a або team_b) в наступному матчі
  - [ ] Обновити team_a_id або team_b_id в наступному матчі
  - [ ] Якщо наступний матч неповний → залишити, якщо повний → готово
  - [ ] Обновити updated_at в наступному матчі
- [ ] Написати unit-тести для різних рівнів

#### Сабтаска 5.2.2: Бекенд: Автоматичне завершення турніру **[1 SP]**
- [ ] До MatchResultService додати метод `CheckTournamentCompletionAsync(int tournamentId)`:
  - [ ] Перевірити що всі матчи completed
  - [ ] Якщо так → обновити tournament.status = COMPLETED
  - [ ] Записати час завершення
- [ ] Викликати при кожному SubmitMatchResult
- [ ] Написати unit-тест

#### Сабтаска 5.2.3: Фронтенд: Real-time обновлення сітки **[1.5 SP]**
- [ ] Після успішного внесення результату:
  - [ ] Оновити матч на сітці (показати результат)
  - [ ] Оновити наступний матч (показати команду)
  - [ ] Animate заповнення наступного матчу
- [ ] Refresh деталей турніру (статус, дата завершення)
- [ ] WebSocket eventos (опціонально) або polling

---

## Епік 6: Перегляд деталей турніру

### US 6.1: Як користувач, я хочу переглянути деталі турніру, щоб розуміти його стан

#### Сабтаска 6.1.1: Бекенд: Розширена інформація в GET турніру **[1 SP]**
- [ ] До GET `/api/tournaments/{id}` додати:
  - [ ] Tournament status
  - [ ] Participation count
  - [ ] Bracket status (not generated / generated / in progress / completed)
  - [ ] Current round (для in progress турнірів)
  - [ ] Winner information (якщо completed)
- [ ] Оптимізація запитів (включити пов'язані данні)

#### Сабтаска 6.1.2: Фронтенд: TournamentDetailsPage з табами **[2 SP]**
- [ ] Уже розпочата в 1.4.3
- [ ] Додати останні деталі:
  - [ ] Winner display (якщо completed)
  - [ ] Tournament timeline (draft → registration → in progress → completed)
  - [ ] Actions based on status (кнопки Generate Bracket, Close Registration, тощо)
- [ ] Responsive дизайн
- [ ] Loading skeleton

---

### US 6.2: Як гравець, я хочу бачити список учасників, щоб знати своїх суперників

#### Сабтаска 6.2.1: Фронтенд: Таб учасників для всіх користувачів **[1 SP]**
- [ ] ParticipantsList компонент видимий для всіх (read-only)
- [ ] Показати:
  - [ ] Ім'я учасника
  - [ ] Email (для організатора) або приховати (для гравців)
  - [ ] Дата приєднання
  - [ ] Кнопки видалення тільки для організатора

---

### US 6.3: Як користувач, я хочу бачити турнірну сітку, щоб розуміти структуру турніру

#### Сабтаска 6.3.1: Фронтенд: Таб сітки для всіх користувачів **[1.5 SP]**
- [ ] BracketVisualization компонент (вже розпочатий в 1.2.3)
- [ ] Видимий для всіх користувачів (read-only для гравців)
- [ ] Показати:
  - [ ] Матчі організовані по рівнях (ранні раунди → фінал)
  - [ ] Назви команд у кожному матчі
  - [ ] Результати (якщо внесені)
  - [ ] Переможця (якщо визначений)
  - [ ] Bye індикатор
- [ ] Для织织者: можливість клікнути на матч → форма внесення результату
- [ ] Для гравців: read-only перегляд

#### Сабтаска 6.3.2: Фронтенд: Візуализація Single Elimination дерева **[1.5 SP]**
- [ ] CSS/SVG для малювання ліній між матчами (опціонально)
- [ ] Правильне розташування матчів у просторі
- [ ] Масштабування для великих турнірів (zoom, scroll)
- [ ] Mobile-friendly версія (вертикальна прокрутка)
- [ ] Highlight активного матчу (текущий раунд)

---

### US 6.4: Як користувач, я хочу бачити результати матчів, щоб відстежувати хід турніру

#### Сабтаска 6.4.1: Бекенд: Ендпоінт списку результатів матчів **[1 SP]**
- [ ] Реалізувати GET `/api/tournaments/{id}/matches`:
  - [ ] Список всіх матчів турніру
  - [ ] Query parameters: level, status, team_id (фільтрування)
  - [ ] Сортування: по level, по статусу
  - [ ] Повна інформація про матч (команди, результати, переможець)
  - [ ] Pagination
- [ ] Написати integration-тест

#### Сабтаска 6.4.2: Фронтенд: Таб результатів **[1.5 SP]**
- [ ] Створити `MatchResults.vue` компонент
- [ ] Таблиця матчів з колонками:
  - [ ] Раунд (Final, 3rd Place, Semifinal, тощо)
  - [ ] Team A vs Team B
  - [ ] Score (Team A : Team B)
  - [ ] Переможець
  - [ ] Дата матчу
  - [ ] Статус
- [ ] Фільтрування по раунду
- [ ] Сортування по даті
- [ ] Розширення деталей матчу при кліку
- [ ] Для організатор: можливість редагувати результат

#### Сабтаска 6.4.3: Фронтенд: Real-time обновлення результатів **[1 SP]**
- [ ] Polling або WebSocket для отримання оновлень
- [ ] Refresh таблиці результатів при змінах
- [ ] Toast notification: "Результат матчу оновлено!"
- [ ] Update BracketVisualization одночасно

---

### US 6.5: Як організатор, я хочу керувати турніром з однієї сторінки

#### Сабтаска 6.5.1: Фронтенд: Панель організатора на деталях турніру **[1.5 SP]**
- [ ] Показати панель організатора (видима тільки організатору):
  - [ ] Кнопка "Редагувати турнір"
  - [ ] Кнопка "Закрити реєстрацію" (якщо статус REGISTRATION_OPEN)
  - [ ] Кнопка "Генерувати сітку" (якщо статус REGISTRATION_CLOSED, сітка не створена)
  - [ ] Кнопка "Завершити турнір" (якщо статус IN_PROGRESS)
  - [ ] Наявність інформації про організатор(ім'я, контакт)
- [ ] Дизайн: карточка або боковий панель
- [ ] Conditional rendering на основі статусу турніру

#### Сабтаска 6.5.2: Фронтенд: Швидкі дії організатора **[1 SP]**
- [ ] Кнопка "Закрити реєстрацію" → PATCH `/api/tournaments/{id}/status` (REGISTRATION_CLOSED)
  - [ ] Confirmation діалог
  - [ ] Auto-generate сітка (опціонально)
- [ ] Кнопка "Завершити турнір" → PATCH `/api/tournaments/{id}/status` (COMPLETED)
  - [ ] Confirmation діалог
  - [ ] Показати переможця

---

## Епік 7: Користувач приєднується до турніру (відкрита реєстрація)

### US 7.1: Як гравець, я хочу приєднатися до турніру, щоб стати учасником

#### Сабтаска 7.1.1: Бекенд: Ендпоінт для приєднання до турніру **[1.25 SP]**
- [ ] Реалізувати POST `/api/tournaments/{id}/join`:
  - [ ] [Authorize] та витяг userId
  - [ ] Перевірити turne status = REGISTRATION_OPEN
  - [ ] Перевірити registration_deadline > NOW()
  - [ ] Перевірити participant count < max_teams
  - [ ] Перевірити користувач ще не в турнірі
  - [ ] Добавити користувача до user_teams
  - [ ] Повернути 201 Created з інформацією про приєднання
  - [ ] Обробити помилки (400, 401, 403, 404, 409)
- [ ] Написати integration-тести

#### Сабтаска 7.1.2: Бекенд: Ендпоінт для виходу з турніру **[1 SP]**
- [ ] Реалізувати DELETE `/api/tournaments/{id}/join`:
  - [ ] [Authorize]
  - [ ] Перевірити registration_deadline > NOW() (тільки під час відкритої реєстрації)
  - [ ] Перевірити користувач в турнірі
  - [ ] Видалити з user_teams
  - [ ] Повернути 204 No Content
  - [ ] Обробити помилки
- [ ] Написати integration-тести

#### Сабтаска 7.1.3: Фронтенд: Сторінка відкриття турнірів **[2 SP]**
- [ ] Створити `TournamentsDiscoveryPage.vue`
- [ ] Список турнірів для приєднання:
  - [ ] Фільтр: статус = REGISTRATION_OPEN
  - [ ] Фільтр: registration_deadline > NOW()
- [ ] Карточки турнірів з інформацією:
  - [ ] Назва
  - [ ] Тема/Вид спорту
  - [ ] Дата початку
  - [ ] Організатор
  - [ ] Поточна кількість учасників / макс
  - [ ] Countdown до закриття реєстрації
  - [ ] Статус ("Відкрита", "Закривається скоро")
- [ ] Поле пошуку (по назві турніру)
- [ ] Фільтрування по темі
- [ ] Сортування (по deadline, по популярності)
- [ ] Pagination
- [ ] Responsive дизайн

#### Сабтаска 7.1.4: Фронтенд: Компонент карточки турніру **[1.5 SP]**
- [ ] Створити `TournamentCard.vue` компонент
- [ ] Інформація на карточці:
  - [ ] Назва турніру
  - [ ] Організатор
  - [ ] Тема
  - [ ] Дата початку
  - [ ] Кількість учасників (progress bar)
  - [ ] Статус реєстрації (бейдж)
  - [ ] Countdown до закриття
- [ ] Кнопка "Приєднатися" або "Уже приєдналися"
- [ ] Клік на карточку → перехід на деталі турніру
- [ ] Стилізація (гарний дизайн, responsive)

#### Сабтаска 7.1.5: Фронтенд: Логіка приєднання до турніру **[1.5 SP]**
- [ ] На TournamentCard або TournamentDetailsPage кнопка "Приєднатися"
- [ ] Клік → Confirmation діалог: "Приєднатися до [турнір]?"
- [ ] POST запит на `/api/tournaments/{id}/join`
- [ ] Loading state на час запиту
- [ ] Success message: "Ви приєднались до турніру!"
- [ ] Обновити:
  - [ ] Кнопку на "Уже приєдналися"
  - [ ] Лічильник учасників
  - [ ] Свій статус в authStore
- [ ] Error handling:
  - [ ] "Макс учасників досягнуто"
  - [ ] "Реєстрація закрита"
  - [ ] "Ви вже приєднались"
  - [ ] Server error

#### Сабтаска 7.1.6: Фронтенд: Сервіс API та типи **[0.75 SP]**
- [ ] До tournamentService.ts додати методи:
  - [ ] `joinTournament(tournamentId: number): Promise<void>`
  - [ ] `leaveTournament(tournamentId: number): Promise<void>`
- [ ] Обробка помилок
- [ ] Логування

---

### US 7.2: Як гравець, я хочу бачити, чи доступний турнір для реєстрації, щоб зрозуміти чи можу приєднатися

#### Сабтаска 7.2.1: Бекенд: Інформація про доступність турніру **[0.75 SP]**
- [ ] До GET `/api/tournaments/{id}` додати поле `isAvailableToJoin: boolean`:
  - [ ] true якщо status = REGISTRATION_OPEN AND registration_deadline > NOW() AND участників < max
  - [ ] false в інших випадках
- [ ] Додати поле `joinStatus: string`:
  - [ ] "available", "not_registered", "already_joined", "registration_closed", "full", "not_logged_in"

#### Сабтаска 7.2.2: Фронтенд: Статус доступності на карточці турніру **[1 SP]**
- [ ] На TournamentCard показати:
  - [ ] "Реєстрація відкрита" (зелений бейдж) якщо доступна
  - [ ] "Реєстрація закривається скоро" (оранжевий бейдж) якщо < 24 годин
  - [ ] "Реєстрація закрита" (червоний бейдж) якщо закрита
  - [ ] "Місця заповнені" якщо max досягнуто
- [ ] Відповідні статут кнопки:
  - [ ] "Приєднатися" (активна)
  - [ ] "Реєстрація закрита" (неактивна)
  - [ ] "Місця закінчились" (неактивна)

#### Сабтаска 7.2.3: Фронтенд: Countdown до закриття реєстрації **[1 SP]**
- [ ] На карточці показати countdown (HH:MM:SS) до registration_deadline
- [ ] Оновлювати кожну секунду
- [ ] Міняти колір за 1 годину до закриття (жовтий)
- [ ] Міняти колір коли закрито (червоний, countdown исчезає)
- [ ] Для деталей турніру: показати в Overview табі

---

### US 7.3: Як гравець, я хочу отримати підтвердження приєднання, щоб знати про свою участь у турнірі

#### Сабтаска 7.3.1: Фронтенд: Повідомлення про успішне приєднання **[0.75 SP]**
- [ ] Після успішного POST `/api/tournaments/{id}/join`:
  - [ ] Toast повідомлення: "Ви успішно приєднались до [турнір]!"
  - [ ] В тексті показати дату початку турніру
- [ ] Redirect на TournamentDetailsPage
- [ ] На деталях показати: "Ви є учасником цього турніру"

#### Сабтаска 7.3.2: Бекенд: Email повідомлення про приєднання (опціонально) **[1 SP]**
- [ ] Після успішного приєднання:
  - [ ] Відправити email з підтвердженням
  - [ ] Включити: назву турніру, дату початку, організатора, лінк на турнір
  - [ ] Використати email service (SendGrid, Mailgun, тощо - опціонально)
- [ ] Unit-тест для email service

---

### US 7.4: Як гравець, я хочу мати можливість скасувати свою заявку до моменту закриття реєстрації на турнір

#### Сабтаска 7.4.1: Фронтенд: Кнопка виходу з турніру **[1 SP]**
- [ ] На TournamentDetailsPage (коли користувач приєднаний):
  - [ ] Кнопка "Скасувати участь" або "Вийти з турніру"
  - [ ] Видима тільки під час відкритої реєстрації (registration_deadline > NOW())
  - [ ] Клік → Confirmation діалог: "Ви впевнені? Ви можете приєднатись заново."
  - [ ] DELETE запит на `/api/tournaments/{id}/join`
  - [ ] Loading state
  - [ ] Success message: "Ви скасували свою участь"
  - [ ] Обновити статус на "Приєднатися"
  - [ ] Refresh участників

#### Сабтаска 7.4.2: Фронтенд: Обробка помилок при виході **[0.75 SP]**
- [ ] Якщо DELETE не дозволено:
  - [ ] "Реєстрація вже закрита"
  - [ ] "Турнір вже почався"
  - [ ] "Сітка вже згенерована"
- [ ] Показати error message
- [ ] Кнопка залишається неактивною

#### Сабтаска 7.4.3: Бекенд: Запобігання виходу після генерації сітки **[0.75 SP]**
- [ ] У DELETE `/api/tournaments/{id}/join`:
  - [ ] Перевірити що турнір ще має status = REGISTRATION_OPEN або REGISTRATION_CLOSED
  - [ ] Якщо статус >= IN_PROGRESS → вибросити exception
  - [ ] Message: "Сітка вже згенерована, вихід неможливий"
- [ ] Integration-тест

---

### US 7.5: Як гравець, я хочу бачити повідомлення про помилку, якщо не можу приєднатися, щоб розуміти причину

#### Сабтаска 7.5.1: Бекенд: Детальні повідомлення про помилки **[1 SP]**
- [ ] У POST `/api/tournaments/{id}/join` повертати точне повідомлення:
  - [ ] 400: "Реєстрація закрита"
  - [ ] 403: "Ви не авторизовані"
  - [ ] 409: "Ви вже приєднались до цього турніру"
  - [ ] 409: "Макс кількість учасників досягнута"
  - [ ] 404: "Турнір не знайдено"
  - [ ] 500: "Внутрішня помилка серверу"
- [ ] Кожна помилка має код та user-friendly текст

#### Сабтаска 7.5.2: Фронтенд: Відображення помилок приєднання **[1 SP]**
- [ ] При помилці POST:
  - [ ] Показати modal або alert з текстом помилки
  - [ ] Надати поясненням (наприклад, "Реєстрація закривається о [дата]")
  - [ ] Кнопка "OK" або "Закрити"
  - [ ] Не закривати діалог приєднання (дозволити спробувати ще раз)
- [ ] Different styling для різних типів помилок (warning, error)

---

### US 7.6: Як організатор, я хочу керувати статусом реєстрації (відкрити/закрити)

#### Сабтаска 7.6.1: Бекенд: Ендпоінт для управління статусом реєстрації **[1 SP]**
- [ ] Реалізувати PATCH `/api/tournaments/{id}/registration-status`:
  - [ ] [Authorize] та перевірка на організатора
  - [ ] Прийняти `isOpen: boolean`
  - [ ] Якщо true → status = REGISTRATION_OPEN (якщо status = DRAFT)
  - [ ] Якщо false → status = REGISTRATION_CLOSED
  - [ ] Обновити updated_at
  - [ ] Повернути 200 OK з оновленим турніром
  - [ ] Integration-тест

#### Сабтаска 7.6.2: Фронтенд: Кнопка управління реєстрацією **[1 SP]**
- [ ] На організатор панелі TournamentDetailsPage:
  - [ ] Кнопка "Закрити реєстрацію" (коли REGISTRATION_OPEN)
  - [ ] Кнопка "Відкрити реєстрацію" (коли REGISTRATION_CLOSED і status не IN_PROGRESS)
  - [ ] Confirmation діалог перед дією
  - [ ] Loading state
  - [ ] Success message
  - [ ] Refresh деталей турніру

---

### US 7.7: Як організатор, я хочу бачити real-time обновлення кількості учасників

#### Сабтаска 7.7.1: Бекенд: WebSocket або Server-Sent Events (опціонально) **[2 SP]**
- [ ] Налаштувати WebSocket для real-time обновлень:
  - [ ] На сервері: SignalR hub для турнірів
  - [ ] Broadcast: `ParticipantJoined`, `ParticipantLeft`
  - [ ] Включити інформацію: tournament_id, participant_count, user_id
- [ ] Або використати polling (простіше, менш ефективно)

#### Сабтаска 7.7.2: Фронтенд: Real-time оновлення учасників **[1.5 SP]**
- [ ] На панелі:
  - [ ] Підписатись на WebSocket channel `/tournaments/{id}`
  - [ ] При отриманні івенти `ParticipantJoined`:
    - [ ] Обновити лічильник учасників
    - [ ] Додати користувача до таблиці (якщо видно)
    - [ ] Animate добавлення (fade in)
    - [ ] Toast: "[ім'я] приєднався"
  - [ ] При event `ParticipantLeft`:
    - [ ] Обновити лічильник
    - [ ] Видалити з таблиці
    - [ ] Animate видалення (fade out)
    - [ ] Toast: "[ім'я] вийшов"
- [ ] Автоматичне оновлення progress bar (участників/макс)

#### Сабтаска 7.7.3: Фронтенд: Оновлення статусу "Місця закінчились" **[0.75 SP]**
- [ ] Коли участників = максимум:
  - [ ] На карточці турніру показати "Місця закінчились"
  - [ ] Кнопка "Приєднатися" → неактивна
  - [ ] На сторінці открытия: перемістити турнір вниз або відфільтрувати
- [ ] При виході користувача:
  - [ ] Знову показати "Приєднатися"
  - [ ] Кнопка стає активною

