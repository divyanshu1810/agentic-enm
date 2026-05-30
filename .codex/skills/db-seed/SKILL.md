---
name: db-seed
description: Trigger on seed, sample data, populate db, fixtures, migration, reset database, database bootstrap, or index analysis.
---

## Seed Script Structure

Seed scripts live in `scripts/seed.ts` and must use application configuration helpers.

```ts
import { connectDB, disconnectDB } from "@/config/db";
import { env } from "@/config/env";
import { BookModel } from "@/modules/book/book.model";
import { LendingModel } from "@/modules/lending/lending.model";
import { MemberModel } from "@/modules/member/member.model";
import { UserModel } from "@/modules/user/user.model";

const seed = async (): Promise<void> => {
  await connectDB();

  if (env.NODE_ENV === "production") {
    throw new Error("Seed scripts must not run in production");
  }

  await Promise.all([
    LendingModel.deleteMany({}),
    MemberModel.deleteMany({}),
    BookModel.deleteMany({}),
    UserModel.deleteMany({}),
  ]);

  const admin = await UserModel.create({
    name: "System Admin",
    email: "admin@library.test",
    password: "Password1!",
    role: "admin",
  });

  const librarian = await UserModel.create({
    name: "Library Staff",
    email: "librarian@library.test",
    password: "Password1!",
    role: "librarian",
  });

  const memberUser = await UserModel.create({
    name: "Maya Reader",
    email: "member@library.test",
    password: "Password1!",
    role: "member",
  });

  const member = await MemberModel.create({
    userId: memberUser._id,
    membershipId: "LIB-2026-0001",
    currentBooksCount: 0,
    fineBalance: 0,
  });

  await createBooksAndLendingRecords({ admin, librarian, member });
};

seed()
  .then(async () => {
    await disconnectDB();
  })
  .catch(async (error) => {
    console.error(error);
    await disconnectDB();
    process.exit(1);
  });
```

## Seed Data Rules

- Create one user for each role: `admin`, `librarian`, and `member`.
- Use realistic names, emails, phone numbers, categories, authors, and addresses.
- Create the admin user first.
- Seed in dependency order: users, members, books, lending records, derived counters.
- Create at least 25 books so pagination can be tested.
- Create 3 lending records:
  - One active lending record.
  - One returned lending record.
  - One overdue lending record.
- Membership IDs use the format `LIB-YYYY-NNNN`.
- Ensure seeded `availableCopies` and `totalCopies` satisfy domain invariants.

## NPM Script

Add this script when seed support is requested:

```json
{
  "scripts": {
    "seed": "ts-node -r tsconfig-paths/register scripts/seed.ts"
  }
}
```

## Index Analysis Helper Pattern

Index analysis scripts should explain query plans for common filters and sorts.

```ts
import { connectDB, disconnectDB } from "@/config/db";
import { BookModel } from "@/modules/book/book.model";

const analyzeIndexes = async (): Promise<void> => {
  await connectDB();

  const plan = await BookModel.find({
    deletedAt: null,
    category: "Software Engineering",
  })
    .sort({ title: 1 })
    .explain("executionStats");

  console.dir(plan.queryPlanner.winningPlan, { depth: null });
  console.dir(plan.executionStats, { depth: null });

  await disconnectDB();
};

void analyzeIndexes();
```

Use index analysis before adding compound indexes to confirm that the query planner uses the intended index.
