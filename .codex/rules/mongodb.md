## Schema Rules

- Every persistent schema uses `{ timestamps: true }`.
- Required business fields must declare `required: true`.
- User-facing strings should use `trim: true`.
- Email fields must use `lowercase: true` and `trim: true`.
- Numeric fields must define `min` and `max` where a domain range exists.
- String fields must define `maxLength` for user-provided content.
- Enum values must be defined as TypeScript `as const` objects and referenced from the schema.
- ObjectId references must include `type: Schema.Types.ObjectId` and `ref`.

## Index Rules

- Declare indexes in the schema file with `schema.index(...)`.
- Always index fields used in filters.
- Always index ObjectId references used for joins, ownership checks, and route lookups.
- Use text indexes for searchable catalog fields such as title, author, ISBN, category, and description.
- Use TTL indexes for expiring token documents.

```ts
refreshTokenSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 });
```

- Use compound indexes for common multi-field filters and sort combinations.
- Put the most selective field first in compound indexes unless the query planner requires a different order.

## Query Patterns

- Use `.lean()` on all read-only queries.
- Exclude sensitive and noisy fields with `.select("-password -__v")`.
- Use `populate` sparingly and only for fields needed by the response contract.
- Avoid populate calls in loops.
- Use aggregation pipelines for statistics and reports.
- Use `countDocuments(filter)`, never `find(filter).length`.
- Always include `{ deletedAt: null }` on reads for soft-deletable models.

## Transaction Boilerplate

```ts
import mongoose from "mongoose";

export const runLibraryTransaction = async () => {
  const session = await mongoose.startSession();

  try {
    session.startTransaction();

    const result = await performTransactionalWork(session);

    await session.commitTransaction();
    return result;
  } catch (error) {
    await session.abortTransaction();
    throw error;
  } finally {
    await session.endSession();
  }
};
```

## Soft Delete

- Soft-deletable models must include `deletedAt: Date | null`.
- New documents must default `deletedAt` to `null`.
- Reads must filter with `{ deletedAt: null }`.
- Remove operations must set `deletedAt` instead of deleting the document.
- Never call `deleteOne`, `deleteMany`, `findByIdAndDelete`, or `findOneAndDelete` on `User`, `Member`, or `Book`.

## Connection

- Database connection code lives in `src/config/db.ts`.
- Export `connectDB` and `disconnectDB` from `src/config/db.ts`.
- `connectDB` reads the MongoDB URI from `env`.
- `connectDB` must log only safe operational messages.
- On connection failure, call `process.exit(1)` after reporting the failure through the configured logger.
- Tests must use `mongodb-memory-server` and must not connect to local, staging, or production MongoDB instances.
