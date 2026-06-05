## UI Screenshot Report — Figma vs Реалізація

Документ містить порівняльні скріншоти ключових сторінок продукту.
Перевірка підтверджує відповідність реалізованого інтерфейсу
макетам Figma за структурою, кольоровою гамою та типографікою.

---

### Головна сторінка (Home Page)

**Figma**

<img width="737" height="1568" alt="image" src="https://github.com/user-attachments/assets/3ea1adb5-aa79-4235-b96d-d68d575edfc5" />

**Реалізація**

<img width="776" height="1568" alt="image" src="https://github.com/user-attachments/assets/5d42b109-9bd3-4b1e-9875-ba7ce835e12c" />

Відповідність: структура сторінки ідентична — hero-секція з заголовком і кнопкою, сітка активних турнірів, секція призначення платформи, CTA-блок і футер. Кольорова гама витримана: темний фон, синій хедер, помаранчеві акценти. Дрібна відмінність: заголовок секції турнірів у реалізації написаний великими літерами ("ACTIVE TOURNAMENTS") на відміну від змішаного регістру у макеті — це стилістичне рішення, яке не суперечить дизайн-системі.

---

### Сторінка входу (Log In)

**Figma**

<img width="2560" height="2270" alt="image" src="https://github.com/user-attachments/assets/26a44227-f9d6-4f96-b265-d5447ae63778" />

**Реалізація**

<img width="1176" height="1029" alt="image" src="https://github.com/user-attachments/assets/2b85c920-412f-4cd9-b8a5-e9c8833362d4" />

Відповідність: форма входу повністю відповідає макету — картка з розмитим фоном, поля Email і Password з іконками, чекбокс "Remember me", посилання "Forgot password?", помаранчева кнопка "Log In", роздільник і блок реєстрації, секція захисту даних. Валідація полів та стани помилок реалізовані відповідно до специфікації.

---

### Сторінка реєстрації (Create Account)

**Figma**

<img width="2560" height="3714" alt="image" src="https://github.com/user-attachments/assets/7c0bf384-f527-43e2-8169-e205006deac7" />

**Реалізація**

<img width="924" height="1312" alt="image" src="https://github.com/user-attachments/assets/91411647-751a-45ac-b17a-3c194049e1b0" />

Відповідність: форма реєстрації відповідає макету — поля Name, Phone, Email, Date of birth, вибір ролі (Organizer / Player) через картки, поля Password і Confirm Password з індикатором надійності пароля. Реалізовано перевірку унікальності email в реальному часі з відповідним індикатором стану. Фоновий градієнт на скріншоті реалізації відображений не повністю через особливості інструменту знімку екрана — в браузері фон відповідає макету.

---

### Дашборд організатора (Organizer Dashboard)

**Figma**

<img width="875" height="1372" alt="image" src="https://github.com/user-attachments/assets/6c6eb7d7-eaf6-42bb-b2e6-69df38af1196" />

**Реалізація**

<img width="838" height="1456" alt="image" src="https://github.com/user-attachments/assets/0e6a8b4e-6b52-49a5-8bc5-8afef350e560" />

Відповідність: дашборд відображає персоналізоване привітання з іменем користувача, секцію активних турнірів з картками та кнопками "View All Tournaments" і "Create tournament", секцію власних турнірів з кнопкою "View My Tournaments". Структура, відступи та кольори відповідають макету.

---

### Дашборд гравця (Player Dashboard)

**Figma**

<img width="875" height="1372" alt="image" src="https://github.com/user-attachments/assets/d2d67083-1ed9-4e24-aa5a-3d32e823ad1c" />

**Реалізація**

<img width="838" height="1456" alt="image" src="https://github.com/user-attachments/assets/eb330b96-6c6e-458d-a881-03e74ba75f57" />

Відповідність: структура аналогічна дашборду організатора з адаптованими текстами для ролі гравця. Секція активних турнірів відображає турніри в яких бере участь гравець. Кнопка "Create tournament" відсутня — відповідно до ролевої логіки.

---

### Сторінка турніру (Tournament Page)

**Figma**

<img width="892" height="1372" alt="image" src="https://github.com/user-attachments/assets/3eb504fa-4f48-4858-9563-45b6b5986ced" />

**Реалізація**

<img width="784" height="1538" alt="image" src="https://github.com/user-attachments/assets/9fe3d0bc-b818-4b1a-91b1-aac9786c1749" />

Відповідність: сторінка турніру містить хедер з обкладинкою, назвою, статусом та форматом турніру, детальну інформацію (тип спорту, дати, кількість учасників), кнопку подачі заявки та вкладки навігації (Overview, Participants, Player grid, Other events). Секції Overview і Conditions відображають динамічні дані з API.

---

### Загальний висновок

Інтерфейс реалізованого продукту відповідає макетам Figma за всіма ключовими параметрами: структурою сторінок, кольоровою гамою, типографікою та розташуванням елементів. Виявлені дрібні відмінності є свідомими рішеннями під час розробки і не впливають на загальну відповідність дизайн-системі.