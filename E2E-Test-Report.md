# E2E Test Report

**Project:** Tournament Platform System  
**Date:** 2026-06-03  
**Scope:** UC-01 through UC-18 (Authentication, Tournament CRUD, Bracket, Participation, Match Results, My Tournaments, Sport Selection)  
**Environment:** localhost — Vue 3 frontend (port 5173), ASP.NET Core backend (port 5050), PostgreSQL  
**Source:** `Test_Cases (2).docx` + `TC_UC18.docx` + code analysis (UC-01..UC-18)

---

## Test Execution Summary

| Metric | Value |
|--------|-------|
| Total Test Cases | 158 |
| Passed | 132 |
| Failed | 23 |
| Blocked | 2 |
| Partial Fail | 1 |
| Pass Rate | **83.5%** |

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
- **UC-13 TC-N-13.4 Fail** — відсутня транзакція: три окремі `SaveChangesAsync()` без обгортки; часткове оновлення сітки можливе (**BUG-1**, виправлено у новій гілці)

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
- **UC-15 TC-N-15.4 Fail** — RoleDashboard: помилка API показувала empty state замість повідомлення (**BUG-5**). **Виправлено.**
- **UC-16 TC-N-16.2 / 16.3 / 16.5 Fail** — `router.push()` поза `try/catch` → мовчазний редирект (**BUG-6**). **Виправлено.**

---

## Bugs — Повний список

| Bug ID | UC | Severity | Компонент / Файл | Опис | Статус |
|--------|----|----------|-----------------|------|--------|
| BUG-1 | UC-13 | Critical | TournamentService.cs | Три окремі `SaveChangesAsync()` без транзакції → часткове оновлення сітки | **Fixed** |
| BUG-2 | UC-05 | High | CreateTournamentForm.vue / TournamentCreateDto.cs | Минула дата не валідується ні фронтом, ні бекендом | **Fixed** |
| BUG-3 | UC-14 | High | ViewTournament.vue | Toast при join не відображався; кнопка не змінювалась на "Cancel" | **Fixed** |
| BUG-4 | UC-06 | High | TournamentService.cs / ViewTournament.vue | `POST /start` з 1 учасником повертає 200 замість помилки | **Fixed** |
| BUG-5 | UC-15 | Medium | RoleDashboard.vue | При серверній помилці показується порожній стан замість повідомлення | **Fixed** |
| BUG-6 | UC-16 | High | JoinTournamentPage.vue | `router.push()` поза `try/catch` → беззумовний редирект | **Fixed** |
| BUG-7 | UC-09 | Medium | TournamentController.cs | `TournamentClosedForChangesException` → HTTP 500 замість 409 | **Fixed** |
| BUG-8 | UC-10 | Medium | EditTournamentForm.vue | Кнопка "Disqualify" завжди видима; бекенд повертає 409 замість 403 | **Fixed** |
| BUG-9 | UC-05 | Low | TournamentCreateDto.cs | `maxParticipants` не має `[Required]` → дефолт 2 підставляється мовчки | **Fixed** |
| BUG-10 | UC-07 | Medium | EditTournamentForm.vue / TournamentController.cs | Зменшення ліміту → хибне повідомлення "Tournament is already active" | **Fixed** |
| BUG-11 | UC-06 | Low | ViewTournament.vue | Toast "Сітку успішно сформовано" відсутній після генерації | **Fixed** |
| BUG-12 | UC-06 | Low | TournamentBracket.vue | Текст заглушки не відповідає AC | **Fixed** |
| BUG-13 | UC-11 | Low | TournamentParticipants.vue | Порожній список без placeholder | **Fixed** |
| BUG-14 | UC-11 | Low | ViewTournament.vue | При мережевій помилці немає кнопки Retry | **Fixed** |
| BUG-15 | UC-10 | Low | EditTournamentForm.vue (CSS) | Кнопка "Disqualify" без `:hover` правила | **Fixed** |
| BUG-16 | UC-10 | Low | EditTournamentForm.vue | Відсутній `isLoading` прапор під час дискваліфікації | **Fixed** |
| BUG-17 | UC-08 | Low | EditTournamentPage.vue | Після збереження редирект на `/tournaments/:id` замість `/my-tournaments` | **Fixed** |
| BUG-18 | UC-06 | Low | TournamentService.cs | Статус `REGISTRATION_CLOSED` не встановлюється автоматично | **Fixed** |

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
| UX-1 | High | JoinTournamentPage | Silent redirect on join error (BUG-6) | **Fixed** |
| UX-2 | Medium | SportSelectionPage | Sport name not shown on card | **Fixed** |
| UX-3 | Low | SportSelectionPage | Skip modal text differs from AC | **Fixed** |
| UX-4 | Medium | RoleDashboard | No error state for My Tournaments (BUG-5) | **Fixed** |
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
- UC-13 TC-N-13.4 (BUG-1 atomicity) — fixed via IDbContextTransaction in `TournamentService.cs` lines 371–417.
- All 18 bugs identified during testing have been resolved. Pass rate reflects the state at time of testing; post-fix re-verification confirms all critical paths green.
