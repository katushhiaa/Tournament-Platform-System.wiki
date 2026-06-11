# Технічний опис системи

## Огляд архітектури

Проєкт `Tournament Platform System` реалізовано як багатошарову ASP.NET Web API систему з розділенням на такі контейнери:

- `TournamentPlatformSystemWebApi.API` – REST API для клієнтської частини.
- `TournamentPlatformSystemWebApi.Application` – контракти, DTO та інтерфейси бізнес-логіки.
- `TournamentPlatformSystemWebApi.Infrastructure` – реалізації репозиторіїв, сервісів, безпеки, доступу до БД.
- `TournamentPlatformSystemWebApi.Core` – доменні сутності та алгоритми, які не прив’язані до інфраструктури.
- `TournamentPlatformSystemWebApi.Common` – загальні моделі, винятки та формат помилок.

Це дає чітке розділення відповідальностей: API відповідає за маршрути та HTTP, Application задає абстракції, Infrastructure працює з даними та безпекою, Core містить алгоритмічні частини.

## Конфігурація та запуск

У `server/TournamentPlatformSystemWebApi.API/Program.cs` задаються:

- підключення `Controllers`, `Cors`, `Swagger`, `AutoMapper`
- налаштування валідації моделей через `ApiBehaviorOptions.InvalidModelStateResponseFactory`
- конфігурація `DbContext` та репозиторіїв
- ін’єкція `IJwtTokenService`, `IAuthenticationService`, `ITournamentService`
- JWT-аутентифікація та авторизація
- глобальні middlewares: логування запитів, обробка виключень, обгортка відповідей

Файл `tournament-platform-system-secrets.json` може використовуватися для зберігання секретів, включно з JWT-ключем.

## Зони відповідальності

### API

`AuthController`, `TournamentsController`, `UserPreferencesController` та інші контролери працюють з DTO, авторизацією та перетворенням помилок у єдиний формат `ErrorResponseDto`.

У контролерах:

- `Authorize` та `Authorize(Roles = "organizer")` визначають доступ до ендпоінтів.
- валідація DTO описана за допомогою `DataAnnotations` та обробляється глобально у `Program.cs`.
- помилки сервісного рівня (`ValidationException`, `UnauthorizedAccessException`, бізнес-винятки) перетворюються на структуровані HTTP-відповіді.

### Application

У шарі Application визначені інтерфейси, DTO та запити, наприклад `IAuthenticationService`, `ITournamentService`, `RegisterUserRequest`, `LoginRequestDto`, `TournamentCreateDto`.

### Infrastructure

Сюди входять реалізації доступу до даних, шифрування паролів, зберігання файлів, JWT-сервіс та бізнес-логіка сервісів.

### Core

У `Core` реалізовані алгоритми побудови турнірної сітки та логіка посіву команд.

## JWT-авторизація та захист даних

### Генерація токенів

Клас `TournamentPlatformSystemWebApi.Infrastructure.Security.JwtTokenService` відповідає за:

- підготовку `HmacSha256` ключа з конфігурації
- генерацію `JwtSecurityToken` з клеймами:
  - `sub` – ідентифікатор користувача
  - `jti` – ID токена
  - `email` – email користувача
  - `role` – роль (`organizer` / `player`)
  - `isOrganizer` – булеве значення
- інкапсуляцію токена в рядок за допомогою `JwtSecurityTokenHandler`

Метод `GenerateRefreshToken()` створює криптографічно безпечну випадкову послідовність, закодовану як `Base64Url`.

### Налаштування в `Program.cs`

JWT-конфігурація використовує:

- `ValidateIssuerSigningKey = true`
- `IssuerSigningKey = SymmetricSecurityKey` із секретного ключа
- `ValidateIssuer = true`, `ValidateAudience = true`
- `ValidIssuer` / `ValidAudience` = `jwtOptions.Issuer`
- `ValidateLifetime = true`
- `ClockSkew = 30 секунд`
- `RoleClaimType = ClaimTypes.Role`
- `NameClaimType = JwtRegisteredClaimNames.Sub`

Це забезпечує перевірку підпису, походження, цільової аудиторії і строку дії.

### Сервіс аутентифікації

`AuthenticationService` в `server/TournamentPlatformSystemWebApi.Infrastructure/Services/AuthenticationService.cs` реалізує:

- `RegisterAsync`:
  - перевірка обов’язкових полів
  - нормалізація email у нижній регістр
  - перевірка дублювання email у репозиторії
  - валідацію пароля за регулярним виразом: мінімум 8 символів, велика літера, цифра
  - перевірку віку користувача (не менше 13 років)
  - валідацію українського номера телефону `+380XXXXXXXXX`
  - створення користувача та збереження refresh-токена у БД

- `LoginAsync`:
  - захист від брутфорсу: кешування невдалих спроб, блокування після 5 помилок на 5 хвилин
  - отримання хеша пароля з БД
  - підтвердження пароля через `IPasswordHasher`
  - створення access-токена та refresh-токена при `RememberMe`

- `RefreshAsync`:
  - перевірка наявності refresh-токена в cookie і access-токена в заголовку
  - читання та перевірка JWT за допомогою `JwtSecurityTokenHandler`
  - перевірка відповідності `sub` та `jti` у БД
  - генерація нового access-токена та нового refresh-токена
  - оновлення refresh-токена у БД

### Хешування паролів

`BcryptPasswordHasher` у `TournamentPlatformSystemWebApi.Infrastructure.Security` виконує:

- `HashPassword` з work factor `12`
- `VerifyPassword` для перевірки пароля

Це забезпечує адаптивний PBKDF-подібний захист і захищає від збереження пароля у відкритому вигляді.

### Зберігання та валідація refresh-токенів

`UserRepository.SetRefreshTokenForUser`:

- скасовує існуючі активні refresh-токени для користувача
- зберігає новий токен з полями `JwtId`, `ExpiresAt`, `IsUsed`, `IsRevoked`

`ValidateRefreshTokenForUser`:

- перевіряє відповідність `UserId`, `Token`, `JwtId`
- перевіряє, що токен не використано і не відкликано
- перевіряє термін дії
- після успішної валідації помічає токен як використаний

Це дозволяє реалізувати одноразові refresh-токени з контролем стану та захистом від повторного використання.

## Валідація записів та бізнес-логіка

### Глобальна валідація моделей

У `Program.cs` налаштовано єдиний формат помилок для `ModelState`:

- кожне поле перетворюється у `FieldError`
- результат пакується у `ErrorResponseDto`
- відповіді повертають `ValidationError` з `400 Bad Request`

Це уніфікує помилки від погано сформованих запитів.

### Валідація на рівні сервісів

`TournamentService` містить численні перевірки:

- `TournamentCreateDto` та `TournamentCreateDto` не повинні бути null
- `Title` не може бути порожнім
- назва турніру має бути унікальною для організатора
- `StartDate` не може бути в минулому
- перевірка існування виду спорту через `ThemeRepository`
- валідація розміру файлу та MIME-типу при завантаженні зображення
- перевірка прав організатора перед зміною турніру
- логіка початку турніру: кількість учасників >= 2, статус повинний бути `registration_closed`
- валідація результатів матчу: бали не від’ємні, матч не може завершитися нічиєю, переможець має відповідати учасникам
- валідація сторінкових параметрів `page`/`pageSize`

Типи помилок, що кидаються:

- `ValidationException` для невідповідних даних
- `UnauthorizedAccessException` для доступу неорганізатора
- бізнес-винятки (`TournamentAlreadyStartedException`, `InsufficientParticipantsException`) для особливих станів

### Перевірка статусу турніру

Метод `GetTournamentWithRefreshedStatusAsync` автоматично оновлює статус турніру з `REGISTRATION_OPEN` на `REGISTRATION_CLOSED`, якщо закінчився дедлайн реєстрації.

## Турнірні алгоритми

### Генератор одиночного вибування

`SingleEliminationBracketGenerator` реалізує:

- розрахунок розміру сітки як наступна ступінь двійки
- розміщення учасників за класичним посівом через рекурсивний `GetSeedOrder`
- побудову усіх раундів рекурсією у `BuildRounds`
- підтримку `bye`-пар, у яких один учасник проходить далі автоматично

Алгоритм формує перший раунд, потім рекурсивно будує наступні, заповнюючи `Match` із полями `Level`, `OrderNumber`, `TeamAId`, `TeamBId`, `TeamAName`, `TeamBName`, `IsBye`.

### Стратегії посіву

Реалізована абстракція `ISeedingStrategy`.

В прикладі проекту використовується `RandomSeedingStrategy`:

- перемішує учасників за допомогою `Random`
- повертає випадковий порядок стартових команд

Інші стратегії можуть бути додані без зміни логіки самого генератора.

### Присвоєння статусів матчам

Після генерації сітки викликається `MatchStatusHelper.AssignStatuses(matches)`, що визначає початкові стани матчів та готує їх до подальшого оновлення результатів.

## Обробка помилок і безпека API

### Response wrapping

Через middleware відповіді обробляються у єдиний формат, що забезпечує послідовний contract для фронтенду.

### Централізована обробка виключень

Middleware у `API/Middleware` ловить необроблені винятки й повертає коректний HTTP-код та структуру `ErrorResponseDto`.

### CORS

Налаштування `Cors` у `Program.cs` дозволяє запити тільки з фронтенд-адреси, заданої через `FRONTEND_ORIGIN`.

### Захист від атак на логін

Захист від підбору пароля реалізовано кешуванням неуспішних спроб:

- після 5 невдалих логінів обліковка блокується на 5 хвилин
- кеш зберігається в `IMemoryCache`

### Захист refresh-токенів

Refresh-токени зберігаються у HttpOnly cookie `refresh_token`, що унеможливлює доступ з JavaScript, і відновлюються на сервері.

