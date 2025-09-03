# Employee Import History

This API allows you to track and manage previously imported employee data. All requests are validated using Zod schemas and protected with JWT-based authentication using HTTP-only cookies. Asynchronous errors are handled with `asyncUtilWrap`.

To view the full import history, send a `GET` request to `/v1/import/employees/history`. Example response:
```
[
  {
    "id": "xyz123",
    "createdAt": "2025-09-03T12:00:00Z",
    "totalRecords": 50,
    "imported": 45,
    "existing": 3,
    "errors": 2
  },
  {
    "id": "abc456",
    "createdAt": "2025-09-02T15:00:00Z",
    "totalRecords": 30,
    "imported": 28,
    "existing": 1,
    "errors": 1
  }
]
```
To view only successfully imported records, send a `GET` request to `/v1/import/employees/history/imported`. To view skipped records (already existing), use `/v1/import/employees/history/existing`. To view failed records, use `/v1/import/employees/history/error`. Each endpoint returns an array of employee objects or error details.

To delete a specific import batch, send a `DELETE` request to `/v1/import/employees/history/:id`, replacing `:id` with the batch ID. Example response:
```
{
  "message": "Import history deleted"
}
```

**Middleware and Security:**  
- `asyncUtilWrap` handles async errors.  
- `validateAccessToken` checks the HTTP-only `accessToken` cookie.  

**Workflow:**  
1. View full import history with `GET /v1/import/employees/history`.  
2. Check subsets of history using `/imported`, `/existing`, or `/error` endpoints.  
3. Delete import batches with `DELETE /v1/import/employees/history/:id` as needed.  

All responses are JSON arrays or objects with consistent structure for tracking import operations.
