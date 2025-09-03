# Employee Import Endpoints

This API endpoint allows you to import employees from CSV or Excel files. Requests are validated using Zod schemas. File uploads are handled via `multerMiddleware`, and asynchronous errors are managed with `asyncUtilWrap`. Protected routes require JWT-based authentication stored in HTTP-only cookies.

---

### POST import/employees

To import employees, send a `POST` request to `/v1/import/employees` with multipart/form-data containing a `file` field:

- Field name: `file`
- Accepted formats: CSV, Excel

The server validates the file data and starts the import process. Example response:
```
{ 
  "id": "68b7ffb73fb362397e6c37f0", 
  "date": "2025-09-03T08:43:35.937+00:00", 
  "importedEmployeesCount": 10, 
  "importEmployeesExistingCount": 2,       
  "importEmployeesErrorsCount": 8 
}
```
---
**Middleware and Security:**  
- `asyncUtilWrap` handles async errors.  
- `validateAccessToken` ensures the HTTP-only `accessToken` cookie is valid.  
- `multerMiddleware` handles file uploads.  

**Workflow:**  
1. Upload an employee file using `POST /v1/import/employees`.  
2. Server parses and validates the file, storing valid entries in the database.  
3. An ID is returned to track the import in history, along with a summary count of the import .  
 
---
### Code

The code for import employee routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api-node-js/blob/main/src/routes/importEmployee.routes.ts)
