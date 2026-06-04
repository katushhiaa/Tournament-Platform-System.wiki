## Глобальний стан додатку (Global Store)

Управління глобальним станом реалізовано через бібліотеку Pinia. Наразі додаток містить один стор — `authStore`.

### authStore

**Файл:** `client/src/stores/authStore.ts`

Відповідає за авторизацію користувача: зберігання токенів, даних поточного користувача та надання методів для входу і виходу.

### State

| Поле | Тип | Опис |
|---|---|---|
| `currentUser` | `IUser \| null` | Дані поточного користувача |
| `token` | `string \| null` | JWT access token |
| `refreshToken` | `string \| null` | JWT refresh token |
| `isLoading` | `boolean` | Стан завантаження під час запиту |
| `error` | `string \| null` | Повідомлення про помилку |

### Getters

| Getter | Тип | Опис |
|---|---|---|
| `isAuthenticated` | `boolean` | Чи є валідний токен |
| `isOrganizer` | `boolean` | Чи має роль organizer |
| `isPlayer` | `boolean` | Чи має роль player |
| `userName` | `string` | Повне імʼя користувача |

### Actions

| Метод | Опис |
|---|---|
| `initializeAuth()` | Відновлює стан з localStorage при старті додатку |
| `setToken(token, refreshToken?)` | Зберігає токени в state та localStorage |
| `setUser(user)` | Зберігає дані користувача в state та localStorage |
| `setAuth(payload)` | Встановлює токени і дані користувача одночасно |
| `login(credentials)` | Виконує запит на авторизацію |
| `logout()` | Очищає стан авторизації |
| `clearAuth()` | Видаляє всі дані з state та localStorage |
| `getDashboardRouteByRole(role)` | Повертає маршрут дашборду відповідно до ролі |

### Persistency

Дані зберігаються в `localStorage` за ключами:

| Ключ | Вміст |
|---|---|
| `zvytiaha_token` | JWT access token |
| `zvytiaha_refresh_token` | JWT refresh token |
| `zvytiaha_user` | Серіалізований обʼєкт користувача |