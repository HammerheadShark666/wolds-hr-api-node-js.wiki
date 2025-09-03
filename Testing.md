# Testing

This API uses **Jest** and **Supertest** for automated testing of all endpoints. Authentication is handled via HTTP-only cookies, and Zod schemas validate all requests.

Tests cover: 

* Authentication
* Departments
* Employees
* Import Employees
* Import Employees history
* Users

The test include CRUD operations, search functionality, file uploads, and import history management.

---
### Code

The code for testing can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api-node-js/tree/main/src/__tests__)