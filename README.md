Mini‑messenger with text chat and group rooms on FastAPI + WebSocket, inspired by Telegram.

🚀 Stack
Python 3.12, FastAPI, asyncio

SQLAlchemy (async ORM) + PostgreSQL

WebSocket for real‑time communication

Docker & Docker Compose for containerization

Alembic for migrations

Pytest for tests

📋 Features
WebSocket chat

Private and group chats

Message persistence in DB

"Read" status

Unique client_msg_id for deduplication

REST API

JWT authentication (/api/v1/auth/token)

CRUD for users and chats

Message history:

http
GET /api/v1/history/{chat_id}?skip=0&limit=100
Tests — 19 passing Pytest tests (example output below).

🛠 Quick Start
Clone the repository:

bash
git clone https://github.com/Froloveee3/windi-messenger.git
cd windi-messenger
Create .env:

Copy .env.example to .env:

bash
cp .env.example .env
Set variables in .env (example):

dotenv
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=messenger
POSTGRES_TEST_DB=messenger_test
POSTGRES_PORT=5432

DATABASE_URL=postgresql+asyncpg://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:${POSTGRES_PORT}/${POSTGRES_DB}

SECRET_KEY=I0KjnLaDg8WnK-xY1ynHh1xn-uNPActP32hmi8Z7OT8
Build and run everything with Docker Compose:

bash
docker compose up --build
Backend is available at http://localhost:8000/:

Healthcheck: GET /api/v1/health/

Swagger/OpenAPI: http://localhost:8000/docs

ReDoc: http://localhost:8000/redoc

Run tests (container “test”):

bash
docker compose run --rm test
# 19 passed, 3 warnings
📖 API Examples
Get a token

bash
curl -X POST http://localhost:8000/api/v1/auth/token \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d "username=user@example.com&password=secret"
Create a user

bash
curl -X POST http://localhost:8000/api/v1/users/ \
    -H "Authorization: Bearer <TOKEN>" \
    -H "Content-Type: application/json" \
    -d '{"name":"User","email":"user@test.com","password":"secret"}'
WebSocket connection

Connect to WebSocket:

bash
wscat -c "ws://localhost:8000/api/v1/ws/<CHAT_ID>?token=<TOKEN>"
Send a message:

bash
{"type": "message", "text": "Some text", "client_msg_id": "msg-1"}
Mark message as read:

bash
{"type":"read","message_id":<MESSAGE_ID>}
📂 Migrations
Scripts are in alembic/versions/ (included in the repository).

On container start, the following is executed:

bash
alembic upgrade head
🛡 Admin Rights
By default, all new users are created with is_admin = FALSE. To grant admin rights to a user:

bash
# For example, if POSTGRES_USER=postgres and POSTGRES_DB=messenger
docker compose exec db psql -U postgres -d messenger
Once inside the console, run the SQL:

sql
UPDATE users
SET is_admin = TRUE
WHERE id = 1;
Verify:

sql
SELECT id, name, email, is_admin
FROM users
WHERE id = 1;
The user with id = 1 now has administrative commands.

✅ Testing
bash
# Run tests
docker compose run --rm test
# Output: 19 passed, 3 warnings