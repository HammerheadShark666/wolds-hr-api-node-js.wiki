# Authentication Endpoints

This API uses JWT-based authentication with **HTTP-only cookies**. When a user logs in, the server generates an access token and a refresh token. The **access token is stored in an HTTP-only cookie** and sent automatically with requests, which prevents JavaScript access and mitigates XSS attacks. The refresh token is also stored in an HTTP-only cookie to allow issuing new access tokens when the previous one expires. All request payloads are validated using Zod schemas. 

---
### POST /login

To log in, send a POST request to /v1/login with a JSON body containing your username and password: 
```
{
  "username": "johndoe",
  "password": "secret123"
}
```
On successful login, the server sets two HTTP-only cookies in the response:

- `accessToken` → expires in a short duration (e.g., 15 minutes)
- `refreshToken` → expires in a longer duration (e.g., 7 days)
---
### POST /logout

To log out, send a POST request to /v1/logout. This will invalidate your refresh token. Example response: 
```
{
  "message": "Logged out successfully"
}
```
---
### POST /refresh-token

If the access token expires, the client can request a new access token by calling `POST /v1/refresh-token`. The server reads the `refreshToken` cookie, validates it, and issues a new `accessToken` cookie. No token needs to be sent in the request body:

- Request: POST `/v1/refresh-token` (cookies sent automatically)
- Response sets a new `accessToken` HTTP-only cookie
---  
### POST /authentication/me

To access protected routes, such as `/v1/authentication/me`, simply make a `GET` request. The browser automatically includes the `accessToken` cookie, so you do not need to manually attach Authorization headers. Example response:

```
{
    message: 'Token is valid',
    user: account,
}
```
---
**Authentication Flow using HTTP-only cookies:**

1. Client sends credentials to `/v1/login`.
2. Server validates credentials, sets `accessToken` and `refreshToken` as HTTP-only cookies.
3. Client accesses protected routes; cookies are sent automatically by the browser.
4. When `accessToken` expires, client calls `/v1/refresh-token`; server issues a new `accessToken` cookie using `refreshToken`.
5. To log out, client calls `/v1/logout`; server clears both cookies.

This approach ensures tokens are **secure from JavaScript**, reducing XSS risks, and simplifies client-side logic because tokens are handled automatically by the browser.

---
### Code

The code for login routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api-node-js/blob/main/src/routes/login.routes.ts)

The code for authenticate routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api-node-js/blob/main/src/routes/authenticate.routes.ts)

The code for refresh token routes can be found at [Github Code](https://github.com/HammerheadShark666/wolds-hr-api-node-js/blob/main/src/routes/refreshToken.routes.ts)


