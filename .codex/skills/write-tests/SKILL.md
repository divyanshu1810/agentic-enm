---
name: write-tests
description: Trigger on write tests, add tests, test coverage, test endpoint, vitest, supertest, integration tests, or endpoint coverage.
---

## Test Stack

Use Vitest, Supertest, Express app imports, and `mongodb-memory-server`. Do not connect tests to local, staging, or production MongoDB.

## Database Setup Pattern

```ts
import mongoose from "mongoose";
import { MongoMemoryServer } from "mongodb-memory-server";
import { afterAll, afterEach, beforeAll } from "vitest";

let mongoServer: MongoMemoryServer;

beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create();
  await mongoose.connect(mongoServer.getUri());
});

afterEach(async () => {
  const collections = await mongoose.connection.db.collections();

  await Promise.all(
    collections.map((collection) => collection.deleteMany({}))
  );
});

afterAll(async () => {
  await mongoose.disconnect();
  await mongoServer.stop();
});
```

## Auth Helper Pattern

Create a helper that registers a user, logs in, and returns a valid Authorization header.

```ts
export const getAuthHeader = async (role: Role = Roles.MEMBER) => {
  const email = `${role}-${Date.now()}@library.test`;
  const password = "Password1!";

  await request(app).post("/api/v1/auth/register").send({
    name: "Test User",
    email,
    password,
    role,
  });

  const loginResponse = await request(app).post("/api/v1/auth/login").send({
    email,
    password,
  });

  return `Bearer ${loginResponse.body.data.accessToken}`;
};
```

## Endpoint Coverage

For each endpoint, test:

- Happy path with valid authentication and valid input.
- `401` for missing or invalid authentication on protected routes.
- `403` for authenticated users without the required role.
- `422` for invalid body, params, or query input.
- `404` for missing or soft-deleted resources.
- `409` for duplicate keys and business conflicts.

## Describe Naming

Use this format:

```ts
describe("[BOOKS] GET /api/v1/books", () => {
  // tests
});
```

The required pattern is `[MODULE] [METHOD] [PATH]`.

## Assertions

- Check `response.status` before inspecting `response.body`.
- Use `toMatchObject` for response body shape.
- Avoid deep equality on full response objects unless the full shape is the contract.
- Assert that passwords and token hashes are absent.
- Assert pagination `meta` on list endpoints.

## Rules

- Do not test implementation details.
- Do not share mutable state between tests.
- Do not rely on test execution order.
- Do not mock Mongoose.
- Do not use real JWT secrets outside test env configuration.
- Do not skip auth, validation, 404, or 409 coverage for protected write endpoints.
