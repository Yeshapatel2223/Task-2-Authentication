# Task 2 – User Authentication System

A full-stack User Authentication System built using the MERN stack. This project provides secure user registration, login, JWT-based authentication, and protected dashboard access.

## Features

- User Registration
- User Login
- Password Hashing using bcrypt
- JWT (JSON Web Token) Authentication
- Protected Routes
- User Dashboard
- Logout Functionality
- MongoDB Database Integration
- Responsive User Interface

## Tech Stack

**Frontend**
- React.js
- Vite
- React Router DOM
- CSS

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- bcrypt
- JSON Web Token (JWT)
- dotenv
- CORS

## Project Structure

```text
Task-2-Authentication/
├── client/
│   └── src/
│       ├── components/
│       │   └── ProtectedRoute.jsx
│       ├── pages/
│       │   ├── Dashboard.jsx
│       │   ├── Login.jsx
│       │   └── Register.jsx
│       ├── App.jsx
│       ├── index.css
│       └── main.jsx
├── server/
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── authRoutes.js
│   ├── server.js
│   └── package.json
├── screenshots/
│   ├── dashboard.png
│   ├── login.png
│   └── register.png
└── .gitignore
```

## Installation and Setup

### 1. Clone the Repository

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

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Open the local URL shown by Vite in your browser.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/me` | Get authenticated user details |

## Application Screenshots

### Register Page

![Register Page](screenshots/register.png)

### Login Page

![Login Page](screenshots/login.png)

### Dashboard

![Dashboard](screenshots/dashboard.png)

## Security Features

- Passwords are hashed before storing in MongoDB.
- JWT tokens are used for authentication.
- Protected API routes require a valid token.
- Environment variables are used for sensitive configuration.
- `.env` is excluded from Git using `.gitignore`.

## Author

**Yesha Patel**

GitHub: [Yeshapatel2223](https://github.com/Yeshapatel2223)

## Project

**Internship Task 2 – User Authentication System**

Built as part of a full-stack web development internship project.
