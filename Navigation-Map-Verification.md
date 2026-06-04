# Загальна інформація
Документ підтверджує, що всі навігаційні маршрути додатку є робочими, не містять тупикових посилань та коректно обробляють граничні випадки. Перевірка проводилась вручну під час аудиту інтерфейсу.

# Схема навігації
<img width="800" height="679" alt="image" src="https://github.com/user-attachments/assets/fbdb9408-f122-41fc-8e02-dc786cfa10fe" />

## Таблиця маршрутів
### Публічні маршрути
<html>
<body>
<!--StartFragment-->
Маршрут | Компонент | Призначення
-- | -- | --
/ | HomePage | Головна сторінка
/login | LoginPage | Сторінка входу
/register | RegisterPage | Реєстрація
/tournaments | BrowseTournamentsPage | Перегляд турнірів
/tournaments/:id | TournamentPage | Деталі турніру
/:pathMatch(.*) | NotFoundPage | Сторінка 404

<!--EndFragment-->
</body>
</html>

### Захищені маршрути
<html>
<body>
<!--StartFragment-->
Маршрут | Роль | Компонент
-- | -- | --
/dashboard | будь-яка | DashboardPage
/onboarding/sport-selection | будь-яка | SportSelectionPage
/tournaments/create | organizer | CreateTournamentPage
/tournaments/:id/edit | organizer | EditTournamentPage
/tournaments/:id/join | player | JoinTournamentPage

<!--EndFragment-->
</body>
</html>


### Перевірені сценарії
Неавторизований користувач при спробі відкрити захищений маршрут автоматично перенаправляється на /login. Після успішного входу користувач потрапляє на /dashboard. Якщо профіль не заповнено, спрацьовує редірект на /onboarding/sport-selection.
Маршрути з обмеженням за роллю перевіряються через meta.role у роутері. Користувач з невідповідною роллю перенаправляється на /dashboard.
Будь-який неіснуючий маршрут обробляється компонентом NotFoundPage з посиланням для повернення на головну — тупикових маршрутів немає.


# Висновок
Всі маршрути додатку перевірено вручну. Битих посилань, тупикових переходів та некоректних редіректів не виявлено.
