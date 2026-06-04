# Загальна інформація
Аудит проводився за допомогою інструменту Lighthouse у Chrome DevTools на зібраному production-білді (npm run build && npm run preview) за адресою http://localhost:4173.
Тестування виконувалось у двох режимах: Desktop та Mobile.

# Результати аудиту

### Desktop
1. Performance - 89
2. Accessibility - 93
3. Best Practices - 96
4. SEO - 100

<img width="944" height="904" alt="image" src="https://github.com/user-attachments/assets/6ca29e8c-c8ce-4492-b529-893b50fac4d4" />

### Mobile
1. Performance - 74
2. Accessibility - 91
3. Best Practices - 96
4. SEO - 100

<img width="955" height="901" alt="image" src="https://github.com/user-attachments/assets/a1d6ef33-3fa0-45d0-a718-b082ca97339c" />


## Що було зроблено для покращення показників
### Оптимізація зображень
Усі ключові зображення проекту було стиснуто через сервіс squoosh.app. Файл logo-icon.png, який використовується як фавіконка, мав початковий розмір 1463 KiB при відображенні розміром 30x30 пікселів. Після стиснення та зміни розміру до 60x60 пікселів файл зменшився до прийнятного розміру. Фонове зображення hero-bg.png розміром 675 KiB також було оптимізовано. Загалом оптимізовано всі великі растрові зображення в проекті.

### Виправлення атрибутів зображень
До тегу <img> логотипу в компоненті AppHeader.vue додано явні атрибути width="30" та height="30". Це усунуло попередження Lighthouse щодо Cumulative Layout Shift, оскільки браузер тепер резервує місце під зображення до його завантаження.

### Збірка production-білду
Lighthouse-аудит проводився на зібраному білді, а не на dev-сервері. Це дозволило отримати реальні показники з мінімізованим JavaScript та CSS, без зайвого коду Vite dev-сервера.

### SEO та метадані
До index.html додано тег <meta name="description"> з описом платформи. Створено файл public/robots.txt з дозволом індексації. В результаті показник SEO досяг 100 балів.

# Висновок
Цільовий показник 80+ балів за Performance та Accessibility на Desktop досягнуто. Desktop Performance склав 89 балів, Accessibility 93 бали. Мобільний показник Performance складає 74 бали, що є очікуваним результатом через суворіші умови симуляції мережі та процесора в мобільному режимі Lighthouse.
