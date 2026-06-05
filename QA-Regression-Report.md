# QA Звіт — Регресійне тестування

**Tournament Platform System** | Гілка: `DEV-412-413` | 04.06.2026

---

## 1. Regression Test Suite

Повний перелік тест-кейсів, виконаних під час регресійного тестування. Охоплює UC-13 (Визначення переможця матчу) — UC-19 (Активні турніри з фільтрацією вподобань).

> **Примітки:**
> - `TC-P-19.4` — **Blocked**: AC вказує на рандомізацію при відсутності вподобань, Backend PR не злитий (KI-2).
> - `TC-N-19.1` — **Fail**: empty state у Active Tournaments не відображається.

| TC ID | UC | Назва тест-кейсу | Тип | Статус |
|---|---|---|---|---|
| TC-P-13.1 | UC-13 | Позитивний тест | Positive | ✅ Pass |
| TC-N-13.3 | UC-13 | Негативний тест | Negative | ✅ Pass |
| TC-P-13.2 | UC-13 | Завершення турніру після фінального матчу | Positive | ✅ Pass |
| TC-N-13.4 | UC-13 | Атомарність — часткове оновлення сітки неможливе | Negative | ✅ Pass |
| TC-U-13.5 | UC-13 | Loading state під час оновлення сітки | UI | ✅ Pass |
| TC-N-13.6 | UC-13 | Повідомлення про помилку при невдалому просуванні | Negative | ✅ Pass |
| TC-P-14.1 | UC-14 | Позитивний тест | Positive | ✅ Pass |
| TC-N-14.2 | UC-14 | Негативний тест | Negative | ✅ Pass |
| TC-U-14.2 | UC-14 | Перевірка тексту, кольору та тривалості Toast | UI | ✅ Pass |
| TC-N-14.3 | UC-14 | Помилка API — стан не змінюється, Toast відсутній | Negative | ✅ Pass |
| TC-N-14.4 | UC-14 | Повторна спроба приєднання — 409 Conflict | Negative | ✅ Pass |
| TC-P-15.1 | UC-15 | Позитивний тест | Positive | ✅ Pass |
| TC-N-15.3 | UC-15 | Негативний тест | Negative | ✅ Pass |
| TC-P-15.2 | UC-15 | Турніри організатора та учасника відображаються без дублювання | Positive | ✅ Pass |
| TC-N-15.4 | UC-15 | Помилка завантаження — відображається повідомлення про помилку | Negative | ✅ Pass |
| TC-U-15.5 | UC-15 | Кнопка View All Tournaments веде на сторінку турнірів | UI | ✅ Pass |
| TC-P-15.6 | UC-15 | Клік на картку турніру веде на сторінку деталей | Positive | ✅ Pass |
| TC-P-16.1 | UC-16 | Позитивний тест | Positive | ✅ Pass |
| TC-N-16.2 | UC-16 | Негативний тест | Negative | ✅ Pass |
| TC-N-16.3 | UC-16 | Турнір заповнений — повідомлення про відсутність місць | Negative | ✅ Pass |
| TC-N-16.4 | UC-16 | Неавторизований гравець — редирект на сторінку Login | Negative | ✅ Pass |
| TC-N-16.5 | UC-16 | Мережева помилка — UI відображає повідомлення про проблему | Negative | ✅ Pass |
| TC-P-17.1 | UC-17 | Позитивний тест | Positive | ✅ Pass |
| TC-N-17.3 | UC-17 | Негативний тест | Negative | ✅ Pass |
| TC-P-17.2 | UC-17 | Кнопка No у діалозі закриває вікно без скасування | Positive | ✅ Pass |
| TC-N-17.4 | UC-17 | Спроба скасування після закінчення дати реєстрації — 400 | Negative | ✅ Pass |
| TC-N-17.5 | UC-17 | Організатор не бачить кнопку Cancel participation | Negative | ✅ Pass |
| TC-P-18.1 | UC-18 | Після реєстрації — редирект на /onboarding/sports | Positive | ✅ Pass |
| TC-N-18.3 | UC-18 | Кнопка Save без вибору виду спорту | Negative | ✅ Pass |
| TC-P-18.2 | UC-18 | Вибір кількох видів спорту та збереження вподобань | Positive | ✅ Pass |
| TC-N-18.4 | UC-18 | Skip — підтвердження у модальному вікні | Negative | ✅ Pass |
| TC-N-18.5 | UC-18 | Skip — відмова у модальному вікні | Negative | ✅ Pass |
| TC-T-18.6 | UC-18 | Час відповіді API збереження вподобань <= 3с | Technical | ✅ Pass |
| TC-P-19.1 | UC-19 | Секція Active Tournaments на дашборді гравця | Positive | ✅ Pass |
| TC-P-19.2 | UC-19 | Секція Active Tournaments на дашборді організатора | Positive | ✅ Pass |
| TC-P-19.3 | UC-19 | Турніри фільтруються за вподобаннями | Positive | ✅ Pass |
| TC-P-19.4 | UC-19 | Відображення активних турнірів без вподобань | Positive | 🟡 Blocked |
| TC-P-19.5 | UC-19 | Натискання на картку — перехід до деталей турніру | Positive | ✅ Pass |
| TC-P-19.6 | UC-19 | Кнопка View All Tournaments | Positive | ✅ Pass |
| TC-N-19.1 | UC-19 | Empty state при відсутності активних турнірів | Negative | ❌ Fail |
| TC-N-19.2 | UC-19 | Повідомлення про помилку при недоступності API | Negative | ✅ Pass |
| TC-N-19.3 | UC-19 | Турніри зі статусом DRAFT/COMPLETED не відображаються | Negative | ✅ Pass |
| TC-T-19.1 | UC-19 | Час завантаження секції Active Tournaments <= 2с | Technical | ✅ Pass |

**Підсумок:** 41 Pass · 1 Fail · 1 Blocked з 43 тест-кейсів

---

## 2. Bug Fix Verification

Результати повторного тестування (Retest) виправлених дефектів на гілці `DEV-412-413`.

| Bug ID | S | Опис | Статус до | Retest | Статус після |
|---|---|---|---|---|---|
| BUG-1 | S3 | Active Tournaments: відсутній empty state (`RoleDashboard.vue`, рядки 28–40) | Open | ✅ Pass | Closed |
| BUG-2 | S3 | Active Tournaments: відсутній UI-стан помилки при недоступності API (`RoleDashboard.vue`, рядки 176–178) | Open | ✅ Pass | Closed |
| BUG-3 | S3 | My Tournaments: `errorMy.value = true` у catch-блоці activeTournaments замість myTournaments | Open | ✅ Pass | Closed |
| BUG-4 | S3 | My Tournaments: відсутня кнопка Retry у стані помилки (вимога AC) | Open | ✅ Pass | Closed |
| BUG-5 | S3 | JoinTournamentPage: 409 від API ігнорується, мовчазний редирект без повідомлення | Open | ❌ Fail | Open |

### Підсумок

| Всього верифіковано | Closed | Повернуто в роботу |
|---|---|---|
| 5 | 4 | 1 (BUG-5) |

---

## 3. Known Issues List

Перелік дефектів рівня S3–S4, які залишаються невиправленими. Не блокують основний функціонал. Перенесені у Future Backlog.

| Issue ID | S | Компонент | Опис | Backlog |
|---|---|---|---|---|
| KI-1 | S3 | `JoinTournamentPage.vue` | При 409/500 від API користувач мовчки перенаправляється на сторінку турніру без повідомлення про причину відмови. Fix описано, але не внесено розробником. | Medium |
| KI-2 | S4 | `RoleDashboard.vue` / `sortByPreferences.ts` | TC-P-19.4: AC вказує на рандомізацію турнірів без вподобань. Код повертає масив у порядку API без рандомізації. Backend PR з параметром `randomize` не злитий. | Low |
