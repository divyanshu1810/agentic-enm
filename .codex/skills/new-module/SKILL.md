---
name: new-module
description: Trigger on scaffold, new module, create resource, add endpoint, generate module, or building a complete module for the Library Management System backend.
---

## Purpose

Use this skill to generate a complete five-file module in `src/modules/<module-name>` for the Library Management System backend.

## Required Output

Generate all five files fully in one shot:

- `<module>.model.ts`
- `<module>.schema.ts`
- `<module>.service.ts`
- `<module>.controller.ts`
- `<module>.routes.ts`

Do not generate a partial module. Do not leave placeholder comments, empty functions, skipped handlers, or follow-up instructions inside the files.

## model.ts Requirements

- Export an `I<Resource> extends Document` interface.
- Define the Mongoose schema with `{ timestamps: true }`.
- Include `deletedAt: { type: Date, default: null }` for soft-deletable resources.
- Use required validators, `trim`, `lowercase` for emails, `min`, `max`, `maxLength`, and enum values where applicable.
- Declare indexes in the schema file for filtered fields, ObjectId refs, text search, and compound query patterns.
- Add pre-save hooks for normalization, derived fields, invariant checks, and password hashing when applicable.
- Export the model as a named export.

## schema.ts Requirements

- Export `create<Resource>Schema`, `update<Resource>Schema`, and `query<Resource>Schema`.
- Body schemas must use `.strict()`.
- Update schemas should use `.partial()` when they are optional subsets of create schemas.
- Query schemas must include `page`, `limit`, `sort`, and `order`.
- Validate ObjectId refs with a shared ObjectId regex or reusable validator.
- Export inferred types from the Zod schemas.

## service.ts Requirements

- Export named async functions: `getAll`, `getById`, `create`, `update`, and `remove`.
- `getAll` must be paginated and return `{ items, meta }`.
- `getAll` and `getById` reads must use `.lean()`.
- `getById` must throw `ApiError(404, "<Resource> not found")` when missing or soft deleted.
- `create` must enforce uniqueness and domain invariants before writing.
- `update` must load the document, throw 404 when missing, apply safe fields only, save, and return a sanitized object.
- `remove` must soft delete by setting `deletedAt`, never hard delete.
- Throw `ApiError` for domain errors, conflicts, invalid state transitions, and missing resources.
- Use transactions for multi-collection writes.

## controller.ts Requirements

- Export one `asyncHandler` controller per endpoint.
- Each controller reads request data, calls exactly one service function, and returns `ApiResponse`.
- Use correct HTTP status codes:
  - `200` for reads and updates.
  - `201` for creates.
  - `204` for soft delete responses with no body.
  - `400`, `401`, `403`, `404`, `409`, and `422` through thrown errors and central middleware.
- Do not use `try/catch`.
- Do not query Mongoose models.
- Do not include business logic.

## routes.ts Requirements

- Create an Express `Router`.
- Wire `requireAuth` and `requireRole([...])` inline on protected routes.
- Run `validate(schema)` before the controller.
- Keep routes ordered from collection paths to `/:id` paths.
- Export the router as a named export.
- Do not define inline Zod schemas in the route file.

## app.ts Registration

After generating the module, register the router in `app.ts` with a versioned API path such as `/api/v1/<module-name>`. Import the named router from the module routes file and keep route registration grouped with other module routers.

## Access Control Defaults

- `admin` can access all module operations.
- `librarian` can manage books, members, and lending.
- `member` can read catalog data and access only their own records.
- Enforce broad role gates in routes and ownership rules in services.
