# Employee Endpoints

This API allows you to manage employees, including creating, retrieving, updating, deleting, and searching employees. All request payloads are validated using Zod schemas, and most endpoints are protected with JWT-based authentication using HTTP-only cookies. The middleware `asyncUtilWrap` handles asynchronous errors centrally, and `multerMiddleware` is used for file uploads such as employee photos.

---
### GET employees/search

To search employees with filters and paging, send a `GET` request to `/v1/employees/search` with a JSON body:

```
{
  "keyword": "jones,
  "departmentId": 68b7ffb73fb362397e6c37f0,
  "page": 1,
  "pageSize": 5
}
```

The response will be:

```
{
  "page": 1;
  "pageSize": 5;
  "totalPages": 3;
  "totalEmployees": 12;
  "employees": [{
    "id": "101",
    "firstName": "John",
    "lastName": "Doe",
    "dateOfBirth": "1999-10-07",
    "hireDate": "2020-11-23",
    "email": "john.doe@example.com",
    "photo: "00043439-5a84-4135-970d-152b2cd82bbe.jpg",
    "phoneNumber: "34534534534",
    "departmentId": "68b7ffb73fb362397e6c37f0"
  }];
  "error": null;
  "success": true;
}
```
---
### POST /employees

To create a new employee, send a `POST` request to `/v1/employees` with a JSON body:

```
{
  "firstName": "Alice",
  "lastName": "Johnson",
  "dateOfBirth": "1999-10-07",
  "hireDate": "2020-11-23",
  "email": "john.doe@example.com",
  "phoneNumber: "34534534534",
  "departmentId": "68b7ffb73fb362397e6c37f0"
}
```

The server responds with the created employee object:

```
{
  "id": string;
  "surname": "Alice",
  "firstName": "Johnson",
  "dateOfBirth": "1999-10-07",
  "hireDate": "2020-11-23",
  "email": "alice.johnson@example.com",
  "phoneNumber": "34534534534",
  "photo: null;
  "departmentId": "68b7ffb73fb362397e6c37f0";
  "department": {"id": "68b7ffb73fb362397e6c37f0", "name": "Marketing"};
}
```
---
### GET employees/:id
 
To retrieve a specific employee by ID, send a `GET` request to `/v1/employees/:id`. Example response:

```
{
  "id": string;
  "surname": "Alice",
  "firstName": "Johnson",
  "dateOfBirth": "1999-10-07",
  "hireDate": "2020-11-23",
  "email": "alice.johnson@example.com",
  "phoneNumber": "34534534534",
  "photo: null;
  "departmentId": "68b7ffb73fb362397e6c37f0";
  "department": {"id": "68b7ffb73fb362397e6c37f0", "name": "Marketing"};
}
```
---
### PUT employees/:id

To update an employee, send a `PUT` request to `/v1/employees/:id` with the updated data:

```
{ 
  "surname": "Alice",
  "firstName": "Johnson",
  "dateOfBirth": "1999-10-07",
  "hireDate": "2020-11-23",
  "email": "alice.johnson@example.com",
  "phoneNumber": "34534534534", 
  "departmentId": "68b7ffb73fb362397e6c37f0"; 
}
```

The server responds with the updated employee object:

```
{
  "id": string;
  "surname": "Alice",
  "firstName": "Johnson",
  "dateOfBirth": "1999-10-07",
  "hireDate": "2020-11-23",
  "email": "alice.johnson@example.com",
  "phoneNumber": "34534534534",
  "photo2: null;
  "departmentId": "68b7ffb73fb362397e6c37f0";
  "department": {"id": "68b7ffb73fb362397e6c37f0", "name": "Marketing"};
}
```
---
### DELETE employees/:id

To delete an employee, send a `DELETE` request to `/v1/employees/:id`. Example response:

```
{
  "message": "Employee deleted - 68b7ffb73fb362397e6c37f0"
}
```
---
### POST employees/photo/upload/:id

To upload a profile photo for an employee, send a `POST` request to `/v1/employees/photo/upload/:id` with multipart/form-data containing a `photo` field. The server responds with:

```
{ 
  "id": "68b7ffb73fb362397e6c37f0", 
  "filename": "00043439-5a84-4135-970d-152b2cd82bbe.jpg"
} 
```
---
**Middleware and Security:**  
- `asyncUtilWrap` handles async errors centrally.  
- `validateAccessToken` ensures the HTTP-only `accessToken` cookie is valid for protected routes.  
- `multerMiddleware` handles file uploads for photo and import endpoints.  
- Endpoints requiring authentication will reject requests without a valid access token cookie.  

**Workflow Overview:**  
1. Search employees with `/v1/employees/search` using query parameters.  
2. Create new employees with `POST /v1/employees`.  
3. Retrieve, update, or delete an employee with `GET`, `PUT`, or `DELETE /v1/employees/:id`.  
4. Upload profile photos using `POST /v1/employees/photo/upload/:id`.  

All responses are JSON objects or arrays representing employees, ensuring consistent structure for frontend consumption and integration with other services.

---
### Code

The code for employee routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api-node-js/blob/main/src/routes/employee.routes.ts)
