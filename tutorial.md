# 🚀 Первые 15 минут с Spring-Boot-Java-REST_API

## 🎯 Что вы построите

К концу этого руководства у вас будет запущенный локальный REST API, который отдает данные из базы. 

Вы сможете отправлять запросы и получать ответ в формате JSON:

```json
[
  {
    "categoryId": 1,
    "userId": 1,
    "title": "Shopping",
    "description": "shopping expenses",
    "totalExpense": 500.0
  }
]

Вы научитесь настраивать подключение к базе данных, запускать Spring Boot приложение и проверять его работу. На всё уйдет около 15 минут.

📋 Что понадобится

    Java 11+ (проверить: java -version)

    Maven (проверить: mvn -version)

    PostgreSQL (запущенный локально)

    Терминал (или командная строка)

    Postman или браузер для проверки API

Ничего клонировать заранее не нужно — всё сделаем по ходу.

Проверьте, что Java установлена:
bash

java -version

    💡 Вы должны увидеть что-то вроде openjdk version "11.0.15". Если вместо этого появилась ошибка — установите JDK с adoptopenjdk.net и вернитесь сюда.

🛠 Шаг 1. Клонируйте репозиторий

Скачайте код проекта на свой компьютер:
bash

git clone https://github.com/ol1c/Spring-Boot-Java-REST-API.git

Перейдите в папку проекта:
bash

cd Spring-Boot-Java-REST-API

    ✅ Контрольная точка: В терминале путь сменился на .../Spring-Boot-Java-REST-API.

🗄 Шаг 2. Создайте базу данных

Откройте консоль PostgreSQL (или используйте pgAdmin) и создайте базу:
sql

CREATE DATABASE expensetrackerdb;

    ✅ Контрольная точка: Вы должны увидеть сообщение CREATE DATABASE.

⚙️ Шаг 3. Настройте подключение

Откройте файл src/main/resources/application.properties в VS Code.

Добавьте туда три строки (замените значения на свои, если они отличаются):
properties

spring.datasource.url=jdbc:postgresql://localhost:5432/expensetrackerdb
spring.datasource.username=expensetracker
spring.datasource.password=password

Сохраните файл.

    ✅ Контрольная точка: Вы должны убедиться, что в файле нет опечаток в слове expensetrackerdb.

📦 Шаг 4. Соберите проект

В терминале выполните команду:
bash

mvn clean install

    💡 Вы должны увидеть в конце вывода строку: BUILD SUCCESS.

    Если сборка упала — проверьте, что Maven установлен и есть доступ в интернет.

🏃 Шаг 5. Запустите сервер

Выполните:
bash

mvn spring-boot:run

    💡 Вы должны увидеть в логах строку: Started Application in X.XXX seconds (JVM running for Y.YYY).

    Сервер запущен и слушает порт 8080.

🔍 Шаг 6. Проверьте API

Откройте браузер или Postman.

Введите адрес:
text

http://localhost:8080/api/categories

    💡 Вы должны увидеть пустой массив [] (если база пуста) или список категорий в формате JSON.

    Если вы видите ошибку Connection refused — проверьте, что PostgreSQL запущен.

🎉 Что получилось

У вас работает локальный REST API, который подключен к базе данных. Вы умеете запускать Spring Boot приложение и проверять его эндпоинты.

Теперь вы можете добавлять категории через POST-запрос в Postman:
json

{
  "title": "Shopping",
  "description": "shopping expenses"
}

И проверять их через GET-запрос.
🧭 Куда двигаться дальше

    📖 Справочник эндпоинтов — все доступные методы для user, category и transaction

    🧪 Как тестировать в Postman — пошаговая инструкция с примерами

    🏗 Структура проекта — как устроены контроллеры и JdbcTemplate