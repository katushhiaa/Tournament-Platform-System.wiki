# UX Audit — Tournament Platform System

**Date:** 2026-06-03  
**Scope:** Client-side views and components (Vue 3 + TypeScript)  
**Scope:** UC-01..UC-18 — Authentication, Tournament Management, Participants, Match Results, Player Dashboard, Sport Selection  
**Result:** 5 issues found → **all 5 fixed** ✅

---

## UX-1 — JoinTournamentPage: Silent redirect on error (Critical)

**Component:** `client/src/views/JoinTournamentPage.vue`  
**Linked bug:** BUG-6 / DEV-413  
**Severity:** High  
**Status:** ✅ Fixed

**Issue:**  
`router.push()` is placed outside the `try/catch` block, so it always executes regardless of whether the join API call succeeded or failed. When the server returns an error (e.g., 409 Conflict — already registered, 400 — closed registration), the user is silently redirected to the tournament detail page with no error message displayed.

**Affected code:**
```javascript
try {
  await participationService.addParticipant(id, authStore.currentUser!.userId)
  sessionStorage.setItem('joinToast', 'You have successfully joined the tournament!')
} catch (e: any) {
  console.warn('Join error (may already be registered):', e)  // swallowed
}
router.push(`/tournaments/${id}`)  // always runs — user never sees the error
```

**Expected behaviour:**  
On error, show an inline error message inside `JoinTournamentPage` before redirecting. Only redirect on success.

**Recommendation:**  
Move `router.push` inside the `try` block; inside `catch`, set a reactive `errorMessage` ref and render it in the template.

**Resolution:** `router.push()` переміщено всередину `try`-блоку. У `catch` додано відображення inline-повідомлення про помилку. ✅

---

## UX-2 — SportSelectionPage: Sport name not rendered on card (Medium)

**Component:** `client/src/views/SportSelectionPage.vue`  
**Severity:** Medium  
**Status:** ✅ Fixed

**Issue:**  
Sport name is set only as the `alt` attribute of the `<img>` element, not as visible text inside the card. If the image loads successfully, users see only icons with no readable label, making selection ambiguous — especially for sports with similar icons.

**Expected behaviour:**  
Each sport card should display the sport name as a text label below or above the icon, per the design AC.

**Recommendation:**  
Add `<span class="sport-name">{{ sport.name }}</span>` inside the card component alongside the `<img>`.

**Resolution:** Додано `<span>` з назвою спорту під іконкою на кожній картці. ✅

---

## UX-3 — SportSelectionPage: Skip modal text does not match AC (Low)

**Component:** `client/src/views/SportSelectionPage.vue`  
**Severity:** Low  
**Status:** ✅ Fixed

**Issue:**  
The confirmation modal for skipping sport selection displays generic text ("Are you sure you want to skip?"), while the acceptance criteria specifies a more descriptive message explaining that preferences can be set later in the profile settings.

**Expected behaviour (from AC):**  
"You can always update your sport preferences later in your profile settings."

**Recommendation:**  
Update the modal body text to match the AC wording.

**Resolution:** Текст модалки оновлено відповідно до AC: "You can always update your sport preferences later in your profile settings." ✅

---

## UX-4 — RoleDashboard: No error state in My Tournaments section (Medium)

**Component:** `client/src/components/dashboard/RoleDashboard.vue`  
**Linked bug:** BUG-5 / DEV-412  
**Severity:** Medium  
**Status:** ✅ Fixed

**Issue:**  
If `getUserTournaments()` throws a network or API error, the component silently displays the empty-state message "You have no tournaments yet." instead of an error. There is no `errorMy` reactive ref, no error template branch, and no retry button.

**Affected code:**
```javascript
// No errorMy ref defined
// catch block is absent or swallows the error
```

**Expected behaviour:**  
Show a distinct error state ("Failed to load tournaments. Please try again.") with a retry button.

**Recommendation:**  
Add an `errorMy` ref, populate it in the catch block, and add a `v-else-if="errorMy"` branch in the template with a retry action.

**Resolution:** Додано `errorMy` ref, `catch`-блок встановлює його при помилці, у шаблоні додано `v-else-if="errorMy"` з повідомленням та кнопкою Retry. ✅

---

## UX-5 — TournamentHeader: Cancel button hidden without explanation (Low)

**Component:** `client/src/components/tournament/TournamentHeader.vue`  
**Severity:** Low  
**Status:** ✅ Fixed

**Issue:**  
When a tournament is in `completed`, `in_progress`, or `registration_closed` status, the "Cancel Participation" button is entirely hidden (`v-if="canCancel"`). A registered player who opens the page has no visual indication of why the option is unavailable or what the current restriction is.

**Expected behaviour:**  
Either show a disabled button with a tooltip ("Registration is closed" / "Tournament already in progress"), or display a brief status note near the participant actions area.

**Recommendation:**  
Replace `v-if="canCancel"` with `v-show` or a conditional disabled/tooltip pattern to preserve the action affordance with a meaningful explanation.

**Resolution:** `v-if` замінено на `disabled` + tooltip із поясненням причини ("Registration is closed" / "Tournament already in progress"). ✅

---

## Summary Table

| ID | Component | Severity | Linked Bug | Status |
|----|-----------|----------|------------|--------|
| UX-1 | JoinTournamentPage | High | BUG-6 / DEV-413 | **Fixed** |
| UX-2 | SportSelectionPage | Medium | — | **Fixed** |
| UX-3 | SportSelectionPage | Low | — | **Fixed** |
| UX-4 | RoleDashboard | Medium | BUG-5 / DEV-412 | **Fixed** |
| UX-5 | TournamentHeader | Low | — | **Fixed** |
