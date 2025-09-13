# Lab Authentication API

## Description
This project demonstrates a secure authentication system developed with Express.js, MySQL, and JWT. It provides endpoints for signup, login, logout, and accessing a protected profile. Security practices such as password hashing and token verification are applied, with all endpoints tested via Postman.

## Author
EJ Villaflor

## Tech Stack
- Express.js
- MySQL
- JWT
- Bcrypt
- Postman

## Features
- Signup with hashed passwords
- Login with JWT generation
- Logout endpoint
- Profile access restricted by authentication middleware

## Installation
1. Install required packages:
npm init -y
npm install express mysql2 jsonwebtoken bcrypt dotenv
2. Create a MySQL database with a users table.
3. Add DB credentials and JWT secret inside a .env file.

## Usage
- POST /auth/signup → Create a new account
- POST /auth/login → Authenticate and get JWT
- POST /auth/logout → End session (token removed client-side)
- GET /profile → Access protected user profile with valid token