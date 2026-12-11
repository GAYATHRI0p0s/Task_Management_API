
# Django CRUD REST API with User Authentication

## Project Description

This project is a RESTful API developed using Django REST Framework. It provides task management functionality with user authentication.

Users can register, log in, and perform CRUD operations on their own tasks. JWT authentication protects the API endpoints.

## Technologies Used

- Python
- Django
- Django REST Framework
- Django REST Framework Simple JWT
- SQLite
- Postman

## Features

- User registration
- User login
- Password hashing using Django's built-in password hasher
- JWT-based authentication
- Create, Read, Update and Delete tasks
- User-specific task access
- Input validation
- Appropriate HTTP status codes

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/GAYATHRI0p0s/Task_Management_API.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Task_Management_API
   ```

3. Install dependencies:

   ```bash
   pip install django djangorestframework djangorestframework-simplejwt
   ```

4. Run migrations:

   ```bash
   python manage.py migrate
   ```

5. Start the development server:

   ```bash
   python manage.py runserver
   ```

The API runs at `http://127.0.0.1:8000/`.

## API Endpoints

### 1. User Registration

**Method:** POST

**Endpoint:** `/api/register/`

**Example Request:**

```json
{
  "username": "testuser",
  "password": "your_password"
}
```

### 2. User Login

**Method:** POST

**Endpoint:** `/api/login/`

**Example Request:**

```json
{
  "username": "testuser",
  "password": "your_password"
}
```

The response provides JWT access and refresh tokens.

### 3. Create Task

**Method:** POST

**Endpoint:** `/api/tasks/`

**Authentication:** Bearer Token

**Example Request:**

```json
{
  "title": "My First Task",
  "description": "Testing Django CRUD API",
  "completed": false
}
```

### 4. Retrieve All Tasks

**Method:** GET

**Endpoint:** `/api/tasks/`

**Authentication:** Bearer Token

### 5. Retrieve a Single Task

**Method:** GET

**Endpoint:** `/api/tasks/<id>/`

**Authentication:** Bearer Token

### 6. Update Task

**Method:** PUT

**Endpoint:** `/api/tasks/<id>/`

**Authentication:** Bearer Token

### 7. Delete Task

**Method:** DELETE

**Endpoint:** `/api/tasks/<id>/`

**Authentication:** Bearer Token

## Authentication

Protected endpoints require a valid JWT access token.

In Postman:

1. Select Authorization.
2. Choose Bearer Token.
3. Provide the access token.

Unauthenticated requests return HTTP 401 Unauthorized.

## HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |

## Testing

The API endpoints were tested using Postman, including:

- CRUD operations
- Authentication
- User isolation
- Input validation
- Nonexistent task handling

## Database

SQLite is used as the development database.

## Author

**Gayathri P.S.**
