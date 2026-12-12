# Disaster Management System: Backend

The REST API for **Disaster Management System (DisasterSafe)**. It handles user registration and login with hashed passwords and JWT authentication, and stores users in MongoDB.

The React frontend is in a separate repo: [Disaster_management_frontend](https://github.com/Al-Amin14/Disaster_management_frontend).

## Features

- User signup with input validation and duplicate email checks
- Passwords hashed with **bcryptjs**
- Login that returns a **JWT** valid for 1 day
- `protect` middleware that guards private routes with a Bearer token
- MongoDB persistence through **Mongoose**
- CORS enabled so the frontend can call the API

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Framework | Express 4 |
| Database | MongoDB + Mongoose |
| Auth | JSON Web Tokens, bcryptjs |
| Config | dotenv |

## Project Structure

```
├── config/
│   └── db.js                 # MongoDB connection helper
├── controllers/
│   └── authController.js     # signup and login logic
├── middleware/
│   └── authMiddleware.js     # JWT "protect" middleware
├── models/
│   └── User.js               # User schema (name, email, password)
├── routes/
│   └── auth.js               # /api/auth routes
├── server.js                 # App entry point
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18+
- A MongoDB database (local or MongoDB Atlas)

### Installation

```bash
git clone https://github.com/Al-Amin14/Disaster_management_backend.git
cd Disaster_management_backend
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

### Run

```bash
npm start
```

The server runs on `http://localhost:5000` by default.

## API Endpoints

Base URL: `/api/auth`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/signup` | No | Register a new user (`name`, `email`, `password`) |
| POST | `/login` | No | Log in and receive a JWT (`email`, `password`) |
| GET | `/profile` | Bearer token | Return the logged-in user's ID |
| GET | `/test` | No | Health check for the auth routes |

### Example: Sign up

```http
POST /api/auth/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "secret123"
}
```

### Example: Access a protected route

```http
GET /api/auth/profile
Authorization: Bearer <your_token>
```

## License

ISC
