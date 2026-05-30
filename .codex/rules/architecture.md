## Layered Architecture

The backend uses a strict `routes -> controller -> service -> model + schema` architecture. Each layer has one job and must not absorb responsibilities from another layer.

## Routes

- Routes only wire HTTP method, URL path, middleware, validation, role authorization, and controller functions.
- Routes must not contain business logic, database queries, request transformation beyond middleware wiring, or inline validation schemas.
- Protected routes must include `requireAuth` before `requireRole`.
- Validation must run before the controller with `validate(schema)`.

## Controllers

- Controllers must be wrapped with `asyncHandler`.
- Controllers must call exactly one service function.
- Controllers must return responses through `ApiResponse`.
- Controllers must not use `try/catch`.
- Controllers must not contain business logic, Mongoose queries, role logic, password handling, token creation, pagination math, or transaction handling.

## Services

- Services own all business logic and all database access.
- Services must call `.lean()` on read-only Mongoose queries.
- Services must use transactions for multi-collection writes and state transitions that must commit atomically.
- Services must throw `ApiError` for domain errors and authorization failures.
- Services must never throw plain `Error` for expected application errors.
- Services must enforce soft-delete filters with `{ deletedAt: null }`.

## Models

- Use one file per model.
- Define `IFoo extends Document` interfaces beside the schema.
- Use `{ timestamps: true }` on every persistent schema.
- Declare indexes in the schema file.
- Use pre-save hooks for derived fields, password hashing, normalization, and invariant checks.
- Do not define multiple unrelated domain models in one file.

## Schemas

- Use Zod only for request validation.
- Export named schemas as `createXSchema`, `updateXSchema`, and `queryXSchema`.
- Update schemas must derive from create schemas with `.partial()` when the update shape is the same optional subset.
- Body schemas must use `.strict()`.
- Infer request types from schemas with `z.infer`; do not define the same input shape twice.

## Error Handling

- Use `ApiError` with the correct `statusCode` for operational errors.
- The central error middleware catches all thrown errors.
- Do not catch errors in controllers.
- Do not expose stack traces in production.

| Status | Use |
| --- | --- |
| 200 | Successful read or update with a response body. |
| 201 | Successful creation. |
| 204 | Successful deletion or action with no response body. |
| 400 | Malformed identifiers, invalid query syntax, or bad request structure outside Zod. |
| 401 | Missing, invalid, or expired authentication. |
| 403 | Authenticated user lacks the required role or ownership. |
| 404 | Resource does not exist or is soft deleted. |
| 409 | Conflict with existing state, unique constraint, or business invariant. |
| 422 | Zod validation failure or Mongoose validation failure. |
| 429 | Rate limit exceeded. |
| 500 | Unexpected server failure. |

## Pagination

- Every list endpoint accepts `page`, `limit`, `sort`, and `order`.
- Defaults must come from shared pagination utilities or configuration, never hardcoded in controllers.
- List responses must return a `meta` object with `page`, `limit`, `total`, `totalPages`, `hasNextPage`, and `hasPrevPage`.
- Use `countDocuments`, not `find().length`.

## File Naming

- Use kebab-case file names.
- Use `[feature].[layer].ts` naming, such as `book.routes.ts`, `book.controller.ts`, `book.service.ts`, `book.model.ts`, and `book.schema.ts`.
- Interfaces use `IFoo` names such as `IBook`, `IUser`, and `ILendingRecord`.
- Type aliases are used for unions such as `Role`, `BookStatus`, and `LendingStatus`.
