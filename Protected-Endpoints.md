# 🛡️ Protected & Admin Endpoints

The following routes are locked and require a valid JSON Web Token (JWT) to be passed in the headers.

**Required Header:**
```http
Authorization: Bearer <your_access_token>
```

---

## 1. User Profile

Retrieves the profile data of the currently authenticated user. The API determines which user to return by reading the ID hidden cryptographically inside the JWT.

* **URL:** `/api/v1/profile`
* **Method:** `GET`
* **Minimum Role:** `user`

### Responses
**Success (200 OK):**
```json
{
  "status": "success",
  "message": "You accessed a protected route!",
  "user": {
    "id": 1,
    "email": "developer@example.com",
    "role": "user"
  }
}
```

**Error (401 Unauthorized) - Missing or Expired Token:**
```json
{
  "msg": "Missing Authorization Header"
}
```

---

## 2. Administration (Admin Only)

These routes use Role-Based Access Control (RBAC). Even if a user provides a valid JWT, the API will verify their `role` in the database. If they are not an `admin`, they will be rejected.

### View Admin Dashboard

A simple test route to verify admin privileges.

* **URL:** `/api/v1/admin/dashboard`
* **Method:** `GET`
* **Minimum Role:** `admin`

### Responses
**Success (200 OK):**
```json
{
  "status": "success",
  "message": "Welcome to the Admin Dashboard!",
  "secret_data": "Here is data only admins can see."
}
```

**Error (403 Forbidden) - Valid Token, but not an Admin:**
```json
{
  "error": "Forbidden",
  "message": "Admin privileges are required to access this endpoint."
}
```

---

## 3. Paginated Data

When returning lists of database items (like a list of users), the API uses **Pagination** to ensure the server and frontend are not overwhelmed by massive data payloads.

### List All Users

Returns a chunked list of all registered users alongside pagination metadata.

* **URL:** `/api/v1/users`
* **Method:** `GET`
* **Minimum Role:** `admin`

### Query Parameters
You can control the pagination by appending query strings to the URL (e.g., `/api/v1/users?page=2&per_page=5`).
* `page` (integer, optional): The page number to fetch. Defaults to `1`.
* `per_page` (integer, optional): The number of records to return per page. Defaults to `10`.

### Responses
**Success (200 OK):**
```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "email": "admin@example.com",
      "role": "admin"
    },
    {
      "id": 2,
      "email": "user2@example.com",
      "role": "user"
    }
  ],
  "meta": {
    "current_page": 1,
    "per_page": 2,
    "total_pages": 5,
    "total_items": 10,
    "has_next": true,
    "has_prev": false
  }
}
```
*Note: The frontend should use the `meta` object to build "Next" and "Previous" page buttons.*
