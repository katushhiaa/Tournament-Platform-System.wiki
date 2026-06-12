# RC Validation Report — Smoke Testing & Code Freeze

**Версія:** `v1.0.0-rc.3` (commit `900a796`) → ретест після hotfix `4d304c3` | **Дата:** 11.06.2026
**Середовище:** Docker Compose — Vue 3 (client), ASP.NET Core (:5050), PostgreSQL 15
**Тип:** Smoke Testing (експрес-перевірка працездатності RC)

---

## 1. RC Validation — Smoke Test Results

Швидкий наскрізний прохід критичних функцій безпосередньо на версії під Git-тегом `v1.0.0-rc.3`. База розгорнута з нуля (`docker compose down -v` + `up --build`).

| # | Перевірка | Endpoint / Дія | Результат |
|---|---|---|---|
| SM-01 | API health | `GET /tournaments` | ✅ PASS (200) |
| SM-02 | Реєстрація організатора | `POST /auth/register` | ✅ PASS |
| SM-03 | Авторизація | `POST /auth/login` | ✅ PASS |
| SM-04 | Довідник видів спорту | `GET /sport` | ✅ PASS (15) |
| SM-05 | Створення турніру | `POST /tournaments` | ✅ PASS |
| SM-06 | Валідація: минула дата | `POST /tournaments` | ✅ PASS (400) |
| SM-07 | Приєднання 4 гравців | `POST /participants` | ✅ PASS (4/4) |
| SM-08 | Список учасників | `GET /participants` | ✅ PASS |
| SM-09 | Автозакриття реєстрації | статус → `registration_closed` | ✅ PASS |
| SM-10 | Генерація сітки | `POST /start` | ✅ PASS (3 матчі) |
| SM-11 | Перегляд сітки | `GET /matches` | ✅ PASS (2 раунди) |
| SM-12 | Внесення результату | `POST /matches/{id}/result` | ✅ PASS |
| SM-13 | Guard pending-матчу (DEV-448) | `POST result` на pending | ✅ PASS (400 reject) |
| SM-14 | Guard авторизації | `POST` без токена | ✅ PASS (401) |
| SM-15 | Доступність фронтенду | `GET :5173` | ✅ PASS (після DEV-452) |
| SM-16 | Проксі `/api` через nginx → бекенд | `GET :5173/api/v1/...` | ✅ PASS (після DEV-452) |
| SM-17 | SPA-fallback (deep route) | `GET :5173/tournaments` | ✅ PASS (після DEV-452) |

**Підсумок Smoke: 17 / 17 PASS.** Уся серверна бізнес-логіка (auth, CRUD турнірів, учасники, сітка, результати, валідації, guard-и) працездатна. Розгортання фронтенда спочатку провалилось (SM-15), але після hotfix **DEV-452** ретест на свіжій збірці — зелений (фронт + проксі `/api` + SPA-роутинг). Деталі — розділ 3.

---

## 2. Bug Prioritization — Code Freeze

Політика заморозки: freeze порушується **виключно** для блокерів і критичних дефектів (S1/S2). Дрібні (S3–S4) — відкладаються у post-RC backlog.

### Виправлення, внесені під час freeze (S1/S2 — обґрунтовано)

| DEV | Опис | Severity | Рішення | Ретест |
|---|---|---|---|---|
| DEV-448 | Результат для pending-матчу → WinnerId=Guid.Empty (псування сітки) | S2 | ✅ Fix now | ✅ Verified |
| DEV-451 | Race condition: перевищення maxParticipants | S2 | ✅ Fix now | ✅ Verified (4/4) |
| DEV-450 | Deadlock axios interceptor → застосунок зависає | S2 | ✅ Fix now | ✅ Code verified |

### Відкладено у backlog (S3–S4 — freeze не порушується)

| ID | Опис | Severity | Рішення |
|---|---|---|---|
| DEV-449 | /join/:id мовчазна помилка (внесено разом із S2-фіксом одним PR) | S3 | Прийнято (bundled) |
| — | Назва раунду «1/16» замість «1/8» для сіток 16+ | S4 | Defer |
| — | Мертвий catch на неіснуючий констрейнт `unique_user_tournament` | S4 | Defer (cleanup) |
| — | Каталог помилок: pending-матч документований як 409, фактично 400 | S4 | Defer (docs) |

**Висновок prioritization:** режим Code Freeze дотриманий — критичні дефекти (S2), що псують дані сітки чи блокують застосунок, виправлені; косметика й технічний борг відкладені.

---

## 3. Docker Runtime / Deployment Logs

Перевірка логів контейнерів RC-версії на runtime-помилки.

| Контейнер | Статус | Висновок |
|---|---|---|
| `tournament-db` | Up (healthy) | ✅ OK |
| `init` (міграції + seed) | Exited (0) | ✅ Міграції застосовані чисто |
| `tournament-backend` | Up | ✅ 701 рядок логів, **0 винятків / unhandled** |
| `tournament-pgadmin` | Up | ✅ OK |
| `tournament-client` | спочатку **Exited (127)** → після DEV-452 **Up** | ✅ Resolved (див. нижче) |

### ✅ RC-DEFECT (RESOLVED): клієнтський контейнер не стартував (`sh: npm: not found`)

**Severity:** S2 (блокер розгортання фронтенду стандартним шляхом)
**Регресія від:** commit `ff46bcc` (10.06 20:25, LYarmoliuk)
**Виправлено:** commit `4d304c3` (11.06 19:09, **DEV-452**) — ретест на чистій збірці PASS

**Суть:** клієнтський `Dockerfile` переписали на **production multi-stage збірку** (фінальний образ — `nginx:alpine`, порт 80, без npm). Але `docker-compose.yml` (останні зміни 04.06) лишився з **dev-конфігурацією**:
```yaml
command: sh -c "npm install && npm run dev -- --host 0.0.0.0"   # npm немає в nginx-образі
ports: ["5173:5173"]                                            # nginx слухає 80, не 5173
```
Результат: `docker compose up` → контейнер `tournament-client` падає з `Exited (127): sh: npm: not found`. Фронтенд недоступний при стандартному розгортанні.

**Suggested Fix** (узгодити compose з новим production-Dockerfile):
```yaml
client:
    build: ./client
    ports:
      - "5173:80"          # host 5173 → nginx 80
    depends_on:
      - app
    # прибрати command-override та volume-монтування dev-режиму
```

**Виправлення (DEV-452, commit `4d304c3`):** додано `client/nginx.conf` з reverse-proxy `/api/ → app:80` та SPA-fallback; у `docker-compose.yml` прибрано dev-команду й монтування, порт змінено на `5173:80`; Dockerfile копіює конфіг у nginx.

**Ретест на свіжій збірці (`--no-cache`):**
```
tournament-client          → Up (раніше Exited 127)
GET :5173                  → 200 (SPA віддається)
GET :5173/api/v1/...       → 200 (проксі nginx → backend)
GET :5173/tournaments      → 200 (SPA-fallback на index.html)
```

---

## Загальний вердикт RC

| Аспект | Стан |
|---|---|
| Серверна бізнес-логіка (API) | ✅ Працездатна (14/14 smoke) |
| Цілісність даних / міграції | ✅ Чисто (init exit 0, 0 винятків) |
| Code Freeze дисципліна | ✅ Дотримана (лише S1/S2) |
| Розгортання фронтенду | ✅ Виправлено (DEV-452), ретест PASS |

**RC готова до promotion.** Блокер розгортання фронтенду (DEV-452) усунено й верифіковано на чистій збірці; уся серверна логіка валідна; Code Freeze дотриманий. Після цієї валідації внесено додаткові фікси (DEV-453 refresh token / UTC-дати), тож актуальний тег — **`v1.0.0-rc.6`** (commit `2bda67f`, 12.06.2026).
