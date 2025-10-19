# Backend - User Relationship Network API

A **FastAPI-based backend** that manages users, friendships, and hobbies using a **PostgreSQL** database.

---

## 🧰 Tech Stack

- **Framework:** FastAPI (v0.110+)
- **Database:** PostgreSQL (NeonDB)
- **ORM:** SQLAlchemy
- **Data Validation:** Pydantic
- **Package Manager:** uv (Python 3.13.2)

---

## 📂 Project Layout

```
backend/
├── main.py                # Application entry point
├── config.py              # Environment configuration
├── database.py            # Database connection & session setup
├── exceptions.py          # Custom exception handlers
├── models/
│   ├── __init__.py
│   └── user.py            # SQLAlchemy user model
├── schemas/
│   ├── __init__.py
│   └── user.py            # Pydantic schemas
├── routers/
│   ├── __init__.py
│   ├── users.py           # CRUD operations for users
│   └── graph.py           # User graph API
├── services/
│   ├── __init__.py
│   └── user_service.py    # Business logic layer
├── tests/
│   ├── __init__.py
│   └── test_users.py      # API test suite
├── .env                   # Local environment variables
├── .env.example           # Example environment file
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Install `uv`

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Install Dependencies

```bash
uv sync
```

### 3. Configure Environment

Create a `.env` file based on `.env.example`:

```
DATABASE_URL=postgresql://user:password@host:port/database?sslmode=require
PORT=8000
ENVIRONMENT=development
```

### 4. Run the Server

Development (auto-reload):
```bash
uv run fastapi dev main.py
```

Production:
```bash
uv run fastapi run main.py
```

Server URL: `http://localhost:8000`

---

## 🌐 API Overview

### **User Endpoints**

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/users/` | Retrieve all users |
| POST | `/api/users/` | Create a new user |
| PUT | `/api/users/{id}` | Update a user |
| DELETE | `/api/users/{id}` | Delete a user |
| POST | `/api/users/{id}/link` | Add a friendship |
| DELETE | `/api/users/{id}/unlink` | Remove a friendship |

### **Graph Endpoints**

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/graph` | Retrieve all nodes and edges |

### **System Endpoints**

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/` | API information |
| GET | `/health` | Health check |

---

## 🧩 Request & Response Examples

### Create a User

```bash
curl -X POST "http://localhost:8000/api/users/" \
-H "Content-Type: application/json" \
-d '{
  "username": "alice",
  "age": 25,
  "hobbies": ["reading", "gaming", "cooking"]
}'
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "username": "alice",
  "age": 25,
  "hobbies": ["reading", "gaming", "cooking"],
  "friends": [],
  "created_at": "2025-10-16T07:30:00Z",
  "popularity_score": 0.0
}
```

### Update User

```bash
curl -X PUT "http://localhost:8000/api/users/{user_id}" \
-H "Content-Type: application/json" \
-d '{
  "username": "alice_updated",
  "age": 26,
  "hobbies": ["reading", "gaming", "hiking"]
}'
```

### Link Users

```bash
curl -X POST "http://localhost:8000/api/users/{user_id}/link" \
-H "Content-Type: application/json" \
-d '{"friend_id": "{friend_id}"}'
```

### Unlink Users

```bash
curl -X DELETE "http://localhost:8000/api/users/{user_id}/unlink" \
-H "Content-Type: application/json" \
-d '{"friend_id": "{friend_id}"}'
```

### Graph Data

```bash
curl http://localhost:8000/api/graph
```

**Response:**
```json
{
  "nodes": [
    {
      "id": "uuid",
      "username": "alice",
      "age": 25,
      "hobbies": ["reading", "gaming"],
      "popularity_score": 2.5
    }
  ],
  "edges": [
    {
      "id": "user1-user2",
      "source": "user1_id",
      "target": "user2_id"
    }
  ]
}
```

---

## 🧪 Testing

Install test dependencies:
```bash
uv add pytest httpx pytest-cov --dev
```

Run tests:
```bash
uv run pytest tests/ -v
```

With coverage:
```bash
uv run pytest tests/ --cov=. --cov-report=term-missing
```

---

## ⚠️ Error Handling

| Code | Meaning |
|------|----------|
| 200 | Success |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 404 | Not Found |
| 409 | Conflict |
| 500 | Server Error |

**Example Error:**
```json
{
  "detail": "Cannot delete user with existing friendships. Unlink all friends first."
}
```

---

## 🧮 Core Logic

### Popularity Score Calculation

```python
def calculate_popularity_score(user: User, db: Session) -> float:
    friends = len(user.friends)
    shared = 0
    user_hobbies = set(user.hobbies)
    for friend in user.friends:
        shared += len(user_hobbies & set(friend.hobbies))
    score = friends + shared * 0.5
    return round(score, 2)
```

### Validation Constraints

- **Username:** 1–50 chars, alphanumeric + `_` / `-`
- **Age:** Between 1–150
- **Hobbies:** Must include at least one
- **Friendship Rules:**
  - No self-linking
  - No duplicate friendships
  - Cannot delete users with active friendships

---

## 🧱 Database Schema

### Users Table

```sql
CREATE TABLE users (
    id VARCHAR PRIMARY KEY,
    username VARCHAR UNIQUE NOT NULL,
    age INTEGER NOT NULL,
    hobbies VARCHAR[] NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### Friendships Table

```sql
CREATE TABLE user_friends (
    user_id VARCHAR REFERENCES users(id) ON DELETE CASCADE,
    friend_id VARCHAR REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, friend_id)
);
```

---

## ⚙️ Development Utilities

### Add a Dependency

```bash
uv add package-name
```

### Database Initialization

Tables are automatically created at startup via:
```python
Base.metadata.create_all()
```

---

## 📘 API Docs

- **Swagger UI:** http://localhost:8000/docs  
- **ReDoc:** http://localhost:8000/redoc

---

## 🧰 Troubleshooting

**Database Issues:**
- Verify `.env` and connection URL  
- Ensure NeonDB SSL is enabled  
- Restart or check the pooler

**Port Conflicts:**
```bash
lsof -ti:8000 | xargs kill -9
```

**Import Errors:**
- Ensure all `__init__.py` files exist  
- Run from the `backend` directory:
```bash
cd backend
uv run fastapi dev main.py
```

---

## 📦 Dependencies

- `fastapi[standard]`
- `sqlalchemy`
- `psycopg2-binary`
- `pydantic-settings`
- `python-dotenv`

---

## 🚀 Deployment Options

Supports deployment on:

- **Render**  
- **Railway**  
- **Heroku**  
- **AWS (EC2/Lambda + RDS)**  
- **Google Cloud Run**

### Production Environment Variables

```
DATABASE_URL=your-production-db-url
PORT=8000
ENVIRONMENT=production
```
````
