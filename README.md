# Task Management API

A production-ready REST API built with **Node.js, Express, MongoDB** featuring authentication, role-based access control, task management, and security best practices.

---

## Features

* User Authentication (Register, Login, Logout, Refresh Token)
* JWT-based Access & Refresh Token System
* Role-Based Access Control (User / Admin)
* Task Management (CRUD)
* Task Assignment & Status Workflow
* Task Statistics
* Admin User Management
* Input Validation using Joi
* Password Hashing using bcrypt
* Rate Limiting to prevent abuse

---

## Tech

* Node.js
* Express.js
* MongoDB + Mongoose
* JWT (jsonwebtoken)
* bcryptjs
* Joi
* express-rate-limit
* dotenv

---

## Security

* Passwords are hashed using **bcrypt**
* Access Tokens (15 min expiry)
* Refresh Tokens (7 days expiry)
* Refresh tokens stored securely in **HTTP-only cookies**
* Rate limiting enabled to prevent brute-force attacks
* Role-based authorization middleware

---

## Rate Limiting

* **100 requests per 15 minutes per IP** (global)
* **20 requests per 15 minutes** for auth routes (login/register)

---

## API Routes

### AUTH ROUTES (`/api/v1/auth`)

| Method | Endpoint  | Description              |
| ------ | --------- | ------------------------ |
| POST   | /register | Register new user        |
| POST   | /login    | Login user               |
| GET    | /me       | Get current user profile |
| POST   | /logout   | Logout user              |
| POST   | /refresh  | Refresh access token     |

---

### TASK ROUTES (`/api/v1/tasks`)

| Method | Endpoint | Description         |
| ------ | -------- | ------------------- |
| GET    | /stats   | Get task statistics |
| POST   | /        | Create a task       |
| GET    | /        | Get all tasks       |
| GET    | /:id     | Get single task     |
| PATCH  | /:id     | Update a task       |
| DELETE | /:id     | Delete a task       |

**Route Definitions:**

---

### ADMIN ROUTES (`/api/v1/users`)

| Method | Endpoint  | Description      |
| ------ | --------- | ---------------- |
| GET    | /         | Get all users    |
| PATCH  | /:id/role | Update user role |
| DELETE | /:id      | Delete user      |

**Route Definitions:**

---

## 📋 Validation

All request bodies are validated using **Joi**:

* Register Validation
* Login Validation
* Create Task Validation
* Update Task Validation

This ensures clean input, prevents malformed data, and improves API reliability.

---

## Authentication Flow

1. User logs in
2. Server returns:

   * Access Token (JWT, 15 mins)
   * Refresh Token (stored in HTTP-only cookie)
3. Access token used in Authorization header
4. When expired, `/auth/refresh` endpoint is used
5. Server rotates refresh token and returns a new access token

---

## 🧑‍💻 Setup Instructions

```bash
# Install dependencies
npm install

# Run server
npm run dev
```

Create a `.env` file:

```env
PORT=4000
MONGO_URI=your_mongodb_uri
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
```

---

## Notes

* All protected routes require `Authorization: Bearer <accessToken>`
* Refresh token is sent automatically via cookies
* Admin-only routes are protected via role middleware

---

## ✨ Author

Aditya Mishra
