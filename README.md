# Auth Service — Сервис авторизации

Микросервис аутентификации и авторизации для проекта бронирования билетов.
Отвечает за регистрацию пользователей, выдачу JWT-токенов, смену пароля,
выход из системы и проверку валидности токенов для других микросервисов
через RabbitMQ.

## Обзор

Сервис предоставляет:

- **Регистрацию** новых пользователей с хешированием пароля.
- **Аутентификацию** по email/паролю с выдачей пары токенов:
  - access-token (30 минут);
  - refresh-token (7 дней).
- **Смену пароля** с проверкой старого пароля.
- **Выход из системы** (инвалидация токена) и очистку устаревших записей.
- **Проверку токена** для других микросервисов через очередь RabbitMQ `auth_check`.

Токены подписываются двумя разными секретами (`JWT_SECRET_KEY` для access,
`JWT_REFRESH_SECRET_KEY` для refresh), алгоритм задаётся через `ALGORITHM`.

---

## Архитектура

- **HTTP API** — FastAPI.
- **БД** — SQLAlchemy + PostgreSQL (строка подключения в `DB_HOST`).
- **Брокер** — RabbitMQ: очередь `auth_check` для синхронной проверки
  токена другими сервисами (RPC-паттерн через `reply_to`/`correlation_id`).

---

## Технологический стек

| Компонент         | Назначение                                   |
|-------------------|----------------------------------------------|
| FastAPI           | HTTP API                                     |
| SQLAlchemy        | ORM, работа с БД                             |
| passlib (CryptContext) | Хеширование паролей                     |
| python-jose       | Подпись/проверка JWT (в `auth_data.py`)      |
| PyJWT             | Проверка JWT (в `auth_bearer.py`)            |
| aio-pika / pika   | Работа с RabbitMQ (async + sync публикация)  |
| python-dotenv     | Загрузка переменных окружения                |


---

## Структура проекта

| Файл              | Роль                                                              |
|-------------------|-------------------------------------------------------------------|
| `auth_service.py` | Точка входа FastAPI, HTTP-эндпоинты, consumer RabbitMQ            |
| `auth_data.py`    | Хеширование паролей, создание access/refresh токенов              |
| `auth_bearer.py`  | Класс `JWTBearer` (FastAPI security) и `decodeJWT`                |
| `models.py`       | ORM-модели `User` и `TokenTable`                                  |
| `scemas.py`       | Pydantic-схемы запросов/ответов                                   |

---

## Переменные окружения

Создайте файл `.env` в корне сервиса:

```env
# Алгоритм подписи JWT
ALGORITHM=HS256

# Секреты (обязательно замените на надёжные значения!)
JWT_SECRET_KEY=your-access-secret
JWT_REFRESH_SECRET_KEY=your-refresh-secret

# Схема хеширования паролей для passlib
SCEMES=bcrypt

# Строка подключения к БД (SQLAlchemy)
DB_HOST=postgresql://user:password@localhost:5432/tickets
```

## API-эндпоинты
POST /register
Регистрация нового пользователя.

POST /login
Аутентификация и выдача пары токенов.

POST /change-password
Смена пароля пользователя.

POST /logout
Выход из системы. Требует заголовок Authorization: Bearer <access_token>.
Помечает текущий токен как неактивный (status = false) и удаляет записи
токенов старше одного дня.

Межсервисное взаимодействие (RabbitMQ)
Сервис подписан на очередь auth_check. Другие микросервисы отправляют
в неё access-токен и получают ответ 1 (валиден) или 0 (невалиден).

## Установка и запуск

```bash
# 1. Клонировать репозиторий и перейти в каталог сервиса
cd auth_service

# 2. Создать виртуальное окружение
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows

# 3. Установить зависимости 
pip install fastapi uvicorn sqlalchemy passlib[bcrypt] python-jose pyjwt \
            python-dotenv aio-pika pika psycopg2-binary

# 4. Создать .env (см. раздел «Переменные окружения»)

# 5. Запустить сервис
uvicorn auth_service:app --host 0.0.0.0 --port 8000
```
## Требования к окружению:

запущенный PostgreSQL;

запущенный RabbitMQ на localhost:5672 с учёткой guest/guest
(или измените строку подключения в auth_service.py);

созданные таблицы.

# Booking Service — Сервис бронирования билетов

Микросервис бронирования для проекта бронирования билетов.
Отвечает за поиск рейсов, бронирование и отмену мест, хранение данных
пассажиров и платёжной информации. Перед выполнением любой операции
проверяет авторизацию пользователя через **Auth Service** по RabbitMQ.

---

## Обзор

Сервис предоставляет:

- **Поиск рейсов** по пункту назначения, пункту отправления и дате.
- **Бронирование места** на рейс с указанием списка пассажиров
  (имя, фамилия, паспортные данные).
- **Отмену брони** с удалением связанных записей пассажиров.
- **Внесение платёжных данных** для брони.

Каждый эндпоинт требует заголовок `Authorization` с access-токеном.
Токен передаётся в **Auth Service** через очередь `auth_check`; если токен
валиден — операция выполняется, иначе возвращается `401 Unauthorized`.

---

## Взаимодействие с Auth Service

**RPC-паттерн проверки токена** реализован классом `AuthClient`:

1. Создаётся эксклюзивная очередь `callback_queue` для ответа.
2. В очередь `auth_check` публикуется сообщение:
   - `body` — access-токен;
   - `reply_to = callback_queue`;
   - `correlation_id = uuid4()`.
3. Сервис ожидает ответа, сверяя `correlation_id`.
4. Auth Service возвращает `"1"` (валиден) или `"0"` (невалиден),
   Booking Service преобразует ответ в `bool`.


---

## Технологический стек

| Компонент        | Назначение                                  |
|------------------|---------------------------------------------|
| FastAPI          | HTTP API                                    |
| SQLAlchemy       | ORM, работа с БД                            |
| pika             | Синхронный RPC-клиент к Auth Service        |
| python-dotenv    | Загрузка переменных окружения               |
| PostgreSQL       | База данных                                 |

---

## Структура проекта

| Файл                | Роль                                                       |
|---------------------|------------------------------------------------------------|
| `bokking_service.py`| Точка входа FastAPI, HTTP-эндпоинты, RPC-клиент `AuthClient` |
| `models.py`         | ORM-модели: `Flight`, `Passenger`, `Payment`, `Booking`, `Booking_Passangers` |
| `scemas.py`         | Pydantic-схемы запросов                                    |

---

## Переменные окружения

Создайте файл `.env` в корне сервиса:

```env
# Строка подключения к БД (SQLAlchemy)
DB_HOST=postgresql://postgres:1234@localhost/Booking
```

POST /book
Бронирование места на рейс для списка пассажиров.

DELETE /book
Отмена брони и удаление связанных пассажиров.

GET /search
Поиск рейсов по параметрам.

POST /payment
Внесение платёжных данных по брони.

## Установка и запуск
```bash
# 1. Перейти в каталог сервиса
cd booking_service

# 2. Создать виртуальное окружение
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows

# 3. Установить зависимости
pip install fastapi uvicorn sqlalchemy pika python-dotenv psycopg2-binary

# 4. Создать .env (см. «Переменные окружения»)

# 5. Запустить сервис
uvicorn bokking_service:app --host 0.0.0.0 --port 8001
```
## Требования к окружению:

запущенный PostgreSQL с базой Booking (или измените DSN);

запущенный RabbitMQ на localhost:5672 (guest/guest);

запущенный Auth Service, подписанный на очередь auth_check.
