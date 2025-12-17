# Django REST API with JWT Authentication

A simple and practical **Django REST API** that implements **JWT-based user authentication**.
This project is structured like a **real-world backend service**, not just a demo, and can be extended into any production application.

---

## Overview

This API provides basic user authentication features commonly required in real projects:

* User registration
* Login using JWT (access & refresh tokens)
* Logout by invalidating refresh tokens
* Protected endpoints for authenticated users
* API documentation using Swagger

The goal is to keep things **simple, clean, and maintainable**.

---

## Tech Stack

* Python
* Django
* Django REST Framework
* Simple JWT
* drf-yasg (Swagger / OpenAPI)

---

## Project Structure

```text
django_jwt_auth/
├── accounts/
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   └── permissions.py
├── django_jwt_auth/
│   ├── settings.py
│   └── urls.py
├── manage.py
└── requirements.txt
```

---

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/your-username/django-jwt-api.git
cd django-jwt-api
```

### 2. Create and activate virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run migrations

```bash
python manage.py migrate
```

### 5. Start development server

```bash
python manage.py runserver
```

---

## Authentication Flow

1. User registers using the register endpoint
2. User logs in and receives access & refresh tokens
3. Access token is used for protected APIs
4. On logout, refresh token is blacklisted
5. User must log in again after logout

---

## API Endpoints

### Authentication

| Method | Endpoint                 | Description              |
| ------ | ------------------------ | ------------------------ |
| POST   | `/api/accounts/register/` | Create new user          |
| POST   | `/api/accounts/login/`   | Login and get JWT tokens |
| POST   | `/api/accounts/token/refresh/` | Refresh access token     |
| POST   | `/api/accounts/logout/`  | Logout user              |

### User

| Method | Endpoint                 | Description                    |
| ------ | ------------------------ | ------------------------------ |
| GET    | `/api/accounts/profile/` | Get authenticated user profile |

---

## API Documentation

Swagger and ReDoc are enabled for easier testing and development:

* Swagger UI: `http://127.0.0.1:8000/swagger/`
* ReDoc UI: `http://127.0.0.1:8000/redoc/`

### Using JWT in Swagger

Add the token in the Authorize dialog:

```
Bearer <access_token>
```

---

## Security Notes

* Passwords are securely hashed by Django
* JWT tokens have expiration times
* Refresh tokens are blacklisted on logout
* Protected routes require authentication

---

## Extending This Project

This project can be easily extended with:

* Custom user model
* Email-based login
* Role and permission management
* Rate limiting
* Docker and deployment configuration

---

## License

MIT License
