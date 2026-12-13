# Task 2 – User Authentication System

A full-stack User Authentication System built using the MERN stack. This project provides secure user registration, login, password hashing, JWT authentication, and protected dashboard access.

## Features

- User Registration
- User Login
- Password Hashing using bcryptjs
- JWT Token Authentication
- Authentication Middleware
- Protected `/me` API
- React Protected Routes
- User Dashboard
- Logout Functionality
- MongoDB Database Integration

## Tech Stack

**Frontend**
- React.js
- Vite
- React Router DOM
- CSS
- JavaScript

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- bcryptjs
- JSON Web Token (JWT)
- dotenv
- CORS

## Project Structure

```text
Task-2-Authentication/
│
├── client/
│   └── src/
│       ├── components/
│       │   └── ProtectedRoute.jsx
│       ├── pages/
│       │   ├── Register.jsx
│       │   ├── Login.jsx
│       │   └── Dashboard.jsx
│       ├── App.jsx
│       ├── index.css
│       └── main.jsx
│
├── server/
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── authRoutes.js
│   ├── server.js
│   └── package.json
│
└── .gitignore
```

## Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/Yeshapatel2223/Task-2-Authentication.git
cd Task-2-Authentication
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the server folder:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/task2_auth
JWT_SECRET=your_long_random_secret_key
```

Start backend:

```bash
npm run dev
```

Backend runs at:

`http://localhost:5000`

### 3. Frontend Setup

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Frontend runs at:

`http://localhost:5173`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/me` | Get logged-in user |

The `/me` endpoint requires a valid JWT token in the Authorization header:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

## Security

- Passwords are hashed using bcryptjs.
- JWT tokens are used for authentication.
- Protected routes prevent unauthorized dashboard access.
- Environment variables are stored in `.env`.

## Testing

The following features were tested:

- User registration
- Duplicate email validation
- Password hashing
- User login
- JWT token generation
- Protected API access
- Unauthorized access rejection
- Dashboard access
- Logout functionality

## Author

**YESHA PATEL**

GitHub: https://github.com/Yeshapatel2223

---

*Developed as part of the MERN Stack Internship – Task 2.*
