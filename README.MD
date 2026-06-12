# 💸 Expense Tracker API

A RESTful API built with **FastAPI** and **SQLite** to manage personal expenses. Supports full CRUD operations and expense summarization by category.

---

## 🛠️ Tech Stack

- Python 3.13
- FastAPI
- SQLAlchemy
- SQLite
- Uvicorn
- Pydantic

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/hammadtahir6/expense-tracker-api.git
cd expense-tracker-api
```

### 2. Install dependencies
```bash
python -m pip install fastapi uvicorn sqlalchemy
```

### 3. Run the server
```bash
python -m uvicorn main:app --reload
```

### 4. Open API docs
http://127.0.0.1:8000/docs

---

## 📌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/expenses` | Create a new expense |
| GET | `/expenses` | Get all expenses |
| GET | `/expenses/{id}` | Get a single expense |
| PUT | `/expenses/{id}` | Update an expense |
| DELETE | `/expenses/{id}` | Delete an expense |
| GET | `/expenses/summary/all` | Get total spent & breakdown by category |

---

## 📥 Example Request

```json
POST /expenses
{
  "title": "Lunch",
  "amount": 250.00,
  "category": "Food",
  "description": "Biryani from canteen"
}
```

## 📤 Example Response

```json
{
  "id": 1,
  "title": "Lunch",
  "amount": 250.0,
  "category": "Food",
  "description": "Biryani from canteen",
  "date": "2026-06-12T09:25:40"
}
```

---

## 📁 Project Structure
expense-tracker-api/

├── main.py        # API routes

├── database.py    # Database connection

├── models.py      # Database table structure

├── schemas.py     # Request/response shapes

└── README.md

---

## 👨‍💻 Author

**Hammad Tahir** — [GitHub](https://github.com/hammadtahir6) · [LinkedIn](https://www.linkedin.com/in/hammad-tahir-69a77b25b/)