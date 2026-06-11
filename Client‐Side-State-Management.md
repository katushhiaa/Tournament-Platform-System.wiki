<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>Загальний опис</h2>
<p>Клієнтська частина Tournament Platform побудована на <strong>Vue 3</strong> і використовує <strong>Pinia</strong> як бібліотеку глобального управління станом. Наразі в застосунку є один глобальний стор — <code>authStore</code> — який відповідає за стан автентифікації, ідентифікацію користувача та збереження сесії між перезавантаженнями сторінки.</p>
<hr>
<h2>authStore</h2>
<p><strong>Файл:</strong> <code>client/src/stores/authStore.ts</code><br>
<strong>Ідентифікатор стору:</strong> <code>auth</code></p>
<h3>Призначення</h3>
<p>Керує сесією автентифікованого користувача: зберігає токен доступу, рефреш-токен та профіль користувача у реактивному стані Pinia, а також дублює їх у <code>localStorage</code>, щоб сесія не скидалась після перезавантаження сторінки.</p>
<hr>
<h3>Стан (State)</h3>

Поле | Тип | Опис
-- | -- | --
currentUser | IUser \| null | Профіль автентифікованого користувача (id, ім'я, email, роль)
token | string \| null | JWT токен доступу для запитів до API
refreshToken | string \| null | Рефреш-токен для оновлення токена доступу
isLoading | boolean | true поки виконується запит на вхід
error | string \| null | Повідомлення про помилку після невдалої спроби входу


<hr>
<h3>Дії (Actions)</h3>
<h4><code>initializeAuth()</code></h4>
<p>Викликається один раз при запуску застосунку (наприклад, в <code>App.vue</code> або у guard-і роутера <code>beforeEach</code>). Зчитує <code>localStorage</code> і відновлює <code>token</code>, <code>refreshToken</code> та <code>currentUser</code> у стані Pinia. Під час відновлення застосовується нормалізація ролі.</p>
<h4><code>login(credentials: ILoginRequest)</code></h4>
<p>Асинхронна дія. Викликає <code>authService.login()</code>, після чого передає відповідь у <code>setAuth()</code>. Встановлює <code>isLoading</code> на час запиту та записує повідомлення про помилку в <code>error</code> у разі невдачі. Прокидає помилку далі, щоб компонент міг обробити UI-зворотний зв'язок.</p>
<h4><code>logout()</code> / <code>clearAuth()</code></h4>
<p>Очищає всі поля стану та видаляє всі три ключі з <code>localStorage</code>. <code>logout()</code> — публічна точка входу; <code>clearAuth()</code> містить реалізацію і може також викликатись напряму (наприклад, перехоплювачем API при отриманні відповіді 401).</p>
<h4><code>setAuth(payload: IAuthResponse)</code></h4>
<p>Зручний метод, який викликається після успішного входу. Делегує виклики до <code>setToken()</code> та <code>setUser()</code> в одній операції.</p>
<h4><code>setToken(token, refreshToken?)</code></h4>
<p>Записує токен доступу (та за потреби рефреш-токен) у стан Pinia і <code>localStorage</code>. Якщо <code>refreshToken</code> має значення null або undefined — наявний рефреш-токен видаляється зі сховища.</p>
<h4><code>setUser(user: IUser)</code> / <code>setCurrentUser(user: IUser)</code></h4>
<p>Нормалізує роль, записує у <code>currentUser</code> та серіалізує користувача в <code>localStorage</code>. <code>setCurrentUser</code> є псевдонімом <code>setUser</code> для сумісності з іншими частинами застосунку.</p>
<h4><code>getDashboardRouteByRole(role: string)</code></h4>
<p>Чиста допоміжна функція. Повертає <code>'/organizer/dashboard'</code> або <code>'/player/dashboard'</code> залежно від нормалізованої ролі. Використовується роутером після входу для перенаправлення на відповідний дашборд.</p>
<hr>
<h3>Нормалізація ролі</h3>
<p>Усі значення ролі, що потрапляють до стору, проходять через <code>normalizeRole()</code>:</p>
<pre><code class="language-ts">const normalizeRole = (role: string): UserRole =&gt;
  role.toLowerCase() === 'organizer' ? 'organizer' : 'player';
</code></pre>
<p>Це гарантує, що стор завжди працює з передбачуваним значенням у нижньому регістрі — незалежно від того, що повертає бекенд (<code>'Organizer'</code>, <code>'ORGANIZER'</code>, <code>'organizer'</code> — всі обробляються однаково).</p>
<hr>
<h3>Схема потоку даних</h3>
<pre><code>Запуск застосунку
    │
    ▼
initializeAuth()  ──зчитує──▶  localStorage
    │                           (token, refreshToken, user)
    ▼
Стан Pinia відновлено
    │
    ├── isAuthenticated → guard роутера дозволяє/забороняє навігацію
    ├── isOrganizer / isPlayer → UI показує відповідні до ролі компоненти
    └── userName → відображається у навігаційній панелі

Форма входу
    │
    ▼
authStore.login(credentials)
    │
    ▼
authService.login()  ──POST /api/auth/login──▶  Бекенд
    │
    ▼
setAuth(IAuthResponse)
    ├── setToken()  ──записує──▶  localStorage (token, refreshToken)
    └── setUser()   ──записує──▶  localStorage (user JSON)
                                  Pinia стан (currentUser)

Вихід / перехоплення 401
    │
    ▼
clearAuth()
    ├── Очищає стан Pinia
    └── Видаляє ключі з localStorage
</code></pre>
<hr>
<h3>Приклад використання</h3>
<pre><code class="language-ts">import { useAuthStore } from '@/stores/authStore';

const authStore = useAuthStore();

// У guard-і роутера
if (!authStore.isAuthenticated) {
  return next('/login');
}

// Перенаправлення за роллю після входу
const route = authStore.getDashboardRouteByRole(authStore.currentUser!.role);
router.push(route);

// Вихід
authStore.logout();
</code></pre>
<hr>
<h2>Майбутні стори</h2>
<p>У міру розвитку застосунку можуть бути додані додаткові Pinia-стори:</p>
<ul>
<li><code>tournamentStore</code> — список турнірів, фільтри, стан пагінації</li>
<li><code>notificationStore</code> — черга сповіщень (toast/alert)</li>
<li><code>uiStore</code> — глобальні UI-прапорці (відкрита бічна панель, стан модальних вікон, тема)</li>
</ul>
<p>Кожен новий стор має дотримуватись тієї ж схеми: реактивний стан Pinia, збереження в <code>localStorage</code> лише там де потрібна між-сесійна персистентність, та чіткі назви дій, що описують намір.</p></body></html><!--EndFragment-->
</body>
</html>