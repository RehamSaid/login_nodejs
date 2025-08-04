# Login System with Node.js and MySQL

This is a simple login system that uses Node.js for the backend, MySQL for the database, and a simple HTML/CSS/JS frontend.

## Features

- User registration
- User login with JWT authentication
- Protected routes
- MySQL database integration

## Prerequisites

- Node.js installed
- MySQL server installed and running

## Setup

1. Create a MySQL database named `login_system`:

```sql
CREATE DATABASE login_system;
```

2. Install dependencies:

```bash
npm install
```

3. Configure the database connection in `server.js` (update username and password if needed):

```javascript
const db = mysql.createConnection({
  host: 'localhost',
  user: 'root', // Replace with your MySQL username
  password: '', // Replace with your MySQL password
  database: 'login_system'
});
```

4. Start the server:

```bash
npm start
```

5. Open `index.html` in your browser or serve it using a simple HTTP server.

## How It Works

1. The frontend (`index.html`) provides forms for user registration and login.
2. The backend (`server.js`) handles API requests for registration and login.
3. User passwords are hashed using bcrypt before storing in the database.
4. Upon successful login, a JWT token is generated and returned to the client.
5. Protected routes require a valid JWT token for access.

## API Endpoints

- `POST /register` - Register a new user
- `POST /login` - Login and receive a JWT token
- `GET /protected` - Example of a protected route (requires authentication)