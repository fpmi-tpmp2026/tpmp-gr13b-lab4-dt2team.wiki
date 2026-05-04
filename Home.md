```markdown
# Автопарк — командный проект

## Описание задачи
Консольное приложение для управления автопарком: учёт автомобилей, водителей, заказов, отчёты, расчёт заработка водителей.

## Навигация по Wiki

- [Глоссарий](Глоссарий)
- [Функциональные требования](Функциональные-требования)
- [Спецификация проекта (диаграммы)](https://github.com/fpmi-tpmp2026/tpmp-gr13b-lab4-dt2team/wiki/%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-(%D0%B4%D0%B8%D0%B0%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B))
- [Дополнительная спецификация](Дополнительная-спецификация)
- [Схема базы данных](Схема-базы-данных)
- [Репозиторий проекта](Репозиторий-проекта)

## Ссылки
- [Репозиторий с кодом](https://github.com/ignatmurav/tpmp-lab4-code)

---

# Диаграммы для индивидуального проекта (Вариант 15)

## Диаграмма вариантов использования

```mermaid
graph TB
    Actor(Пользователь) --> UC1(Войти в систему)
    Actor --> UC2(Управление рейсами)
    Actor --> UC3(Управление категориями)
    
    UC2 --> UC4(Создать рейс)
    UC2 --> UC5(Просмотреть рейсы)
    UC2 --> UC6(Обновить рейс)
    UC2 --> UC7(Удалить рейс)
    
    UC3 --> UC8(Создать категорию)
    UC3 --> UC9(Просмотреть категории)
    UC3 --> UC10(Обновить категорию)
    UC3 --> UC11(Удалить категорию)
```

### Текстовый сценарий для варианта использования «Создать рейс»

**Основной поток:**
1. Пользователь выбирает пункт меню «Создать рейс».
2. Система отображает форму для ввода данных рейса (марка автомобиля, номер автомобиля, пункт назначения, грузоподъёмность, стоимость единицы груза, общая стоимость груза, category_id).
3. Пользователь заполняет все поля и нажимает «Сохранить».
4. Система проверяет корректность данных (грузоподъёмность > 0, стоимость > 0, пункт назначения не пуст).
5. Система сохраняет новый рейс в базе данных.
6. Система отображает сообщение об успешном создании и возвращает к списку рейсов.

**Альтернативный поток (некорректные данные):**
4a. Система обнаруживает ошибку в данных (например, отрицательная грузоподъёмность).
5a. Система отображает сообщение об ошибке и предлагает исправить данные.
6a. Пользователь исправляет данные и повторяет шаг 3.

## Диаграмма деятельности для аутентификации («Войти в систему»)

```mermaid
graph TD
    Start([Начало]) --> ShowForm(Отобразить форму входа)
    ShowForm --> InputData(Ввод логина и пароля)
    InputData --> Validate{Проверка\nучётных данных}
    Validate -- Данные верны --> GenerateToken(Сгенерировать токен сессии)
    GenerateToken --> Redirect(Перенаправить на главную страницу)
    Redirect --> End([Конец])
    Validate -- Данные неверны --> ShowError(Показать сообщение об ошибке)
    ShowError --> Retry{Попробовать\nснова?}
    Retry -- Да --> InputData
    Retry -- Нет --> End
```

## Диаграмма деятельности для операций над основной сущностью «Рейс» (CRUD)

```mermaid
graph TD
    Start([Начало]) --> ChooseAction{Выбор действия}
    ChooseAction -- Создать --> CreateForm(Отобразить форму создания)
    CreateForm --> FillData(Заполнить данные)
    FillData --> Save(Сохранить в БД)
    Save --> End([Конец])
    
    ChooseAction -- Чтение --> ReadList(Запросить список рейсов)
    ReadList --> DisplayList(Отобразить список)
    DisplayList --> End
    
    ChooseAction -- Обновить --> SelectRecord(Выбрать рейс для редактирования)
    SelectRecord --> LoadData(Загрузить данные рейса)
    LoadData --> EditForm(Отобразить форму редактирования)
    EditForm --> UpdateData(Обновить данные)
    UpdateData --> SaveUpdate(Сохранить изменения)
    SaveUpdate --> End
    
    ChooseAction -- Удалить --> SelectDel(Выбрать рейс для удаления)
    SelectDel --> Confirm{Подтверждение}
    Confirm -- Да --> DeleteFromDB(Удалить из БД)
    DeleteFromDB --> End
    Confirm -- Нет --> End
```

## Диаграмма классов для аутентификации

```mermaid
classDiagram
    class User {
        +int id
        +string login
        +string passwordHash
        +string role
        +bool authenticate(string login, string password)
        +string generateToken()
    }
    
    class AuthService {
        +User currentUser
        +bool login(string login, string password)
        +void logout()
        +bool isAuthenticated()
    }
    
    class AuthController {
        +AuthService service
        +void showLoginForm()
        +void submitLogin(string login, string password)
        +void logoutAction()
    }
    
    AuthController --> AuthService
    AuthService --> User
```

## Диаграмма классов для основной сущности «Рейс»

```mermaid
classDiagram
    class Route {
        +int id
        +string carBrand
        +string carNumber
        +string destination
        +double loadCapacity
        +double unitCost
        +double totalCost
        +int categoryId
        +double calculateTotalCost()
        +bool validate()
    }
    
    class Category {
        +int id
        +string catName
        +string catDescription
    }
    
    class RouteDAO {
        +List~Route~ getAll()
        +Route getById(int id)
        +bool create(Route route)
        +bool update(Route route)
        +bool delete(int id)
        +List~Route~ findByLoadCapacity(double min)
    }
    
    class RouteController {
        +RouteDAO dao
        +void showList()
        +void showCreateForm()
        +void createRoute(Route route)
        +void showEditForm(int id)
        +void updateRoute(Route route)
        +void deleteRoute(int id)
    }
    
    Route --> Category
    RouteController --> RouteDAO
    RouteDAO --> Route
```

## Диаграмма последовательности для аутентификации («Войти в систему»)

```mermaid
sequenceDiagram
    participant User as Пользователь
    participant View as Форма входа
    participant Controller as AuthController
    participant Service as AuthService
    participant DB as База данных
    
    User->>View: Ввод логина/пароля
    View->>Controller: submitLogin(login, pass)
    Controller->>Service: login(login, pass)
    Service->>DB: findUserByLogin(login)
    DB-->>Service: User (или null)
    alt User найден
        Service->>Service: verifyPassword(pass, hash)
        alt Пароль верен
            Service->>Service: generateToken()
            Service-->>Controller: success + token
            Controller-->>View: redirectToHome()
            View-->>User: Главная страница
        else Пароль неверен
            Service-->>Controller: error("Неверный пароль")
            Controller-->>View: showError()
            View-->>User: Сообщение об ошибке
        end
    else User не найден
        Service-->>Controller: error("Логин не существует")
        Controller-->>View: showError()
        View-->>User: Сообщение об ошибке
    end
```

## Диаграмма последовательности для операции над основной сущностью («Создать рейс»)

```mermaid
sequenceDiagram
    participant User as Пользователь
    participant View as Форма рейса
    participant Controller as RouteController
    participant DAO as RouteDAO
    participant DB as База данных
    
    User->>View: Заполнить поля и нажать "Создать"
    View->>Controller: createRoute(routeData)
    Controller->>Controller: validate(routeData)
    alt Данные корректны
        Controller->>DAO: create(route)
        DAO->>DB: INSERT INTO routes...
        DB-->>DAO: success (id)
        DAO-->>Controller: true
        Controller-->>View: redirectToList()
        View-->>User: Список рейсов с новым элементом
    else Данные некорректны
        Controller-->>View: validationError()
        View-->>User: Сообщение об ошибке валидации
    end
```

## Диаграмма компонентов (общая структура проекта)

```mermaid
graph TB
    subgraph Клиентская часть
        WebUI[Веб-интерфейс\n.html/css/js]
    end
    
    subgraph Серверная часть
        Controller[Контроллеры\nAuthController, RouteController]
        Service[Сервисы\nAuthService, RouteService]
        DAO[DAO слой\nRouteDAO, CategoryDAO]
    end
    
    subgraph База данных
        DB[(PostgreSQL/MySQL\nТаблицы: routes, categories, users)]
    end
    
    subgraph Вспомогательные файлы
        Config[Конфигурация\nconfig.json]
        Logs[Логи\napp.log]
        Docs[Документация\nwiki, диаграммы]
    end
    
    WebUI -->|HTTP/REST| Controller
    Controller --> Service
    Service --> DAO
    DAO -->|SQL| DB
    
    Controller -.-> Config
    Controller -.-> Logs
    Service -.-> Docs
```