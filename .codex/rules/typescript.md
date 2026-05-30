## Strictness

- TypeScript must run with `strict: true`.
- Do not use `any`.
- Do not use `@ts-ignore` unless it includes a comment explaining the external typing defect and the reason there is no safer alternative.
- Prefer narrowing, generics, and explicit interfaces over assertions.
- Do not suppress Mongoose or Express typing issues with broad casts.

## Object Shapes

- Use interfaces for object shapes such as `IBook`, `IUser`, `IMember`, and `ILendingRecord`.
- Use type aliases for unions such as `Role`, `Status`, `SortOrder`, and `TokenType`.

## Const Enum Pattern

Use const objects plus `typeof` instead of TypeScript `enum`.

```ts
export const Roles = {
  ADMIN: "admin",
  LIBRARIAN: "librarian",
  MEMBER: "member",
} as const;

export type Role = (typeof Roles)[keyof typeof Roles];
```

## Mongoose Documents

- Mongoose document interfaces must extend `Document`.
- Keep the interface and schema fields synchronized in the same model file.

```ts
export interface IBook extends Document {
  title: string;
  isbn: string;
  totalCopies: number;
  availableCopies: number;
  deletedAt: Date | null;
}
```

## Express Augmentation

Define Express request augmentation in `src/types/express.d.ts`.

```ts
import type { IUser } from "@/modules/user/user.model";

declare global {
  namespace Express {
    interface Request {
      user?: IUser;
    }
  }
}
```

## asyncHandler Signature

```ts
import type { NextFunction, Request, Response } from "express";

type AsyncRouteHandler = (
  req: Request,
  res: Response,
  next: NextFunction
) => Promise<unknown>;

export const asyncHandler =
  (fn: AsyncRouteHandler) =>
  (req: Request, res: Response, next: NextFunction): void => {
    void fn(req, res, next).catch(next);
  };
```

## Zod Inference

- Infer input types from Zod schemas.
- Never define the same request shape twice.

```ts
export type CreateBookInput = z.infer<typeof createBookSchema>["body"];
export type UpdateBookInput = z.infer<typeof updateBookSchema>["body"];
export type QueryBookInput = z.infer<typeof queryBookSchema>["query"];
```

## Import Style

- Use absolute imports through `tsconfig` paths.
- Prefer `@/config`, `@/modules`, `@/middlewares`, `@/utils`, and `@/types`.
- Group imports in this order: Node built-ins, external packages, internal absolute imports, relative imports.
- Do not use default exports from services or models.
- Use named exports for service functions and Mongoose models.

## Forbidden Patterns

- `var`
- Function declarations in modules
- `console.log` in production code
- Magic numbers outside named constants or configuration
- Nested callbacks
- Promise chains where `async/await` is available
- Duplicate request interfaces that mirror Zod schemas
