# Employee Import History Endpoints

This API allows you to track and manage previously imported employee data. All requests are validated using Zod schemas and protected with JWT-based authentication using HTTP-only cookies. Asynchronous errors are handled with `asyncUtilWrap`.

---

### GET import/employees/history
 
To view the full import history, send a `GET` request to `/v1/import/employees/history`. Example response:
```
[
  {
    "id": "68b7ffb73fb362397e6c37f0",
    "date": "2025-09-03T12:00:00Z" 
  },
  {
    "id": "68b7ffb73fb362397e6c45s1",
    "date": "2025-09-02T15:00:00Z" 
  }
]
```
---
### POST import/employees/history/imported

To view only successfully imported records with paging, send a `GET` request to `/v1/import/employees/history/imported`. 
```
{
  "id": "68b7ffb73fb362397e6c37f0";
  "page": 1;
  "pageSize": 5;
}
```
Example response:
```
{
  "page": 1,
  "pageSize": 5,
  "totalEmployees": 12,
  "totalPages": 3,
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
  }]
}
```
---
### POST import/employees/history/existing

To view skipped records (already existing), use `/v1/import/employees/history/existing`. 
```
{
  "id": "68b7ffb73fb362397e6c37f0";
  "page": 1;
  "pageSize": 5;
}
```
Example response:
```
{
  "page": 1,
  "pageSize": 5,
  "totalEmployees": 12,
  "totalPages": 3,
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
  }]
}
``` 
---
### POST import/employees/history/error

To view failed records, use `/v1/import/employees/history/error`. 
```
{
  "id": "68b7ffb73fb362397e6c37f0";
  "page": 1;
  "pageSize": 5;
}
```
Example response:
```
{
  "page": 1,
  "pageSize": 5,
  "totalEmployees": 12,
  "totalPages": 3, 
  "employees": [{"_id": "68b7ffb83fb362397e6c3829",
                 "employee": "Jackson,Peter,1944-12-08,1999-10-02,,,",
                 "error": [
                    "Date of birth must be after Jan 1, 1950",
                    "Hire date must be after Jan 1, 2000"
               ],
               "importEmployeesId": "68b7ffb73fb362397e6c37f0"}] 
}
``` 
---
### DELETE import/employees/history/:id

To delete a specific import batch, send a `DELETE` request to `/v1/import/employees/history/:id`, replacing `:id` with the import history id. Example response:
```
{
  "message": "Import history deleted"
}
```
---
**Middleware and Security:**  
- `asyncUtilWrap` handles async errors.  
- `validateAccessToken` checks the HTTP-only `accessToken` cookie.  

**Workflow:**  
1. View full import history with `GET /v1/import/employees/history`.  
2. Check subsets of history using `/imported`, `/existing`, or `/error` endpoints.  
3. Delete import batches with `DELETE /v1/import/employees/history/:id` as needed.  

All responses are JSON arrays or objects with consistent structure for tracking import operations.

---
### Code

The code for import employee history routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api-node-js/blob/main/src/routes/importEmployeeHistory.routes.ts)

