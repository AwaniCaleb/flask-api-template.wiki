# Welcome to the Flask-React Boilerplate Wiki

Welcome to the official documentation for the **Decoupled Flask + React Boilerplate**. This repository provides a robust foundation for building modern web applications, separating the user interface from the data layer.

## 🏗️ The Architecture

This project strictly follows a decoupled architecture:
1.  **The Backend (`/backend`):** A stateless RESTful API built with Python and Flask. It handles business logic, database interactions (SQLite/PostgreSQL), and security.
2.  **The Frontend (`/frontend`):** A Single Page Application (SPA) built with React and Vite. It handles routing, state management, and the user interface.

These two systems run on completely separate servers and communicate exclusively over HTTP using standard JSON.

---

## 🌍 Base URL

All API requests documented in this Wiki must be prefixed with the base URL. For local development, this is:

> `http://127.0.0.1:5000/api/v1`

As the API evolves, the `v1` versioning ensures that future breaking changes (e.g., `v2`) will not break existing frontend clients.

---

## 📜 Ground Rules for API Communication

To successfully communicate with this API, frontend clients must adhere to the following rules:

### 1. Content-Type
When sending data to the server (e.g., via `POST` or `PUT` requests), you must tell the API that you are sending JSON. Include this header in your requests:
```http
Content-Type: application/json
```

### 2. Statelessness
This API does not use cookies or browser sessions. It has no memory of who you are between requests. Every single request to a protected route must include a valid authentication token.

### 3. Response Format
Whether a request succeeds or fails, the API will *always* attempt to return a JSON object. You will never need to parse HTML error pages. A standard success response looks like this:
```json
{
  "status": "success",
  "message": "Action completed successfully",
  "data": { ... }
}
```

---

## 🧭 Wiki Navigation

Use the sidebar to navigate through the specific technical documentation:
* **Authentication:** How to register, log in, and use JSON Web Tokens (JWT).
* **Public Routes:** Endpoints available to unauthenticated users.
* **Protected Routes:** Endpoints requiring a standard user token.
* **Admin Routes:** Highly restricted endpoints requiring Role-Based Access Control (RBAC).
