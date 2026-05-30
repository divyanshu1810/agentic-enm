## Stack Summary

This backend is a Library Management System built with:

- Node.js 20
- TypeScript with `strict: true`
- Express 4.x
- MongoDB with Mongoose 8.x
- JWT authentication with access and refresh tokens
- Zod validation for request input
- Vitest and Supertest for tests

## NPM Scripts

- `npm run dev`: start the TypeScript development server with hot reload.
- `npm run build`: compile TypeScript into distributable JavaScript.
- `npm run test`: run the Vitest test suite.
- `npm run lint`: run the configured linter across the project.
- `npm run format`: format project files with the configured formatter.

## Project Layout

- `src/config`: environment, database, app-level configuration.
- `src/middlewares`: Express middleware for auth, validation, errors, rate limiting, and request shaping.
- `src/modules`: domain modules such as auth, users, books, members, and lending.
- `src/utils`: shared helpers such as `ApiError`, `ApiResponse`, `asyncHandler`, pagination, and token utilities.
- `src/types`: global TypeScript declarations and Express request augmentation.

## Module Structure

Each module is organized as `routes -> controller -> service -> model + schema`.

- `*.routes.ts`: defines HTTP paths, middleware, validation, and controller binding.
- `*.controller.ts`: extracts request data, calls exactly one service function, and returns `ApiResponse`.
- `*.service.ts`: owns business logic, authorization checks beyond role gates, and database access.
- `*.model.ts`: defines Mongoose interfaces, schemas, hooks, indexes, and model exports.
- `*.schema.ts`: defines Zod validation schemas and inferred request types.

## Response Envelope

All successful responses must use `ApiResponse` and return this envelope:

```ts
{
  success: true,
  data,
  message,
  meta?
}
```

List endpoints must include pagination metadata in `meta`.

## Roles

- `admin`: full access to users, roles, books, members, lending, reports, and system operations.
- `librarian`: access to books, members, and lending workflows.
- `member`: read access to catalog data and access to their own account, lending records, and profile.

## Hard Rules

- Do not use `try/catch` in controllers; central error middleware handles thrown errors.
- Do not put business logic in controllers.
- Use soft delete only for persistent domain records; set `deletedAt`, never hard delete.
- Never return password hashes, refresh token hashes, reset tokens, or internal auth secrets.
- Do not use `any`.
- Use `async/await`; do not use promise chains or nested callbacks.
- Never hard-code secrets, credentials, connection strings, token expiry values, salts, or CORS origins.
- Read runtime configuration from `env` exported by `src/config/env.ts`.
