# User Management Web Application
**MainCrafts Internship — Python Full Stack Development | Task 1**

---

## Project Overview

A full-stack web application built with **Python (Flask)**, **HTML**, **CSS**, and **SQLite** that allows users to be added, viewed, and deleted through a clean web interface.

---

## Technologies Used

| Layer      | Technology          |
|------------|---------------------|
| Backend    | Python 3.10+ + Flask |
| Frontend   | HTML5, CSS3         |
| Database   | SQLite3             |
| Dev Tools  | VS Code, Browser    |

---

## Project Structure

```
python-fullstack-task1/
│
├── app.py              ← Flask backend (routes, DB logic)
├── database.db         ← SQLite database (auto-created on first run)
├── README.md           ← This file
│
├── templates/
│   └── index.html      ← Jinja2 HTML template (form + table)
│
└── static/
    └── style.css       ← Custom CSS styling
```

---

## Project Flow

```
User visits /
    ↓
Flask renders index.html with all users from SQLite
    ↓
User fills in form → clicks "Add User"
    ↓
POST request sent to Flask (/)
    ↓
Flask inserts data into SQLite database
    ↓
Redirect back to / → updated table is shown
```

---

## Features

- Add new users (Name, Email, Phone, Role)
- View all users in a styled table
- Delete users with confirmation
- Data persists in SQLite database
- Auto-initializes database on first run
- Clean, dark-themed responsive UI

---

## Setup & Run Instructions

### 1. Install Python (3.10+)
Download from: https://www.python.org/downloads/

### 2. Install Flask
```bash
pip install flask
```

### 3. Run the Application
```bash
python app.py
```

### 4. Open in Browser
```
http://127.0.0.1:5000/
```

> The `database.db` file is created automatically the first time you run the app. No manual setup needed!

---

## Database Schema

```sql
CREATE TABLE users (
    id    INTEGER PRIMARY KEY AUTOINCREMENT,
    name  TEXT NOT NULL,
    email TEXT NOT NULL,
    phone TEXT,
    role  TEXT
);
```

---

## API Routes

| Method | Route              | Description          |
|--------|--------------------|----------------------|
| GET    | `/`                | View all users       |
| POST   | `/`                | Add a new user       |
| POST   | `/delete/<id>`     | Delete a user by ID  |

---

## Learning Outcomes

- Understanding of full-stack web architecture
- How Flask routes handle GET and POST requests
- How Jinja2 templates render dynamic data
- How SQLite stores and retrieves data
- How frontend and backend communicate via HTML forms

---

*Built as part of the MainCrafts Python Full Stack Internship — Task 1*
