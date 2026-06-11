<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Client-Side State Management</h1>
<h2>Overview</h2>
<p>The Tournament Platform client is built with <strong>Vue 3</strong> and uses <strong>Pinia</strong> as the global state management library. Currently the application has one global store — <code>authStore</code> — which manages all authentication state, user identity, and session persistence.</p>
<hr>
<h2>authStore</h2>
<p><strong>File:</strong> <code>client/src/stores/authStore.ts</code><br>
<strong>Store ID:</strong> <code>auth</code></p>
<h3>Purpose</h3>
<p>Manages the authenticated user's session: stores the access token, refresh token, and user profile in memory (reactive Pinia state) and persists them to <code>localStorage</code> so the session survives page reloads.</p>
<hr>
<h3>State</h3>

Field | Type | Description
-- | -- | --
currentUser | IUser \| null | The authenticated user's profile (id, name, email, role)
token | string \| null | JWT access token for API requests
refreshToken | string \| null | Refresh token for obtaining a new access token
isLoading | boolean | true while a login request is in progress
error | string \| null | Error message from the last failed login attempt


<hr>
<h3>Actions</h3>
<h4><code>initializeAuth()</code></h4>
<p>Called once at application startup (e.g. in <code>App.vue</code> or the router <code>beforeEach</code> guard). Reads <code>localStorage</code> and restores <code>token</code>, <code>refreshToken</code>, and <code>currentUser</code> into the Pinia state. Role normalization is applied so the value is always lowercase (<code>'organizer'</code> or <code>'player'</code>).</p>
<h4><code>login(credentials: ILoginRequest)</code></h4>
<p>Async. Calls <code>authService.login()</code>, then invokes <code>setAuth()</code> with the response. Sets <code>isLoading</code> during the request and writes the error message to <code>error</code> on failure. Throws on error so the calling component can handle UI feedback.</p>
<h4><code>logout()</code> / <code>clearAuth()</code></h4>
<p>Clears all state fields and removes all three <code>localStorage</code> keys. <code>logout()</code> is the public entry point; <code>clearAuth()</code> contains the implementation and can also be called directly (e.g. when a 401 response is intercepted in the API layer).</p>
<h4><code>setAuth(payload: IAuthResponse)</code></h4>
<p>Convenience method called after a successful login. Delegates to <code>setToken()</code> and <code>setUser()</code> in a single call.</p>
<h4><code>setToken(token, refreshToken?)</code></h4>
<p>Writes the access token (and optionally the refresh token) to both Pinia state and <code>localStorage</code>. If <code>refreshToken</code> is null/undefined, the existing refresh token is removed from storage.</p>
<h4><code>setUser(user: IUser)</code> / <code>setCurrentUser(user: IUser)</code></h4>
<p>Normalizes the role, writes to <code>currentUser</code>, and serializes the user to <code>localStorage</code>. <code>setCurrentUser</code> is an alias for <code>setUser</code> for API compatibility.</p>
<h4><code>getDashboardRouteByRole(role: string)</code></h4>
<p>Pure helper. Returns <code>'/organizer/dashboard'</code> or <code>'/player/dashboard'</code> based on the normalized role. Used by the router after login to redirect the user to the correct dashboard.</p>
<hr>
<h3>Role normalization</h3>
<p>All role values entering the store are passed through <code>normalizeRole()</code>:</p>
<pre><code class="language-ts">const normalizeRole = (role: string): UserRole =&gt;
  role.toLowerCase() === 'organizer' ? 'organizer' : 'player';
</code></pre>
<p>This ensures the store always works with a lowercase, predictable value regardless of what the backend returns (e.g. <code>'Organizer'</code>, <code>'ORGANIZER'</code>, <code>'organizer'</code> are all treated identically).</p>
<hr>
<h3>Data flow diagram</h3>
<pre><code>App startup
    │
    ▼
initializeAuth()  ──reads──▶  localStorage
    │                         (token, refreshToken, user)
    ▼
Pinia state restored
    │
    ├── isAuthenticated → router guard allows/denies navigation
    ├── isOrganizer / isPlayer → UI shows role-specific views
    └── userName → displayed in navigation bar

Login form
    │
    ▼
authStore.login(credentials)
    │
    ▼
authService.login()  ──POST /api/auth/login──▶  Backend
    │
    ▼
setAuth(IAuthResponse)
    ├── setToken()  ──writes──▶  localStorage (token, refreshToken)
    └── setUser()   ──writes──▶  localStorage (user JSON)
                                 Pinia state (currentUser)

Logout / 401 interceptor
    │
    ▼
clearAuth()
    ├── Clears Pinia state
    └── Removes localStorage keys
</code></pre>
<hr>
<h3>Usage example</h3>
<pre><code class="language-ts">import { useAuthStore } from '@/stores/authStore';

const authStore = useAuthStore();

// In router guard
if (!authStore.isAuthenticated) {
  return next('/login');
}

// Role-based redirect after login
const route = authStore.getDashboardRouteByRole(authStore.currentUser!.role);
router.push(route);

// Logout
authStore.logout();
</code></pre>
<hr>
<h2>Future stores</h2>
<p>As the application grows, additional Pinia stores may be introduced for:</p>
<ul>
<li><code>tournamentStore</code> — list of tournaments, filters, pagination state</li>
<li><code>notificationStore</code> — toast/alert queue</li>
<li><code>uiStore</code> — global UI flags (sidebar open, modal state, theme)</li>
</ul>
<p>Each new store should follow the same pattern: reactive Pinia state, <code>localStorage</code> persistence only where cross-session retention is needed, and clear action names that describe intent.</p></body></html><!--EndFragment-->
</body>
</html>