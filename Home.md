# API Documentation

## Overview
This project is an **Express.js REST API** built with:
- **MongoDB Atlas** (via Mongoose) for data persistence.
- **Zod** for request validation.
- **JWT (jsonwebtoken)** for authentication and authorization.
- **Multer** for file uploads.
- **Jest** for testing.

The API provides:
- Authentication (login, logout, refresh, current user)
- Employee & Department management
- User administration
- Import/export features

---

## Tech Stack
- **Express.js** – Web framework
- **Mongoose** – ODM for MongoDB
- **Zod** – Validation
- **jsonwebtoken** – Access & refresh token management
- **Multer** – File upload handling
- **Jest** – Testing

---

## Middleware
- **asyncUtilWrap** → Wraps async route handlers for error handling
- **validateAccessToken** → Verifies JWT access token
- **anonymous** → Allows anonymous access to specific routes
- **multerMiddleware** → Handles file uploads

---

## Endpoints
- [Authentication](Authentication.md)
- [Departments](Departments.md)
- [Employees](Employees.md)
- [Import Employees](ImportEmployees.md)
- [Import Employees History](ImportEmployeesHistory.md)
- [Users](Users.md)
- [Testing](Testing.md)
