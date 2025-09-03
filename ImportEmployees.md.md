# Employee Import

This API endpoint allows you to import employees from CSV or Excel files. Requests are validated using Zod schemas. File uploads are handled via `multerMiddleware`, and asynchronous errors are managed with `asyncUtilWrap`. Protected routes require JWT-based authentication stored in HTTP-only cookies.

To import employees, send a `POST` request to `/v1/import/employees` with multipart/form-data containing a `file` field:

- Field name: `file`
- Accepted formats: CSV, Excel

The server validates the file data and starts the import process. Example response:

{
  "message": "Import started",
  "batchId": "xyz123"
}

**Middleware and Security:**  
- `asyncUtilWrap` handles async errors.  
- `validateAccessToken` ensures the HTTP-only `accessToken` cookie is valid.  
- `multerMiddleware` handles file uploads.  

**Workflow:**  
1. Upload an employee file using `POST /v1/import/employees`.  
2. Server parses and validates the file, storing valid entries in the database.  
3. A batch ID is returned to track the import in history.  

All responses are JSON objects providing the batch ID and status message.
