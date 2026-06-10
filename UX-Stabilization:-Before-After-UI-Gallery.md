## Проблема
На мобільних розмірах екрану (375px, 768px) хедер мав position: absolute і перекривав контент сторінки — кнопки Log In, Sign Up та Get started були недоступні для натискання через overlay-елементи з вищим z-index.
Зачеплені сторінки: HomePage, LoginPage, RegisterPage

## Виправлення
Файли:

* client/src/components/AppHeader.vue
* client/src/views/HomePage.vue
* client/src/views/LoginPage.vue
* client/src/views/RegisterPage.vue

Суть фіксу: на breakpoint ≤768px хедер переведено з position: absolute у position: relative з явним z-index: 20, що виводить його з потоку overlay і робить кнопки клікабельними.

###  HomePage — Before (375px / 768px)
Хедер перекривав hero-секцію через position: absolute і .hero__overlay з position: absolute; inset: 0. Кнопки Log In, Sign Up, Get started фізично не реагували на кліки.

### HomePage — After
375px — хедер відображається блоком над контентом, усі кнопки клікабельні.
768px — верстка стабільна, хедер не перекриває hero.
960px — без змін, десктопна версія не зачеплена.
1024px — без змін.


## Before 375px:
<img width="891" height="922" alt="image" src="https://github.com/user-attachments/assets/b7256e92-764c-4fb8-ab4b-2dd4412fdeae" />

## After 375px:
<img width="946" height="928" alt="image" src="https://github.com/user-attachments/assets/ba66a4b4-a992-4ec5-8511-716257164ed7" />

## Before 768px:
<img width="1046" height="927" alt="image" src="https://github.com/user-attachments/assets/673aa801-6907-432e-a94b-b3457133cfe5" />


## After 768px:
<img width="1109" height="911" alt="image" src="https://github.com/user-attachments/assets/35eac3c5-8330-46c9-bb00-cb694611ec9b" />

### LoginPage — Before
Хедер мав синій фон через обгортку <div class="login-page__header"> з position: relative; z-index: 2. Візуально відрізнявся від RegisterPage.


### LoginPage — After
Обгортку видалено. Хедер прозорий, поведінка ідентична RegisterPage. На ≤768px — position: relative; z-index: 20.

### RegisterPage — Before
Хедер перекривав форму на ≤768px через відсутність медіа-правила для мобільного breakpoint.

### RegisterPage — After
Додано медіа-правило: на ≤768px хедер переходить у position: relative; z-index: 20.


## Підсумок

Сторінка | Проблема | Статус
-- | -- | --
HomePage | Кнопки не клікались на ≤768px | Виправлено
LoginPage | Хедер мав синій фон, перекривав контент | Виправлено
RegisterPage | Хедер перекривав форму на ≤768px | Виправлено
