## JWT

- Access tokens expire in 15 minutes and use `env.ACCESS_TOKEN_SECRET`.
- Refresh tokens expire in 7 days and use `env.REFRESH_TOKEN_SECRET`.
- JWT payloads contain only `{ userId, role }`.
- Token verification must validate both signature and expiry.
- Do not use decoded token data from `jwt.decode` for authentication.
- Refresh tokens must rotate on refresh.
- Store refresh tokens only as bcrypt hashes.
- Refresh token records must include an expiry field with a TTL index.

## requireAuth Middleware

- Extract the token from the `Authorization: Bearer <token>` header.
- Verify the JWT with the access token secret.
- Attach the authenticated identity to `req.user`.
- Throw `ApiError(401, "Authentication required")` when the header is missing.
- Throw `ApiError(401, "Invalid or expired token")` when verification fails.
- Do not continue the request after an auth failure.

## requireRole Middleware

- `requireRole(roles[])` must run after `requireAuth`.
- Read the authenticated role from `req.user`.
- Throw `ApiError(403, "Forbidden")` if the role is not allowed.
- Use route-level roles for broad access control and service-level checks for ownership or resource-specific rules.

## Passwords

- Hash passwords with bcrypt.
- Salt rounds must come from `env.BCRYPT_SALT_ROUNDS`.
- Never return password hashes from any model, service, controller, or response serializer.
- Never log passwords.
- Invalidate all active refresh tokens when a password changes.
- Password comparison must use bcrypt compare, not direct string comparison.

## Rate Limiting

- Apply a global limit of 100 requests per 15 minutes.
- Apply a stricter limit of 10 requests per 15 minutes on `/auth/login` and `/auth/register`.
- Rate limit responses use HTTP 429.
- Rate limit values should come from configuration, not inline route constants.

## HTTP Security

- Enable `helmet()` in `app.ts`.
- Configure CORS from `env.CORS_ORIGIN`.
- Apply MongoDB query sanitization to `req.body`.
- Do not accept client-supplied MongoDB operators in request bodies.
- Do not expose framework fingerprints or stack traces in production responses.

## Cookies

Refresh token cookies must use:

```ts
{
  httpOnly: true,
  secure: env.NODE_ENV === "production",
  sameSite: "strict",
  maxAge: 7 * 24 * 60 * 60 * 1000
}
```

## Error Exposure

- The central error handler checks `env.NODE_ENV`.
- Production responses must not include stack traces.
- Development responses may include stack traces for debugging.
- Auth failures should use stable messages that do not reveal whether a user, email, token, or password was the failing component.
