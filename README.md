# 📝 Todo API — Laravel REST API для управления задачами

REST API для управления списком задач (To-Do List), реализованный на **Laravel 10**.

## Стек

| Компонент     | Версия |
|---------------|--------|
| PHP           | ≥ 8.1  |
| Laravel       | 10.x   |
| База данных   | SQLite (по умолчанию) / MySQL |

---

## Установка и запуск

### 1. Клонировать репозиторий

```bash
git clone https://github.com/your-username/todo-api.git
cd todo-api
```

### 2. Установить зависимости

```bash
composer install
```

### 3. Настроить окружение

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Создать файл базы данных SQLite

```bash
touch database/database.sqlite
```

> **MySQL**: Раскомментировать MySQL-блок в `.env` и указать реквизиты БД.

### 5. Выполнить миграции

```bash
php artisan migrate
```

### 6. (Опционально) Заполнить тестовыми данными

```bash
php artisan db:seed
```

### 7. Запустить сервер разработки

```bash
php artisan serve
```

API доступен по адресу: **http://localhost:8000/api**

---

## Эндпоинты API

| Метод    | URL              | Описание                  |
|----------|------------------|---------------------------|
| `GET`    | `/api/tasks`     | Список всех задач         |
| `POST`   | `/api/tasks`     | Создать задачу            |
| `GET`    | `/api/tasks/{id}`| Получить задачу по ID     |
| `PUT`    | `/api/tasks/{id}`| Обновить задачу           |
| `DELETE` | `/api/tasks/{id}`| Удалить задачу            |

### Поля задачи

| Поле          | Тип      | Обязательное | Описание                                       |
|---------------|----------|:------------:|------------------------------------------------|
| `title`       | `string` | ✅           | Заголовок (макс. 255 символов)                 |
| `description` | `string` | ❌           | Описание задачи                                |
| `status`      | `enum`   | ❌           | `pending` \| `in_progress` \| `done` (умолч. `pending`) |

---

## Примеры запросов

### Создать задачу

```http
POST /api/tasks
Content-Type: application/json

{
    "title": "Изучить Laravel",
    "description": "Пройти официальную документацию",
    "status": "in_progress"
}
```

**Ответ `201 Created`:**
```json
{
    "message": "Задача успешно создана.",
    "data": {
        "id": 1,
        "title": "Изучить Laravel",
        "description": "Пройти официальную документацию",
        "status": "in_progress",
        "created_at": "2024-01-01T12:00:00.000000Z",
        "updated_at": "2024-01-01T12:00:00.000000Z"
    }
}
```

---

### Получить список задач

```http
GET /api/tasks
```

**Ответ `200 OK`:**
```json
{
    "data": [
        {
            "id": 1,
            "title": "Изучить Laravel",
            "description": "Пройти официальную документацию",
            "status": "in_progress",
            "created_at": "2024-01-01T12:00:00.000000Z",
            "updated_at": "2024-01-01T12:00:00.000000Z"
        }
    ]
}
```

---

### Получить одну задачу

```http
GET /api/tasks/1
```

**Ответ `200 OK`:**
```json
{
    "data": {
        "id": 1,
        "title": "Изучить Laravel",
        "description": "Пройти официальную документацию",
        "status": "in_progress",
        "created_at": "...",
        "updated_at": "..."
    }
}
```

---

### Обновить задачу

```http
PUT /api/tasks/1
Content-Type: application/json

{
    "status": "done"
}
```

**Ответ `200 OK`:**
```json
{
    "message": "Задача успешно обновлена.",
    "data": { ... }
}
```

---

### Удалить задачу

```http
DELETE /api/tasks/1
```

**Ответ `200 OK`:**
```json
{
    "message": "Задача успешно удалена."
}
```

---

## Ошибки валидации

При нарушении правил валидации API возвращает `422 Unprocessable Entity`:

```json
{
    "message": "Поле «Заголовок» обязательно для заполнения.",
    "errors": {
        "title": [
            "Поле «Заголовок» обязательно для заполнения."
        ]
    }
}
```

---

## Тесты

Проект содержит **Feature-тесты** для всех эндпоинтов (SQLite in-memory):

```bash
php artisan test
```

Или через PHPUnit напрямую:

```bash
./vendor/bin/phpunit
```

---

## Структура проекта

```
todo-api/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── TaskController.php   # CRUD-логика
│   │   └── Requests/
│   │       ├── StoreTaskRequest.php  # Валидация создания
│   │       └── UpdateTaskRequest.php # Валидация обновления
│   └── Models/
│       └── Task.php                  # Eloquent-модель
├── database/
│   ├── factories/
│   │   └── TaskFactory.php           # Фабрика для тестов
│   ├── migrations/
│   │   └── ..._create_tasks_table.php
│   └── seeders/
│       └── DatabaseSeeder.php        # Тестовые данные
├── routes/
│   └── api.php                       # API-маршруты
├── tests/
│   └── Feature/
│       └── TaskApiTest.php           # Feature-тесты
├── .env.example
├── phpunit.xml
└── composer.json
```
