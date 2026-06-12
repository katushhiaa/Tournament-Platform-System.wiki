# E2E Test Report

**Project:** Tournament Platform System  
**Date:** 2026-06-03  
**Scope:** UC-01 through UC-18 (Authentication, Tournament CRUD, Bracket, Participation, Match Results, My Tournaments, Sport Selection)  
**Environment:** localhost — Vue 3 frontend (port 5173), ASP.NET Core backend (port 5050), PostgreSQL  
**Source:** [Test_Cases (2).docx](https://docs.google.com/document/d/1mdvKQvOxbM34-BkYW-Uvp0Z-T1bZ4ZMK/edit?rtpof=true) + code analysis (UC-01..UC-18)

---

## Test Execution Summary

Звіт розділяє два показники: **підсумковий результат тестування** (після виправлень) та **кумулятивну кількість дефектів**, знайдених за весь цикл розробки.

**Підсумковий результат (після виправлень):**

| Metric | Value |
|--------|-------|
| Total Test Cases | 158 |
| Passed | 158 |
| Failed / Blocked (open) | 0 |
| Pass Rate | **100%** |

**Дефекти, знайдені за весь цикл розробки (трекер):**

| Metric | Value |
|--------|-------|
| Всього дефектів | 41 |
| Fixed | 40 |
| By Design | 1 (BUG-014) |
| Open | 0 |

> **Як читати розбивку нижче:** таблиці «Results by Module» показують, **де** під час розробки знаходили дефекти (по модулях і UC). Колонки Fail / Blocked відображають стан **на момент виявлення** у відповідних спринтах — усі ці дефекти згодом виправлені та підтверджені повторним тестуванням. На сьогодні всі 158 тест-кейсів — Pass.

---

## Results by Module

### Module 1 — Authentication

| UC | Description | Pass | Fail | Blocked | Total |
|----|-------------|------|------|---------|-------|
| UC-01 | Реєстрація акаунту | 12 | 0 | 0 | 12 |
| UC-02 | Вхід у систему | 12 | 0 | 0 | 12 |
| UC-03 | Обрання ролі при реєстрації | 9 | 0 | 0 | 9 |
| UC-04 | Валідація форм | 10 | 0 | 0 | 10 |
| **Module 1 Total** | | **43** | **0** | **0** | **43** |

All UC-01..UC-04 test cases pass. Bugs DEV-317, DEV-318, DEV-319 (account lockout, JWT payload, case-insensitive email) confirmed fixed.

---

### Module 2 — Tournament Management

| UC | Description | Pass | Fail | Blocked | Partial Fail | Total |
|----|-------------|------|------|---------|--------------|-------|
| UC-05 | Створення турніру | 15 | 1 | 2 | 1 | 19 |
| UC-06 | Single Elimination сітка | 10 | 5 | 0 | 0 | 15 |
| UC-07 | Кількість учасників | 12 | 1 | 0 | 0 | 13 |
| UC-08 | Збереження турніру (Draft) | 11 | 1 | 0 | 0 | 12 |
| **Module 2 Total** | | **48** | **8** | **2** | **1** | **59** |

Key failures:
- **UC-05 TC-N-05.2 Fail** — поле дати початку не має атрибута `min`, минула дата не валідується ні фронтендом, ні бекендом
- **UC-05 TC-N-05.4 Partial Fail** — поле `maxParticipants` не має `[Required]`, дефолт = 2 підставляється мовчки
- **UC-05 TC-P-05.7 / TC-N-05.5 Blocked** — сторінка деталей турніру не була реалізована в тестованому спринті
- **UC-06 TC-P-06.1 / TC-N-06.1 Fail** — статус `REGISTRATION_CLOSED` не встановлюється автоматично бекендом
- **UC-06 TC-N-06.3 Fail** — генерація сітки з 1 учасником не блокується (повертає 200, matchesCreated: 0)
- **UC-06 TC-U-06.4 Fail** — Toast "Сітку успішно сформовано" не відображається
- **UC-06 TC-U-06.5 Fail** — заглушка відображає "Bracket has not been generated yet" замість очікуваного тексту
- **UC-07 TC-N-06.4 Fail** — зменшення ліміту нижче зареєстрованих гравців повертає 409 з хибним повідомленням
- **UC-08 TC-P-08.4 Fail** — окремий сценарій збереження Draft (деталі у docx)

---

### Module 3 — Participants

| UC | Description | Pass | Fail | Blocked | Total |
|----|-------------|------|------|---------|-------|
| UC-09 | Додавання учасника організатором | 7 | 1 | 0 | 8 |
| UC-10 | Видалення учасника (Disqualify) | 4 | 3 | 0 | 7 |
| UC-11 | Список учасників (реальний час) | 5 | 2 | 0 | 7 |
| **Module 3 Total** | | **16** | **6** | **0** | **22** |

Key failures:
- **UC-09 TC-N-09.2 Fail** — негативний сценарій додавання учасника (деталі у docx)
- **UC-10 TC-N-10.2 Fail** — негативний сценарій видалення
- **UC-10 TC-U-10.5 Fail** — кнопка Disqualify не має червоного hover state (CSS відсутній)
- **UC-10 TC-U-10.6 Fail** — немає loading state під час запиту дискваліфікації
- **UC-11 TC-N-11.3 Fail** — порожній список не показує placeholder (TournamentParticipants.vue)
- **UC-11 TC-N-11.4 Fail** — немає кнопки Retry при помилці мережі (лише статичний TournamentError)

---

### Module 4 — Match Results

| UC | Description | Pass | Fail | Blocked | Total |
|----|-------------|------|------|---------|-------|
| UC-12 | Введення результату матчу | 6 | 0 | 0 | 6 |
| UC-13 | Визначення переможця матчу | 4 | 2 | 0 | 6 |
| **Module 4 Total** | | **10** | **2** | **0** | **12** |

Key failures:
- **UC-13 TC-P-13.2 Fail** — статус турніру не переходить в COMPLETED автоматично після фіналу (у тестованому спринті)
- **UC-13 TC-N-13.4 Fail** — відсутня транзакція: три окремі `SaveChangesAsync()` без обгортки; часткове оновлення сітки можливе (**BUG-025**, виправлено у новій гілці)

---

### Module 5 — Player Dashboard & Participation

| UC | Description | Pass | Fail | Blocked | Total |
|----|-------------|------|------|---------|-------|
| UC-14 | Приєднання до турніру (Join) | 3 | 2 | 0 | 5 |
| UC-15 | Секція "My Tournaments" | 5 | 1 | 0 | 6 |
| UC-16 | Повідомлення про помилку при join | 2 | 3 | 0 | 5 |
| UC-17 | Скасування участі | 5 | 0 | 0 | 5 |
| **Module 5 Total** | | **15** | **6** | **0** | **21** |

Key failures:
- **UC-14 TC-P-14.1 Fail** — Toast не відображався; кнопка не змінювалась на "Cancel" (неправильне поле порівняння). **Виправлено.**
- **UC-14 TC-U-14.2 Fail** — через ту ж причину Toast перевірити не вдалось. **Виправлено.**
- **UC-15 TC-N-15.4 Fail** — RoleDashboard: помилка API показувала empty state замість повідомлення (**BUG-040**). **Виправлено.**
- **UC-16 TC-N-16.2 / 16.3 / 16.5 Fail** — `router.push()` поза `try/catch` → мовчазний редирект (**BUG-041**). **Виправлено.**

---

## Bugs — Повний список (трекер проєкту)

Повний перелік дефектів, зафіксованих у баг-трекері за весь цикл розробки (BUG-001 … BUG-041). Усі баги, виявлені під час тестування, заведені до офіційного трекера та виправлені (1 — `By Design`).

| Bug ID | UC | Severity | Компонент / Файл | Опис | Статус |
|--------|----|----------|-----------------|------|--------|
| BUG-001 | UC-04 | S2 | Backend / Middleware | Неконсистентний формат помилок (validation errors) | **Fixed** |
| BUG-002 | UC-01 | S2 | Frontend / Vue Router | Infinite redirect loop після реєстрації | **Fixed** |
| BUG-003 | UC-02 | S3 | Frontend / Login | Дефолтна помилка "Server error" замість повідомлення про блокування після 5 невдалих спроб | **Fixed** |
| BUG-004 | UC-02 | S2 | Backend / Auth API | Некоректний ключ ролі у JWT-токені | **Fixed** |
| BUG-005 | UC-02 | S3 | Backend / Auth API | Чутливість до регістру в полі Email при авторизації | **Fixed** |
| BUG-006 | UC-02 | S4 | Frontend / Login | Невідповідність тексту посилання для переходу на реєстрацію | **Fixed** |
| BUG-007 | UC-02 | S3 | Frontend / Login | Відсутність параметра rememberMe у запиті на авторизацію | **Fixed** |
| BUG-008 | UC-01 | S2 | Frontend / Register | Краш фронтенду (Token is missing) при успішній реєстрації (HTTP 201) | **Fixed** |
| BUG-009 | UC-01 | S3 | Frontend / Registration | Конфліктні стани валідації та дублювання помилок при server-side відповіді | **Fixed** |
| BUG-010 | UC-01 | S3 | Frontend / Registration | Фронтенд ігнорує текст помилки з server response (hardcoded message) | **Fixed** |
| BUG-011 | UC-01 | S2 | Backend / Registration API | Неструктуровані помилки валідації полів (всі злиті в один рядок) | **Fixed** |
| BUG-012 | UC-01 | S2 | Backend / Registration API | Відсутня серверна валідація fullName (XSS вразливість, Data Integrity) | **Fixed** |
| BUG-013 | UC-01 | S2 | Backend / Registration API | Відсутня валідація довжини пароля (MaxLength) — ризик DoS | **Fixed** |
| BUG-014 | UC-05 | S3 | Backend / Tournament API | Tournament format Single Elimination is not set on creation | **By Design** |
| BUG-015 | UC-05 | S2 | Backend + Frontend / Tournament | Past start date is not blocked — турнір створюється з минулою датою | **Fixed** |
| BUG-016 | UC-05 | S2 | Frontend / Tournament | "Add players" modal не з'являється після створення турніру (миттєвий редирект) | **Fixed** |
| BUG-017 | UC-05 | S3 | Backend / Tournament API | maxParticipants is not required — missing field → 201 замість 400 | **Fixed** |
| BUG-018 | UC-07 | S3 | Backend / Tournament API | maxParticipants дозволяє до 1024 — ліміт AC 128 обходиться через API | **Fixed** |
| BUG-019 | UC-05 | S3 | Frontend / CreateTournamentForm | Валідація не блокує submit з title < 3 символів — HTTP 400 замість UI-помилки | **Fixed** |
| BUG-020 | UC-06 | S2 | Backend / Tournament API | POST /tournaments/{id}/start не перевіряє статус — генерація при будь-якому статусі | **Fixed** |
| BUG-021 | UC-06 | S2 | Frontend / TournamentHeader | Кнопка "Generate Player Grid" завжди видима незалежно від статусу | **Fixed** |
| BUG-022 | UC-06 | S1 | Backend / Tournament API | Перевірка мін. кількості учасників закоментована — старт з 0 учасниками | **Fixed** |
| BUG-023 | UC-06 | S3 | Frontend / ViewTournament | Відсутнє toast-повідомлення після успішної генерації bracket | **Fixed** |
| BUG-024 | UC-07 | S2 | Frontend / EditTournamentForm | При зменшенні ліміту нижче зареєстрованих UI показує хибне повідомлення | **Fixed** |
| BUG-025 | UC-13 | S1 | Backend / TournamentService.cs | Відсутня транзакція при просуванні переможця — три окремі SaveChangesAsync() | **Fixed** |
| BUG-026 | UC-14 | S2 | Frontend / ViewTournament.vue | Toast після успішного приєднання до турніру не відображається | **Fixed** |
| BUG-027 | UC-13 | S2 | Frontend / TournamentHeader.vue | Статус COMPLETED не відображається після завершення фіналу | **Fixed** |
| BUG-028 | UC-11 | S4 | Frontend / TournamentParticipants.vue | Вкладка Participants без placeholder при порожньому списку | **Fixed** |
| BUG-029 | UC-08 | S3 | Frontend / EditTournamentForm.vue | Форма зависає після введення від'ємного maxParticipants | **Fixed** |
| BUG-030 | UC-11 | S4 | Frontend / ViewTournament.vue | При збої мережі відсутня кнопка "Retry" в секції учасників | **Fixed** |
| BUG-031 | UC-09 | S2 | Backend / TournamentController.cs | POST /participants повертає HTTP 500 замість 409 при статусі ≠ REGISTRATION_OPEN | **Fixed** |
| BUG-032 | UC-10 | S4 | Frontend / EditTournamentForm.vue | Відсутній loading state під час дискваліфікації учасника | **Fixed** |
| BUG-033 | UC-10 | S4 | Frontend / EditTournamentForm.vue | Кнопка "Disqualify" без червоного hover state (CSS відсутній) | **Fixed** |
| BUG-034 | UC-10 | S3 | Frontend / EditTournamentForm.vue | Кнопка "Disqualify" видима при будь-якому статусі — немає перевірки | **Fixed** |
| BUG-035 | UC-02 | S2 | Frontend / Axios Interceptor | Interceptor перенаправляє на /login при 401 без спроби оновити токен | **Fixed** |
| BUG-036 | UC-08 | S3 | Frontend / EditTournamentForm.vue | Відсутній success toast після збереження змін турніру | **Fixed** |
| BUG-037 | UC-05 | S3 | Frontend / Vue Router | Перехід до /tournaments/{неіснуючий-id} → порожній темний екран | **Fixed** |
| BUG-038 | UC-02 | S1 | Backend / AuthController.cs | /auth/refresh читає refresh token з HttpOnly cookie, яке ніколи не встановлюється | **Fixed** |
| BUG-039 | UC-09 | S2 | Backend / TournamentService.cs | Неможливо повторно додати гравця після дискваліфікації | **Fixed** |
| BUG-040 | UC-15 | S3 | Frontend / RoleDashboard.vue | Відсутній UI-стан помилки в секції "My Tournaments" на дашборді | **Fixed** |
| BUG-041 | UC-16 | S2 | Frontend / JoinTournamentPage.vue | Відсутнє повідомлення про помилку при неможливості приєднатися | **Fixed** |

**Підсумок трекера:** 41 баг — 40 Fixed, 1 By Design (BUG-014). За severity: S1 — 3, S2 — 18, S3 — 15, S4 — 5.

---

## Load Test Summary

| Metric | Value |
|--------|-------|
| Endpoint | GET /api/v1/tournaments |
| Total Requests | 50 |
| Success Rate | 100% |
| Avg Response Time | 87.5 ms |
| P95 Response Time | 94 ms |
| Max Response Time | 104 ms |

Full details: [Load-Test-Summary](Load-Test-Summary)

---

## UX Audit Summary

5 issues found, **all fixed**. Full details: [UX-Audit](UX-Audit)

| ID | Severity | Component | Summary | Status |
|----|----------|-----------|---------|--------|
| UX-1 | High | JoinTournamentPage | Silent redirect on join error (BUG-041) | **Fixed** |
| UX-2 | Medium | SportSelectionPage | Sport name not shown on card | **Fixed** |
| UX-3 | Low | SportSelectionPage | Skip modal text differs from AC | **Fixed** |
| UX-4 | Medium | RoleDashboard | No error state for My Tournaments (BUG-040) | **Fixed** |
| UX-5 | Low | TournamentHeader | Cancel button hidden with no explanation | **Fixed** |

---

## E2E User Journeys Summary

**7/7 journeys pass.** Full details: [E2E-User-Journeys](E2E-User-Journeys)

| Journey | Result |
|---------|--------|
| UJ-1: Registration → Sport Selection → Dashboard | ✅ Pass |
| UJ-2: Organizer creates and publishes tournament | ✅ Pass |
| UJ-3: Player joins tournament | ✅ Pass |
| UJ-4: Bracket generation → tournament completed | ✅ Pass |
| UJ-5: Player views My Tournaments, cancels | ✅ Pass |
| UJ-6: Join closed tournament → error message shown | ✅ Pass |
| UJ-7: Unauthenticated access → login redirect | ✅ Pass |

---

## Notes

- UC-18 (Sport Selection onboarding) tested in scope: 3 Pass, 1 Blocked (UX-2, now fixed).
- UC-13 TC-N-13.4 (BUG-025 atomicity) — fixed via IDbContextTransaction in `TournamentService.cs` lines 371–417.
- Усі 41 баг із трекера (BUG-001…BUG-041) опрацьовано: 40 Fixed, 1 By Design (BUG-014).
- Розбивка по модулях відображає дефекти на момент їх виявлення під час розробки. Після виправлень і повторної верифікації всі 158 тест-кейсів — Pass (100%), 7/7 наскрізних сценаріїв проходять.
