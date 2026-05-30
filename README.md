# Library Management System Codex Configuration

## Overview

This repository contains Codex configuration, project instructions, rules, skills, and agent definitions for a Library Management System backend.

The target backend stack is:

- Node.js 20
- TypeScript with `strict: true`
- Express 4.x
- MongoDB with Mongoose 8.x
- JWT authentication
- Zod request validation
- Vitest and Supertest tests

This repository currently contains configuration and guidance files only. It does not include application source code.

## File Inventory

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Root project instructions loaded by Codex for all work in the repository. |
| `src/AGENTS.md` | Scoped Codex instructions that apply when working inside `src/`. |
| `.codex/config.toml` | Project-level Codex runtime configuration, MCP server setup, agent registrations, and defaults. |
| `.codex/rules/architecture.md` | Layered architecture rules for routes, controllers, services, models, schemas, errors, pagination, and naming. |
| `.codex/rules/mongodb.md` | Mongoose schema, index, query, transaction, soft-delete, and connection conventions. |
| `.codex/rules/auth.md` | JWT, password, role authorization, rate limiting, HTTP security, cookie, and error exposure rules. |
| `.codex/rules/typescript.md` | TypeScript strictness, interface, union, Mongoose, Express augmentation, Zod inference, and import conventions. |
| `.codex/skills/new-module/SKILL.md` | Skill instructions for generating a complete five-file backend module. |
| `.codex/skills/zod-schema/SKILL.md` | Skill instructions for adding or updating Zod validation schemas. |
| `.codex/skills/write-tests/SKILL.md` | Skill instructions for Vitest and Supertest endpoint test coverage. |
| `.codex/skills/api-error/SKILL.md` | Skill instructions for `ApiError`, `ApiResponse`, and central error handling. |
| `.codex/skills/db-seed/SKILL.md` | Skill instructions for seed scripts, sample data, migrations, reset flows, and index analysis. |
| `.codex/agents/reviewer.toml` | Reviewer agent focused on architecture, TypeScript, security, MongoDB, and test coverage. |
| `.codex/agents/docgen.toml` | Documentation agent focused on JSDoc, README sections, API references, and OpenAPI output. |
| `.codex/agents/dbagent.toml` | Database agent focused on schema changes, indexes, migrations, invariants, and query analysis. |

## How Codex Uses These Files

Codex reads `AGENTS.md` as the global project instruction file. It defines the backend stack, expected folder layout, module shape, response envelope, roles, and non-negotiable implementation rules.

When Codex works inside `src/`, it also uses `src/AGENTS.md`. That file narrows the instructions to source-level implementation details such as layer contracts, canonical imports, reusable service patterns, controller shape, and forbidden patterns.

The `.codex/config.toml` file configures Codex behavior for this project. It sets the model, approval policy, project documentation fallback names, web search mode, runtime limits, a GitHub MCP server, and three specialized agents.

The `.codex/rules` files provide domain-specific guardrails that should be followed during code generation, review, refactoring, and debugging.

The `.codex/skills` files define reusable task workflows. Codex can use them when a request matches the skill description, such as creating a new module, adding Zod validation, writing tests, handling errors, or creating seed data.

The `.codex/agents` files define specialized sub-agents for review, documentation, and database-focused work.

## Architecture Expectations

Generated backend modules should follow this structure:

```text
src/modules/<module-name>/
  <module-name>.routes.ts
  <module-name>.controller.ts
  <module-name>.service.ts
  <module-name>.model.ts
  <module-name>.schema.ts
```

The required flow is:

```text
routes -> controller -> service -> model + schema
```

Controllers must stay thin. They use `asyncHandler`, call one service function, and return `ApiResponse`. Services own business logic and database access. Models define Mongoose documents, schemas, hooks, and indexes. Schema files define Zod validation and inferred input types.

## Response Contract

All successful responses must use the shared response envelope:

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

The configuration assumes three application roles:

| Role | Access |
| --- | --- |
| `admin` | Full system access. |
| `librarian` | Books, members, and lending workflows. |
| `member` | Read access and access to own account, profile, and lending records. |

## Important Rules

- No `try/catch` in controllers.
- No business logic in controllers.
- Soft delete persistent domain records with `deletedAt`.
- Never return passwords, refresh token hashes, or secrets.
- Do not use `any`.
- Use `async/await`.
- Read secrets and runtime values from `env` in `src/config/env.ts`.
- Use `.lean()` on read-only Mongoose queries.
- Use transactions for multi-collection writes.
- Use Zod schemas outside controllers.
- Use Vitest, Supertest, and `mongodb-memory-server` for tests.

## Suggested Codex Workflows

Use the new-module skill when adding a resource:

```text
Create a new books module using the new-module skill.
```

Use the zod-schema skill when adding validation:

```text
Add validation for member search filters using the zod-schema skill.
```

Use the write-tests skill when adding endpoint tests:

```text
Write Supertest coverage for the lending routes using the write-tests skill.
```

Use the api-error skill when creating or revising error handling:

```text
Implement central error handling using the api-error skill.
```

Use the db-seed skill when adding sample data or seed scripts:

```text
Generate seed data for users, books, members, and lending records using the db-seed skill.
```

## Specialized Agents

Use the reviewer agent to inspect code for architectural, security, MongoDB, TypeScript, and test coverage issues.

Use the docgen agent to create JSDoc, README API sections, or OpenAPI 3.0.3 YAML.

Use the dbagent agent to review database schema changes, indexes, migrations, transactions, data invariants, and query plans.

## Validation

The generated TOML files are expected to be valid TOML. Skill files use YAML frontmatter between `---` delimiters. Markdown files use one top-level title followed by `##` section headings.
