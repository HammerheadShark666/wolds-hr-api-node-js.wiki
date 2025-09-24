# API Documentation

## Overview
This project is an **Express.js REST API** built with:
- **MongoDB Atlas** (via Mongoose) for data persistence.
- **Zod** for request validation.
- **JWT (jsonwebtoken)** for authentication and authorization.
- **Multer** for file uploads.
- **Jest** for testing.
- **Azure Storage**
- **Hosted on Azure Web App**
- **Deployed with CI/CD through Github**

The API provides:
- Authentication (login, logout, refresh, current user)
- Employee & Department management
- User administration
- Import employees

---

## Tech Stack
- **Express.js** – Web framework
- **Mongoose** – ODM for MongoDB
- **Zod** – Validation
- **jsonwebtoken** – Access & refresh token management
- **Multer** – File upload handling
- **Jest** – Testing

---
## Database

The database is a MongoDB database, hosted on MongoDb Atlas.

<img width="900" src="https://github.com/user-attachments/assets/94b20eb9-8906-441a-9321-d6ff4b697a5a" />
 
---

## Hosting

The api is hosted on an Azure App Service.

<img width="900" src="https://github.com/user-attachments/assets/81b37838-8ffc-427e-9f92-5f6a4ee14699" />

---

## Storage

Photos are stored in an Azure Storage Container

<img width="900" src="https://github.com/user-attachments/assets/9df40b23-5860-4d08-8376-1232caea16f5" />

---

## Middleware
- **asyncUtilWrap** → Wraps async route handlers for error handling
- **validateAccessToken** → Verifies JWT access token
- **anonymous** → Allows anonymous access to specific routes
- **multerMiddleware** → Handles file uploads

---

## Endpoints
- [Authentication](Authentication)
- [Departments](Departments)
- [Employees](Employees)
- [Import Employees](Import-Employees)
- [Import Employees History](ImportEmployeesHistory)
- [Users](Users)
- [Testing](Testing)
