# 🔐 Authentication (JWT)

Because this API is stateless, it relies on **JSON Web Tokens (JWT)** to securely identify users. 

When a user successfully logs in, the server generates an `access_token` and sends it back to the client. The client (e.g., the React frontend) must save this token and include it in the headers of all future requests to prove their identity.

---

## 1. Register a New User

Creates a new user account in the database. By default, all newly registered users are assigned the standard `user` role.

* **URL:** `/api/v1/auth/register`
* **Method:** `POST`
* **Headers Required:** `Content-Type: application/json`

### Request Body
```json
{
  "email": "developer@example.com",
  "password": "supersecretpassword"
}
```

### Responses
**Success (201 Created):**
```json
{
  "message": "User created successfully",
  "user": {
    "id": 1,
    "email": "developer@example.com",
    "role": "user",
    "created_at": "2026-04-01T15:00:00.000000"
  }
}
```

**Error (409 Conflict) - Email Already Exists:**
```json
{
  "error": "User with that email already exists"
}
```

---

## 2. Log In (Get a Token)

Authenticates a user and generates the JWT `access_token` required for protected routes.

* **URL:** `/api/v1/auth/login`
* **Method:** `POST`
* **Headers Required:** `Content-Type: application/json`

### Request Body
```json
{
  "email": "developer@example.com",
  "password": "supersecretpassword"
}
```

### Responses
**Success (200 OK):**
```json
{
  "message": "Login successful",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVza... (truncated)",
  "user": {
    "id": 1,
    "email": "developer@example.com",
    "role": "user"
  }
}
```

**Error (401 Unauthorized) - Invalid Credentials:**
```json
{
  "error": "Invalid email or password"
}
```

---

## 🎟️ How to Use Your Token

Once you have received your `access_token` from the login route, you must attach it to every request that targets a protected endpoint.

You do this by adding an `Authorization` header formatted like this:
```http
Authorization: Bearer <your_access_token_here>
```

If you fail to include this header, or if the token has expired, the API will reject your request with a `401 Unauthorized` error.
