# Authentication Endpoints

This API uses JWT-based authentication with **HTTP-only cookies**. When a user logs in, the server generates an access token and a refresh token. The **access token is stored in an HTTP-only cookie** and sent automatically with requests, which prevents JavaScript access and mitigates XSS attacks. The refresh token is also stored in an HTTP-only cookie to allow issuing new access tokens when the previous one expires. All request payloads are validated using Zod schemas. 

### /login

To log in, send a POST request to /v1/login with a JSON body containing your username and password: 

{
  "username": "johndoe",
  "password": "secret123"
}

On successful login, the server sets two HTTP-only cookies in the response:

- `accessToken` → expires in a short duration (e.g., 15 minutes)
- `refreshToken` → expires in a longer duration (e.g., 7 days)

### /logout

To log out, send a POST request to /v1/logout. This will invalidate your refresh token. Example response: 

{
  "message": "Logged out successfully"
}

### /refresh-token

To refresh your access token, use the endpoint /v1/refresh-token and provide your refresh token: 

{
  "refreshToken": "jwt_refresh_token"
}

The response will provide a new access token: 

{
  "accessToken": "new_jwt_access_token"
}

### /authentication/me

To retrieve information about the currently authenticated user, send a GET request to /v1/authentication/me with the Authorization header set to your access token: 

Authorization: Bearer <access_token>

Example response: 

{
  "id": "64b3d2f4...",
  "username": "johndoe",
  "role": "admin"
}

**Authentication Flow using HTTP-only cookies:**

1. Client sends credentials to `/v1/login`.
2. Server validates credentials, sets `accessToken` and `refreshToken` as HTTP-only cookies.
3. Client accesses protected routes; cookies are sent automatically by the browser.
4. When `accessToken` expires, client calls `/v1/refresh-token`; server issues a new `accessToken` cookie using `refreshToken`.
5. To log out, client calls `/v1/logout`; server clears both cookies.

This approach ensures tokens are **secure from JavaScript**, reducing XSS risks, and simplifies client-side logic because tokens are handled automatically by the browser.
