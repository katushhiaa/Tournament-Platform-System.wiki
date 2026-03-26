Domain Model діаграма для концептуальної репрезентації об'єктів та сутностей без жорсткої прив'язки до БД
```mermaid
classDiagram
    class User {
        +string Повне_ім'я
        +date Дата_народження
        +string Пароль
        +string Емейл
        +string Телефон
        +boolean Організатор
    }

    class Tournament {
        +string Назва
        +timestamp Дата_і_час_початку
        +timestamp Дата_і_час_закінчення_реєстрації
        +timestamp Дата_і_час_закінчення_турніру
        +string Опис
        +string Умови
    }

    class Match {
        +integer Рівень
        +integer Порядковий_номер
        +timestamp Дата_і_час_початку
        +integer Кількість_очок_A
        +integer Кількість_очок_B
    }

    class GameType {
        +string Назва
    }

    User "1..*" -- "*" Tournament : Організовує
    User "*" -- "*" Tournament : Бере участь (Учасник)
    Tournament "*" -- "1" GameType : має
    Tournament "1" -- "*" Match : Містить

    Match "*" -- "1" User : Гравець А
    Match "*" -- "1" User : Гравець Б
    Match "*" -- "0..1" User : Переможець
```