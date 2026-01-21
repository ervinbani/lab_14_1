# User Authentication API

A RESTful API for user registration and authentication built with Node.js, Express, MongoDB, and JWT.

## Technologies

- **Node.js** - JavaScript runtime environment
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling tool
- **bcrypt** - Password hashing library
- **jsonwebtoken (JWT)** - Token-based authentication
- **dotenv** - Environment variable management
- **CORS** - Cross-Origin Resource Sharing support

## Installation

1. Clone the repository
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the root directory:

```env
MONGO_URI=mongodb://localhost:27017/innovate_inc_db
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
PORT=3000
```

4. Make sure MongoDB is running locally or update `MONGO_URI` with your MongoDB Atlas connection string

5. Start the server:

```bash
npm start
```

The server will run on `http://localhost:3000`

## API Endpoints

### Health Check

- **GET** `/`
- Returns a welcome message

### Register User

- **POST** `/api/users/register`
- Creates a new user account with hashed password
- Returns JWT token and user data

### Login User

- **POST** `/api/users/login`
- Authenticates user and returns JWT token

### Get Current User

- **GET** `/api/users/me`
- Protected route - requires JWT token in Authorization header
- Returns current user data

## Test Cases

### 1. User Registration - Success

**Endpoint:** `POST http://localhost:3000/api/users/register`

**Request Body:**

```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123"
}
```

**Expected Response:** Status 201

```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

**Verification:**

- ✅ User is created in database
- ✅ Password is hashed (not stored in plain text)
- ✅ JWT token is returned
- ✅ Password is excluded from response

---

### 2. User Registration - Duplicate Email

**Endpoint:** `POST http://localhost:3000/api/users/register`

**Request Body:**

```json
{
  "username": "newuser",
  "email": "test@example.com",
  "password": "password456"
}
```

**Expected Response:** Status 400

```json
{
  "message": "User with this email or username already exists"
}
```

**Verification:**

- ✅ Duplicate user is not created
- ✅ Appropriate error message is returned

---

### 3. User Registration - Duplicate Username

**Endpoint:** `POST http://localhost:3000/api/users/register`

**Request Body:**

```json
{
  "username": "testuser",
  "email": "newemail@example.com",
  "password": "password456"
}
```

**Expected Response:** Status 400

```json
{
  "message": "User with this email or username already exists"
}
```

**Verification:**

- ✅ Duplicate username is rejected

---

### 4. User Login - Success

**Endpoint:** `POST http://localhost:3000/api/users/login`

**Request Body:**

```json
{
  "email": "test@example.com",
  "password": "password123"
}
```

**Expected Response:** Status 200

```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

**Verification:**

- ✅ Valid credentials are accepted
- ✅ JWT token is returned
- ✅ User data is returned

---

### 5. User Login - Wrong Password

**Endpoint:** `POST http://localhost:3000/api/users/login`

**Request Body:**

```json
{
  "email": "test@example.com",
  "password": "wrongpassword"
}
```

**Expected Response:** Status 400

```json
{
  "message": "Incorrect email or password."
}
```

**Verification:**

- ✅ Invalid password is rejected
- ✅ Generic error message is used (security best practice)

---

### 6. User Login - Non-Existent User

**Endpoint:** `POST http://localhost:3000/api/users/login`

**Request Body:**

```json
{
  "email": "nonexistent@example.com",
  "password": "password123"
}
```

**Expected Response:** Status 400

```json
{
  "message": "Incorrect email or password."
}
```

**Verification:**

- ✅ Non-existent email is rejected
- ✅ Same generic error message is used

---

### 7. Get Current User - With Valid Token

**Endpoint:** `GET http://localhost:3000/api/users/me`

**Headers:**

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Expected Response:** Status 200

```json
{
  "user": {
    "_id": "507f1f77bcf86cd799439011",
    "username": "testuser",
    "email": "test@example.com",
    "createdAt": "2026-01-21T10:00:00.000Z",
    "updatedAt": "2026-01-21T10:00:00.000Z"
  }
}
```

**Verification:**

- ✅ Valid token grants access
- ✅ User data is returned without password

---

### 8. Get Current User - Without Token

**Endpoint:** `GET http://localhost:3000/api/users/me`

**Headers:** None or invalid Authorization header

**Expected Response:** Status 401

```json
{
  "message": "No token provided"
}
```

**Verification:**

- ✅ Protected route requires authentication
- ✅ Missing token is rejected

---

### 9. Get Current User - Invalid Token

**Endpoint:** `GET http://localhost:3000/api/users/me`

**Headers:**

```
Authorization: Bearer invalid_token_here
```

**Expected Response:** Status 401

```json
{
  "message": "Invalid or expired token"
}
```

**Verification:**

- ✅ Invalid token is rejected
- ✅ Appropriate error message is returned

---

## Testing with cURL

### Register

```bash
curl -X POST http://localhost:3000/api/users/register \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"testuser\",\"email\":\"test@example.com\",\"password\":\"password123\"}"
```

### Login

```bash
curl -X POST http://localhost:3000/api/users/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"password\":\"password123\"}"
```

### Get Current User

```bash
curl -X GET http://localhost:3000/api/users/me \
  -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE"
```

## Security Features

- ✅ Passwords are hashed using bcrypt with 10 salt rounds
- ✅ JWT tokens expire after 24 hours
- ✅ Generic error messages for failed login attempts (prevents user enumeration)
- ✅ Password minimum length requirement (8 characters)
- ✅ Email validation using regex pattern
- ✅ Unique constraints on username and email

## Project Structure

```
lab_14.1/
├── config/
│   └── connection.js       # MongoDB connection setup
├── middleware/             # Custom middleware (future use)
├── models/
│   └── User.js            # User model with bcrypt hashing
├── routes/
│   └── userRoutes.js      # User authentication routes
├── .env                   # Environment variables
├── package.json           # Project dependencies
├── server.js              # Express server setup
└── README.md             # Project documentation
```

## Project Reflections

This project involved building a user authentication API and provided practical insight into modern web security and identity management. A key lesson was the importance of password protection, implemented using bcrypt to hash passwords before storing them in the database. Understanding salt rounds and using Mongoose pre-save middleware ensured consistent and secure handling of user credentials.

The project also introduced stateless authentication through JSON Web Tokens (JWT), highlighting their advantages for scalable APIs. Best practices such as token expiration and limiting sensitive payload data were applied. Security-focused API design was reinforced by using generic login error messages to prevent user enumeration attacks.

Working with MongoDB and Mongoose improved understanding of schema design, validation, and data integrity. Proper error handling and consistent HTTP status codes contributed to a clean and reliable API. Overall, this project laid a solid foundation for more advanced authentication features in the future.
