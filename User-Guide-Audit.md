# User Guide Audit — Validation of Docs

**Проєкт:** Tournament Platform System
**Версія:** `v1.0.0-rc.6` (commit `2bda67f`)
**Дата:** 12.06.2026
**Об'єкт аудиту:** `Tournament_Platform_System__User_Guide.pdf` — офіційний посібник користувача (29 сторінок).
**Метод:** вилучення UI-рядків з PDF (кнопки, форми, тости, повідомлення помилок) + звірка з кодом клієнта + **live-прохід по реальному RC-фронту** (`http://localhost:5173`).

---

## Результати наскрізного аудиту

Кожен описаний у посібнику UI-елемент звірено з фактичною реалізацією.

| # | User Guide (стор.) | Реальна поведінка | Статус |
|---|---|---|---|
| 1 | Кнопки **Login** / **Sign Up** на лендінгу (1) | Landing: Log In, Sign Up | ✅ |
| 2 | **Get started** → перехід до входу (6) | HomePage: "Get started" → /login | ✅ |
| 3 | Форма Sign Up: Name & Surname, Phone, Email, Date of Birth, Role (Player/Organizer), Password, Confirm Password (2–3) | RegisterForm — усі поля присутні | ✅ (live) |
| 4 | Помилка **"Email is already in use"** (4) | API 409 — точний текст | ✅ |
| 5 | Помилка **"Passwords do not match"** (4) | RegisterForm — точний текст | ✅ |
| 6 | Помилка **"Full name is required"** (4) | Валідація — точний текст | ✅ |
| 7 | Помилка **"Invalid phone number format"** (4) | Фактично: **"Phone format must be +380 XX XXX XX XX"** | ❌ Текст не збігається |
| 8 | Кнопка **"Lock it in!"** (вибір спорту) (5) | SportSelectionPage — точний текст | ✅ |
| 9 | Форма Login: Email, Password, **Remember Me**, **Log In** (6–7) | LoginForm — точний збіг | ✅ (live) |
| 10 | Помилки логіну: "Invalid email or password" / "Email is required" / "Password is required" (8) | Збігаються | ✅ |
| 11 | Навігація **Browse Tournaments** / **My Tournaments** (8) | Збігається | ✅ (live) |
| 12 | Кнопка **View All Tournaments** (9) | Збігається | ✅ |
| 13 | Картки турнірів: назва, дата, учасники, статус **Registration/Active/Finished** (10) | Збігається | ✅ (live) |
| 14 | Кнопка приєднання **"Submit an application"** (12–13) | TournamentHeader — точний текст | ✅ |
| 15 | Кнопка **"Cancel participation"** (13, 16) | TournamentHeader — точний текст | ✅ |
| 16 | **Create Tournament** + секція **Active tournaments** (20) | Збігається | ✅ (live) |
| 17 | Форма створення: Tournament Name, Description, Conditions, Date, Sport Type, Max Participants (21) | CreateTournamentForm — усі поля присутні | ✅ (live) |
| 18 | Кнопка **Create** + модалка **Add Player / Add** (23) | Збігається | ✅ |
| 19 | Помилка **"Tournament name is required"** (24) | Валідація назви присутня (title required) | ✅ |
| 20 | Помилка **"Date cannot be in the past"** (24) | Фактично: **"Start date cannot be in the past"** | ⚠️ Незначна різниця |
| 21 | Помилка **"Max participants must be a positive number"** (24) | Фактично: "Participants max count is required / must be at least N / ≤ N" | ❌ Текст не збігається |
| 22 | **Edit Tournament** + **Save Changes** (26) | "Edit Tournament" ✅; кнопка **"Save changes"** (нижній регістр) | ✅ |
| 23 | Кнопка **Leave** (вихід) (28) | Навігація: "Leave" | ✅ (live) |

---

## Зведення

| Категорія | Кількість |
|---|---|
| ✅ Відповідає | 20 |
| ⚠️ Незначна різниця | 1 |
| ❌ Текст не збігається | 2 |

**Точність документації: ~91%** (20 повних відповідностей + 1 часткова з 23 елементів).

Загальний висновок: посібник користувача **високої якості** — усі кнопки, форми, поля, навігація, статуси та основні повідомлення відповідають реальній поведінці системи. Розбіжності стосуються **лише трьох текстів валідаційних помилок**, де посібник наводить перефразоване, а не дослівне повідомлення.

---

## Розбіжності (потребують правки тексту в посібнику)

### ❌ DOC-1 — Текст помилки телефону (стор. 4)
- **Посібник:** "Invalid phone number format"
- **Фактично:** "Phone format must be +380 XX XXX XX XX"
- Рекомендація: навести точний текст із UI.

### ❌ DOC-2 — Текст помилки кількості учасників (стор. 24)
- **Посібник:** "Max participants must be a positive number"
- **Фактично:** "Participants max count is required" / "...must be at least N" / "...must be less than or equal to N"
- Рекомендація: замінити на фактичні валідаційні повідомлення.

### ⚠️ DOC-3 — Текст помилки дати (стор. 24)
- **Посібник:** "Date cannot be in the past"
- **Фактично:** "Start date cannot be in the past"
- Дрібниця: додати слово «Start» для точності.

---

## Підтверджено live (RC-фронт, localhost:5173)

Під час прямого проходу по застосунку підтверджено відповідність ключових екранів посібнику:
- Форма реєстрації — усі поля (Name & Surname, Phone, Email, Date of Birth, Role, Password, Confirm Password) ✅
- Форма входу — Email, Password, Remember Me, Log In ✅
- Дашборд організатора — Create Tournament, секція Active tournaments ✅
- Форма створення — Tournament Name, Sport Type, дати, Max Participants, Create / Cancel ✅
- Сторінка турніру — вкладки, статуси, кнопки ✅

Жодна з розбіжностей не є дефектом *програми* — це лише неточність *тексту повідомлень* у посібнику. Функціонал коректний (підтверджено RC-валідацією 15/15 smoke).
