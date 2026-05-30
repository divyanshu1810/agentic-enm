## Layer Contracts

| Layer | Contract |
| --- | --- |
| routes | Wire HTTP method, path, middleware, validation, role guards, and controller only. |
| controller | Use `asyncHandler`, read request data, call one service function, and return `ApiResponse`. |
| service | Own business logic, database access, transactions, domain errors, and authorization checks beyond route roles. |
| model | Define TypeScript document interface, Mongoose schema, hooks, indexes, timestamps, and model export. |
| schema | Define Zod request validation schemas and inferred input types only. |

## Five-File Module Checklist

Every module in `src/modules/<module-name>` must include:

- `<module-name>.routes.ts`
- `<module-name>.controller.ts`
- `<module-name>.service.ts`
- `<module-name>.model.ts`
- `<module-name>.schema.ts`

## Canonical Imports

Use these import paths consistently:

```ts
import { env } from "@/config/env";
import { requireAuth } from "@/middlewares/requireAuth";
import { requireRole } from "@/middlewares/requireRole";
import { validate } from "@/middlewares/validate";
import { ApiError } from "@/utils/ApiError";
import { ApiResponse } from "@/utils/ApiResponse";
import { asyncHandler } from "@/utils/asyncHandler";
import { buildPaginationMeta, getPaginationOptions } from "@/utils/pagination";
```

## Paginated List Service Pattern

```ts
export const getAllBooks = async (query: QueryBookInput) => {
  const { page, limit, skip, sortBy, sortOrder } = getPaginationOptions(query);
  const filter: FilterQuery<IBook> = { deletedAt: null };

  if (query.search) {
    filter.$text = { $search: query.search };
  }

  const [items, total] = await Promise.all([
    BookModel.find(filter)
      .sort({ [sortBy]: sortOrder })
      .skip(skip)
      .limit(limit)
      .select("-__v")
      .lean(),
    BookModel.countDocuments(filter),
  ]);

  return {
    items,
    meta: buildPaginationMeta({ page, limit, total }),
  };
};
```

## Safe Update Service Pattern

```ts
export const updateBook = async (bookId: string, input: UpdateBookInput) => {
  const book = await BookModel.findOne({ _id: bookId, deletedAt: null });

  if (!book) {
    throw new ApiError(404, "Book not found");
  }

  Object.assign(book, input);
  await book.save();

  return book.toObject();
};
```

## Controller Shape

```ts
export const createBook = asyncHandler(async (req, res) => {
  const book = await bookService.createBook(req.body);

  return ApiResponse.success(res, {
    statusCode: 201,
    data: book,
    message: "Book created successfully",
  });
});
```

## Forbidden Patterns

- Direct `process.env` access outside `src/config/env.ts`.
- `console.log` in application code.
- Raw `mongoose.connect` calls outside `src/config/db.ts`.
- Inline Zod schemas inside controllers or routes.
- Hardcoded secrets, role arrays, token expiry values, CORS origins, rate limits, or pagination defaults.
