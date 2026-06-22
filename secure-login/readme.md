# Secure Login System (Flask + SQLite + bcrypt)

A simple secure login web application built with Flask, SQLite, and bcrypt.

## Features

* User Registration
* User Login
* Password Hashing using bcrypt
* SQLite Database Storage
* SQL Injection Protection using Parameterized Queries
* Session Management
* Logout Functionality
* Basic Input Validation

---

## Project Structure

```text
secure-login/
│
├── app.py
├── requirements.txt
│
└── templates/
    ├── register.html
    ├── login.html
    └── dashboard.html
```

---

## Requirements

Create a file named `requirements.txt`:

```txt
Flask
bcrypt
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Application

Start the application:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## Security Measures Implemented

### Password Hashing

Passwords are hashed using bcrypt before being stored in the database.

### SQL Injection Protection

Parameterized SQLite queries are used:

```python
cur.execute(
    "SELECT password FROM users WHERE username=?",
    (username,)
)
```

### Session Management

Authenticated users are stored in Flask sessions.

### Logout

Users can securely end their session using the logout feature.

### Input Validation

Basic validation checks:

* Username must be at least 3 characters.
* Password must be at least 6 characters.

---

## Expected Outcome

This application demonstrates secure authentication practices by:

* Protecting passwords with bcrypt hashing.
* Preventing SQL injection attacks.
* Managing authenticated user sessions.
* Providing login and logout functionality.
* Validating user input before processing.

This project is suitable for learning web authentication fundamentals and basic secure coding practices.
