# Spring-Boot-Java-REST_API

REST API для управления расходами: пользователи, категории и транзакции. CRUD-операции, PostgreSQL, Spring Boot и JdbcTemplate.

## 📋 Что это

Учебный проект — RESTful API на Spring Boot для трекинга расходов. Реализует CRUD-операции для ресурсов **user**, **category** и **transaction**. Данные хранятся в PostgreSQL, взаимодействие с БД — через `JdbcTemplate`.


Проект создан по мотивам бесплатного курса freeCodeCamp и служит практическим упражнением по структурированию и реализации простого API.

## 🎯 Зачем

- Понять, как устроен REST API на Spring Boot «изнутри».
- Попрактиковаться в проектировании эндпоинтов и работе с реляционной БД.
- Получить готовый шаблон для учебных и pet-проектов.

## 🛠 Технологии

| Технология | Роль |
|---|---|
| Spring Boot | Фреймворк для Java-веб-приложений |
| Java 11+ | Язык и версия JDK |
| Maven | Сборка и управление зависимостями |
| Spring Data JPA / JdbcTemplate | Доступ к данным |
| PostgreSQL | Реляционная БД |
| Postman | Тестирование эндпоинтов |

## 🚀 Как начать

### Что нужно установить

- **Java 11+** — [AdoptOpenJDK](https://adoptopenjdk.net/)
- **Maven** — [maven.apache.org](https://maven.apache.org/install.html)
- **PostgreSQL** — [postgresql.org](https://www.postgresql.org/download/)

### Запуск локально

```bash
# 1. Клонируйте репозиторий
git clone https://github.com/ol1c/Spring-Boot-Java-REST-API.git
cd Spring-Boot-Java-REST-API
sql
-- 2. Создайте базу данных в PostgreSQL
CREATE DATABASE expensetrackerdb;
properties
# 3. Пропишите доступы в src/main/resources/application.properties
spring.datasource.url=jdbc:postgresql://localhost:5432/expensetrackerdb
spring.datasource.username=expensetracker
spring.datasource.password=password
bash
# 4. Соберите и запустите
mvn clean install
mvn spring-boot:run
Приложение будет доступно по адресу http://localhost:8080.

Эндпоинты
Пример для ресурса categories:

Метод	Путь	Описание
GET	/api/categories	Все категории
GET	/api/categories/{id}	Категория по ID
POST	/api/categories	Создать категорию
PUT	/api/categories/{id}	Обновить категорию
DELETE	/api/categories/{id}	Удалить категорию
Пример ответа GET /api/categories:

json
[
  {
    "categoryId": 1,
    "userId": 1,
    "title": "Shopping",
    "description": "shopping expenses",
    "totalExpense": 500.0
  }
]
Пример тела запроса POST /api/categories:

json
{
  "title": "Shopping",
  "description": "shopping expenses"
}
Тестировать удобно через Postman.

