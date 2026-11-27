# Student Management API

A FastAPI backend for managing students, subjects, exam marks, and class statistics, backed by PostgreSQL with SQLAlchemy (async), Alembic migrations, and JWT authentication.

## Tech Stack

- **Framework:** FastAPI (`uvicorn`)
- **Database:** PostgreSQL (`asyncpg`, SQLAlchemy 2.x, Alembic)
- **Auth & Security:** JWT (`PyJWT`), password hashing (`pwdlib` / `argon2-cffi`)
- **HTTP Client / Email:** `httpx` (Mailjet integration)
- **Testing:** `pytest`, `pytest-asyncio`

## Project Structure

```text
.
├── app/
│   ├── api/            # Route handlers and dependencies
│   ├── core/           # Configuration, security, and scopes
│   ├── exceptions/     # Custom exception classes
│   ├── models/         # SQLAlchemy ORM models
│   ├── repositories/   # Data access layer (interfaces & implementations)
│   ├── services/       # Business logic layer
│   ├── utils/          # Logging and utility helpers
│   ├── database.py     # Async database engine and session setup
│   └── main.py         # FastAPI app entrypoint and middleware
├── migrations/         # Alembic database migrations
├── tests/              # Pytest test suite
├── alembic.ini
├── requirements.txt
└── .env.example
```

## Setup

1. **Create and activate a virtual environment**

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root (see `.env.example` for reference) and set the required values:

   - `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_DRIVERNAME`
   - `APP_NAME`, `APP_VERSION`
   - `JWT_SECRET_KEY`, `JWT_ALGORITHM`, `JWT_ACCESS_EXPIRATION_MINUTE`, `JWT_REFRESH_EXPIRATION_DAYS`
   - `MAILJET_API_KEY`, `MAILJET_SECRET_KEY`
   - `MAX_RETRIES`, `BASE_DELAY`, `MAX_DELAY`

4. **Run database migrations**

   ```bash
   alembic upgrade head
   ```

## Running the Application

Start the development server with:

```bash
uvicorn app.main:app --reload
```

Once running, interactive API documentation is available at:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## API Endpoints

- `/auth` — Authentication and token management
- `/students` — Student management
- `/subjects` — Subject management
- `/exam-marks` — Exam mark management
- `/class` — Class statistics

## Running Tests

```bash
pytest
```
