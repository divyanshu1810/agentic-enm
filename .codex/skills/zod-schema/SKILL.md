---
name: zod-schema
description: Trigger on zod schema, validation, input schema, body schema, add validation, query validation, or request validation work.
---

## Schema File Structure

Each module schema file exports:

- `create<Resource>Schema`
- `update<Resource>Schema`
- `query<Resource>Schema`
- Inferred types for create body, update body, and query input.

Body schemas must use `.strict()`. Update body schemas should derive from create body schemas with `.partial()` when the update fields are the same optional subset.

```ts
export const createBookSchema = z.object({
  body: createBookBodySchema,
});

export const updateBookSchema = z.object({
  params: objectIdParamsSchema,
  body: createBookBodySchema.partial().strict(),
});

export const queryBookSchema = z.object({
  query: paginationQuerySchema.extend({
    search: z.string().trim().max(100).optional(),
  }),
});
```

## Field Rules

- String: `z.string().trim().min(1).max(n)`.
- Email: `z.string().trim().email().toLowerCase()`.
- Password: require minimum length and a regex for uppercase, lowercase, number, and symbol.
- URL: `z.string().trim().url()`.
- ObjectId ref: `z.string().regex(/^[a-f\d]{24}$/i, "Invalid ObjectId")`.
- Enum: `z.enum([...values] as [string, ...string[]])` or a typed helper from a const object.
- Positive number: `z.coerce.number().positive()`.
- Integer count: `z.coerce.number().int().min(0)`.
- Date input: `z.coerce.date()`.
- Boolean query input: `z.coerce.boolean()`.
- Array: `z.array(itemSchema).min(min).max(max)`.

## Password Regex Pattern

Passwords must reject weak input.

```ts
const passwordSchema = z
  .string()
  .min(8)
  .max(128)
  .regex(/[a-z]/, "Password must include a lowercase letter")
  .regex(/[A-Z]/, "Password must include an uppercase letter")
  .regex(/\d/, "Password must include a number")
  .regex(/[^A-Za-z0-9]/, "Password must include a symbol");
```

## Middleware Wiring

The `validate()` middleware receives a Zod schema, calls `schema.parse()` with `{ body, params, query }`, and writes parsed values back to `req`.

If parsing throws `ZodError`, convert it to `ApiError(422, "Validation failed", details)` and let the central error handler format the response. Do not catch validation errors in controllers.

## Body Schema vs Query Schema

- Use body schemas for `POST`, `PUT`, and `PATCH` payloads.
- Use query schemas for list filters, pagination, sorting, search, and report parameters.
- Use params schemas for route IDs and nested resource identifiers.
- Keep cross-field business rules in services unless the rule only validates request shape.
- Keep authorization and ownership checks out of Zod schemas.
