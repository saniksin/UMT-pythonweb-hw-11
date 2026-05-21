# Homework 11 — Contacts REST API (auth + JWT + email + avatars)

REST API для зберігання та управління особистими контактами. Це розширення
[Homework 8](https://github.com/saniksin/UMT-pythonweb-hw-08) — додано **аутентифікацію**, **авторизацію через
JWT**, **верифікацію електронної пошти**, **rate limiting**, **CORS** і
**завантаження аватара через Cloudinary**.

Стек: **FastAPI · SQLAlchemy 2.0 (async) · PostgreSQL · Alembic · Pydantic v2 ·
FastAPI-Mail · slowapi · Cloudinary · Docker Compose · uv**.

## Зміст

- [Що нового порівняно з Homework 8](#що-нового-порівняно-з-Homework-8)
- [Структура проєкту](#структура-проєкту)
- [Передумови](#передумови)
- [Конфігурація (.env)](#конфігурація-env)
- [Запуск у Docker Compose](#запуск-у-docker-compose)
- [Запуск локально (uv + uvicorn)](#запуск-локально-uv--uvicorn)
- [Міграції (Alembic)](#міграції-alembic)
- [Seed-скрипт та smoke-тест](#seed-скрипт-та-smoke-тест)
- [Документація API (Swagger)](#документація-api-swagger)
- [Опис ендпоінтів](#опис-ендпоінтів)
- [Приклади використання (curl)](#приклади-використання-curl)
- [Архітектура](#архітектура)
- [Перевірка вимог завдання](#перевірка-вимог-завдання)

---

## Що нового порівняно з Homework 8

| Можливість | Деталі |
|------------|--------|
| **Реєстрація** | `POST /api/auth/register` — bcrypt-хеш пароля, gravatar за email, `201 Created` / `409 Conflict` (на дублікат email або username). |
| **Логін + JWT** | `POST /api/auth/login` — OAuth2-сумісна форма, повертає `access_token` (JWT). Невірні креди → `401 Unauthorized`, непідтверджена пошта → `401`. |
| **Авторизація** | `Depends(get_current_user)` дешифрує JWT і витягує `User` із БД. Усі `/contacts/*` тепер під захистом. |
| **Ізоляція tenants** | Кожен контакт прив'язано до `user_id`. Унікальність `email`/`phone` стала **per-user** (два юзери можуть мати того ж самого «Тоні Старка»). Користувач B не побачить і не зможе модифікувати дані користувача A — repository завжди фільтрує по `user.id`. |
| **Верифікація email** | `POST /api/auth/register` асинхронно (`BackgroundTasks`) надсилає лист із JWT-токеном через `fastapi-mail`. `GET /api/auth/confirmed_email/{token}` встановлює `user.confirmed = True`. `POST /api/auth/request_email` — повторно надіслати лист. |
| **Rate limit** | `slowapi` обмежує `GET /api/users/me` до **10 req/min на IP**. 11-й запит → `429 Too Many Requests`. |
| **CORS** | `CORSMiddleware` з origin-list із `.env` (`CORS_ORIGINS=*` або через кому). |
| **Avatar** | `PATCH /api/users/avatar` — `multipart/form-data` файл, заливається у Cloudinary (`UploadFileService`), URL зберігається в `users.avatar`. |
| **Docker Compose** | `docker-compose up` піднімає Postgres + застосунок, чекає `pg_isready`, автоматично виконує `alembic upgrade head`. |

---

## Структура проєкту

```
UMT-pythonweb-hw-11/
├── docker-compose.yml          # Postgres + app, з healthcheck і автоміграціями
├── Dockerfile                  # python:3.14-slim + uv pip install
├── alembic.ini                 # шлях до миграцій
├── main.py                     # FastAPI app, CORS, rate-limit handler, всі роутери
├── pyproject.toml              # uv-залежності
├── uv.lock                     # лок-файл (генерується `uv sync`)
├── .python-version             # 3.14
├── .env.example                # шаблон конфігурації (без секретів)
├── .env                        # локальні значення (gitignored)
├── .gitignore
├── README.md
│
├── migrations/                 # Alembic-міграції (async)
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       ├── f60ca8e17744_init_contacts.py
│       └── a1b2c3d4e5f6_add_users_and_link_contacts.py
│
├── scripts/                    # допоміжні E2E-скрипти (через httpx ASGI transport)
│   ├── seed.py                 # реєструє demo-користувача й засіває 6 контактів
│   └── smoke.py                # 19 кроків — auth, CRUD, isolation, CORS, rate-limit, avatar, email
│
└── src/
    ├── api/                    # HTTP-шар
    │   ├── auth.py             # /auth/register, /login, /confirmed_email/{token}, /request_email
    │   ├── users.py            # /users/me (rate-limited), /users/avatar
    │   ├── contacts.py         # CRUD + /birthdays — все під get_current_user
    │   └── utils.py            # /healthchecker
    ├── conf/
    │   └── config.py           # Pydantic Settings (DB, JWT, MAIL, Cloudinary, CORS)
    ├── database/
    │   ├── db.py               # DatabaseSessionManager + get_db
    │   └── models.py           # User + Contact (FK + per-user unique)
    ├── repository/
    │   ├── users.py            # CRUD юзера
    │   └── contacts.py         # CRUD контактів — кожен запит scoped до user.id
    ├── services/
    │   ├── auth.py             # Hash, create_access_token, get_current_user, email-token
    │   ├── users.py            # бізнес-логіка юзерів (+ gravatar)
    │   ├── email.py            # FastAPI-Mail wrapper, send_verification_email
    │   ├── upload_file.py      # Cloudinary uploader
    │   ├── contacts.py         # бізнес-логіка контактів
    │   └── templates/
    │       └── verify_email.html
    └── schemas.py              # Pydantic схеми (Contact, User, Token, RequestEmail)
```

---

## Передумови

- **Docker + Docker Compose** — найпростіший спосіб запуску.
- *(альтернатива)* **Python 3.14**, **[uv](https://docs.astral.sh/uv/)** і
  локально запущений PostgreSQL — якщо ви хочете розробляти без Docker.
- **Cloudinary account** — для upload аватара. `CLD_NAME`, `CLD_API_KEY`,
  `CLD_API_SECRET` беруться з [console.cloudinary.com](https://console.cloudinary.com).
- **SMTP-кредитка** — для відправки verification-листів. Якщо це Gmail, у
  налаштуваннях акаунту створіть [App password](https://myaccount.google.com/apppasswords)
  і використайте його в `MAIL_PASSWORD`.

---

## Конфігурація (.env)

Усі секрети живуть у `.env` у корені проєкту. Скопіюйте шаблон і відредагуйте:

```bash
cp .env.example .env
```

Ключові змінні:

| Змінна | Призначення |
|--------|-------------|
| `DB_URL` | async-DSN: `postgresql+asyncpg://user:pass@host:port/db` |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | використовуються контейнером `postgres` |
| `JWT_SECRET` | секрет HS256 для access- та email-токенів |
| `JWT_EXPIRATION_SECONDS` | життя access-токена (за замовчуванням 3600) |
| `MAIL_*` | SMTP-параметри FastAPI-Mail |
| `CLD_NAME`, `CLD_API_KEY`, `CLD_API_SECRET` | Cloudinary |
| `CORS_ORIGINS` | `*` або список через кому, напр. `https://app.example.com,https://admin.example.com` |

> ⚠️ Усі секрети читаються лише з ENV / `.env`. У коді жодних літералів —
> див. `src/conf/config.py`.

---

## Запуск у Docker Compose

Найкоротший шлях:

```bash
cp .env.example .env             # відредагуйте секрети
docker compose up --build
```

Compose:

1. Підніме контейнер `postgres:16` з healthcheck (`pg_isready`).
2. Збере образ застосунку (Dockerfile).
3. Дочекається готовності Postgres і виконає `alembic upgrade head`.
4. Стартує uvicorn на `0.0.0.0:8000`.

Swagger буде доступний на <http://127.0.0.1:8000/docs>.

Для зупинки і повного очищення:

```bash
docker compose down -v           # -v: знести том із даними БД
```

---

## Запуск локально (uv + uvicorn)

```bash
# 1. встановити залежності
uv sync

# 2. підняти Postgres (можна Docker'ом окремо)
docker run -d --name some-postgres -p 5432:5432 -e POSTGRES_PASSWORD=567234 postgres:16
docker exec -it some-postgres psql -U postgres -c "CREATE DATABASE contacts_app;"

# 3. застосувати міграції
uv run alembic upgrade head

# 4. запустити сервер
uv run uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

---

## Міграції (Alembic)

URL до БД підставляється з `.env` (через `migrations/env.py`), тож в
`alembic.ini` секретів немає.

```bash
uv run alembic upgrade head                 # застосувати все
uv run alembic downgrade -1                 # відкат однієї ревізії
uv run alembic revision --autogenerate -m "опис змін"
uv run alembic history
```

Поточні ревізії:

1. `f60ca8e17744` — `init contacts` (з homework_8).
2. `a1b2c3d4e5f6` — `add users table and link contacts to users` (homework_11).
   Створює таблицю `users`, переносить унікальність `email`/`phone` контактів
   із глобальної на per-user, додає FK `contacts.user_id` із `ON DELETE CASCADE`.

---

## Seed-скрипт та smoke-тест

Обидва скрипти працюють напряму через **ASGI-транспорт `httpx`** —
**окремий uvicorn не потрібен**.

### `scripts/seed.py` — demo-юзер + 6 контактів

Реєструє demo-користувача, форсовано підтверджує його email (для зручності),
логіниться та засіває 6 контактів через REST API:

```bash
uv run python scripts/seed.py
```

### `scripts/smoke.py` — повний E2E-прогін

19 секцій, що покривають **усі вимоги завдання**:

| #   | Перевірка |
|-----|-----------|
| 1   | Health check |
| 2   | TRUNCATE users + contacts CASCADE |
| 3   | Register × 2 + duplicate email/username → 409 |
| 4   | Login до confirm → 401 |
| 5   | Force-confirm + login → JWT, wrong password → 401 |
| 6   | CRUD без токена → 401 |
| 7   | POST 6 контактів від user A → 201 |
| 8   | Validation (bad email/date/missing) → 422; per-user duplicate → 409 |
| 9   | GET list + GET by id (404 на 999999) |
| 10  | Search by first_name / last_name / email (ILIKE) |
| 11  | PUT update + updated_at refreshed |
| 12  | /birthdays — 7-day і 45-day вікна |
| 13  | DELETE + repeated DELETE → 404 |
| 14  | **Tenant isolation** — user B не бачить контактів user A |
| 15  | /users/me — поточний користувач |
| 16  | **Avatar upload** — Cloudinary uploader замочковано, URL персистнуто |
| 17  | **CORS preflight** — `Access-Control-Allow-Origin` у відповіді |
| 18  | **Rate limit** — 11-й `/users/me` за хвилину → 429 |
| 19  | **Email confirmation** — генерація JWT, GET `/confirmed_email/{token}` → 200 |

```bash
uv run python scripts/smoke.py
```

Успішний прогін закінчується банером `ALL CHECKS PASSED ✓`.

---

## Документація API (Swagger)

Після старту сервера:

- **Swagger UI:** http://127.0.0.1:8000/docs
- **ReDoc:** http://127.0.0.1:8000/redoc
- **OpenAPI JSON:** http://127.0.0.1:8000/openapi.json

В Swagger можна авторизуватися кнопкою `Authorize` (схема `OAuth2PasswordBearer`,
`tokenUrl=/api/auth/login`).

---

## Опис ендпоінтів

Базовий префікс — `/api`.

### Auth

| Метод | Шлях | Захист | Опис |
|-------|------|--------|------|
| `POST` | `/auth/register` | public | Реєстрація (`201 Created`, `409 Conflict` на дублікат) |
| `POST` | `/auth/login` | public | OAuth2 form (`username`, `password`), повертає `access_token` |
| `GET`  | `/auth/confirmed_email/{token}` | public | Підтвердження email |
| `POST` | `/auth/request_email` | public | Повторно надіслати лист підтвердження |

### Users

| Метод | Шлях | Захист | Опис |
|-------|------|--------|------|
| `GET`   | `/users/me` | JWT | **Rate limit 10/min**. Поточний користувач |
| `PATCH` | `/users/avatar` | JWT | `multipart/form-data file=…` → upload у Cloudinary |

### Contacts (всі під JWT)

| Метод | Шлях | Опис |
|-------|------|------|
| `GET`    | `/contacts/` | список (пагінація + пошук) |
| `GET`    | `/contacts/{id}` | один контакт |
| `POST`   | `/contacts/` | створити (`201 Created`) |
| `PUT`    | `/contacts/{id}` | оновити |
| `DELETE` | `/contacts/{id}` | видалити |
| `GET`    | `/contacts/birthdays` | дні народження на найближчі `?days=7` днів |

### Utils

| Метод | Шлях | Опис |
|-------|------|------|
| `GET` | `/healthchecker` | Перевірка з'єднання з БД |

---

## Приклади використання (curl)

> Всі приклади передбачають сервер на `http://127.0.0.1:8000`.

### 1. Реєстрація

```bash
curl -X POST http://127.0.0.1:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "tony_stark",
    "email": "tony@stark.io",
    "password": "iron-man-123"
  }'
# 201 Created → {"id":1,"username":"tony_stark","email":"tony@stark.io",
#                "avatar":"https://www.gravatar.com/avatar/…","confirmed":false}
```

### 2. Логін (отримати access_token)

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=tony_stark&password=iron-man-123" | jq -r .access_token)
echo "$TOKEN"
```

> Логін доступний лише після `GET /api/auth/confirmed_email/<token>` —
> відкрийте посилання, що прийшло на пошту.

### 3. Створити контакт

```bash
curl -X POST http://127.0.0.1:8000/api/contacts/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "first_name": "Peter",
    "last_name": "Parker",
    "email": "peter@dailybugle.com",
    "phone": "+380501112233",
    "birthday": "2001-08-10"
  }'
```

### 4. Поточний користувач (rate-limited 10/min)

```bash
curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/api/users/me
```

### 5. Завантажити аватар

```bash
curl -X PATCH http://127.0.0.1:8000/api/users/avatar \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./me.png"
```

---

## Архітектура

Проєкт організовано за принципами **clean / layered architecture** —
успадковано з homework_8 і розширено auth-шаром:

```
HTTP request  (з JWT у заголовку Authorization)
    │
    ▼
┌───────────────────────────────────────────┐
│  src/api/{auth,users,contacts}.py         │  ← FastAPI router, валідація Pydantic,
│  + Depends(get_current_user)              │     обробка HTTPException
└────────────────┬──────────────────────────┘
                 ▼
┌───────────────────────────────────────────┐
│  src/services/{auth,users,contacts,...}py │  ← Бізнес-логіка
│  + Hash, JWT, gravatar, fastapi-mail,     │
│    cloudinary                             │
└────────────────┬──────────────────────────┘
                 ▼
┌───────────────────────────────────────────┐
│  src/repository/{users,contacts}.py       │  ← Запити до БД через SQLAlchemy
│  contacts завжди scoped до user.id        │
└────────────────┬──────────────────────────┘
                 ▼
┌───────────────────────────────────────────┐
│  src/database/models.py   (User, Contact) │  ← ORM, FK з ON DELETE CASCADE
│  src/database/db.py       (session mgr)   │
└───────────────────────────────────────────┘
```

---

## Перевірка вимог завдання

| # | Вимога task.txt | Де реалізовано | Перевіряється у smoke |
|---|-----------------|----------------|----------------------|
| 1 | Аутентифікація | `src/api/auth.py` · `src/services/auth.py` | §3–5 |
| 2 | JWT-авторизація (access_token) | `create_access_token`, `oauth2_scheme`, `get_current_user` | §5–6 |
| 3 | Користувач бачить тільки свої контакти | `repository/contacts.py` (фільтр по `user.id`) + `service/contacts.py` + `api/contacts.py` | §14 |
| 4 | Верифікація email | `services/email.py`, `auth.create_email_token`, `auth.get_email_from_token`, route `/auth/confirmed_email/{token}` | §19 |
| 5 | Rate limit на `/users/me` | `slowapi.Limiter` у `src/api/users.py` (`10/minute`) + handler у `main.py` | §18 |
| 6 | CORS | `CORSMiddleware` у `main.py`, origin-list з `.env` | §17 |
| 7 | Cloudinary avatar | `src/services/upload_file.py` + `PATCH /users/avatar` | §16 |
| 8 | 409 на дублікат при реєстрації | `auth.register_user` (двічі перевіряє email і username) | §3 |
| 9 | Хешування пароля | `passlib.bcrypt` у `Hash` | §3 (поле `hashed_password` у БД, не plain) |
| 10 | 201 Created на POST | `status_code=status.HTTP_201_CREATED` у register та `/contacts/` | §3, §7 |
| 11 | 401 при невірних кредах | `auth.login_user` | §4 (до confirm), wrong-password test у §5 |
| 12 | Усі секрети в `.env` | `pydantic-settings` (`src/conf/config.py`) | — |
| 13 | Docker Compose | `docker-compose.yml` + `Dockerfile` (postgres + app з автоміграцією) | — |
