# User Endpoints

This API allows you to manage users, including creating, updating, retrieving, and deleting user accounts. All request payloads are validated using Zod schemas, and protected endpoints require JWT-based authentication using HTTP-only cookies. The middleware `asyncUtilWrap` handles asynchronous errors centrally.

### POST users

To create a new user, send a `POST` request to `/v1/users` with a JSON body containing the username, password, and role:
```
{
  "username": "newuser",
  "password": "securepass",
  "role": "employee"
}
```
The server responds with the created user object:
```
{
  "id": "200",
  "username": "newuser",
  "role": "employee"
}
```

### PUT users

To update an existing user, send a `PUT` request to `/v1/users` with the updated data. Example request:
```
{
  "id": "200",
  "role": "manager"
}
```
The server responds with the updated user object:
```
{
  "id": "200",
  "username": "newuser",
  "role": "manager"
}
```
### GET users/:id

To retrieve a specific user by ID, send a `GET` request to `/v1/users/:id`. Example response:
```
{
  "id": "200",
  "username": "newuser",
  "role": "manager"
}
```
### DELETE users/:id

To delete a user, send a `DELETE` request to `/v1/users/:id`. The server responds with:
```
{
  "message": "User deleted"
}
```
### GET users/username/:username

To find a user by username, send a `GET` request to `/v1/users/username/:username`. Example response:
```
{
  "id": "200",
  "username": "newuser",
  "role": "manager"
}
```

**Middleware and Security:**  
- `asyncUtilWrap` handles asynchronous errors.  
- `validateAccessToken` ensures the HTTP-only `accessToken` cookie is valid for protected routes.  

**Workflow Overview:**  
1. Create new users using `POST /v1/users`.  
2. Update existing users with `PUT /v1/users`.  
3. Retrieve users by ID using `GET /v1/users/:id`.  
4. Delete users using `DELETE /v1/users/:id`.  
5. Lookup users by username with `GET /v1/users/username/:username`.  

All responses are JSON objects representing user accounts, ensuring consistent structure for frontend consumption and system integration.
