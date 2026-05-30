---
name: api-error
description: Trigger on error handling, ApiError, error response, status code, throw error, error middleware, or central error handling work.
---

## ApiError Class

```ts
export class ApiError extends Error {
  public readonly statusCode: number;
  public readonly details?: unknown;
  public readonly isOperational: boolean;

  constructor(
    statusCode: number,
    message: string,
    details?: unknown,
    isOperational = true
  ) {
    super(message);

    this.statusCode = statusCode;
    this.details = details;
    this.isOperational = isOperational;

    Error.captureStackTrace(this, this.constructor);
  }
}
```

## ApiResponse Class

```ts
import type { Response } from "express";

export interface PaginationMeta {
  page: number;
  limit: number;
  total: number;
  totalPages: number;
  hasNextPage: boolean;
  hasPrevPage: boolean;
}

interface SuccessResponseOptions<T> {
  statusCode?: number;
  data: T;
  message: string;
  meta?: PaginationMeta;
}

interface ErrorResponseOptions {
  statusCode: number;
  message: string;
  details?: unknown;
}

export class ApiResponse {
  static success<T>(
    res: Response,
    { statusCode = 200, data, message, meta }: SuccessResponseOptions<T>
  ): Response {
    return res.status(statusCode).json({
      success: true,
      data,
      message,
      ...(meta ? { meta } : {}),
    });
  }

  static error(
    res: Response,
    { statusCode, message, details }: ErrorResponseOptions
  ): Response {
    return res.status(statusCode).json({
      success: false,
      message,
      ...(details ? { details } : {}),
    });
  }
}
```

## Central Error Handler Responsibilities

- `ApiError`: use its `statusCode`, `message`, and `details`.
- Mongoose `ValidationError`: return `422`.
- Mongoose `CastError`: return `400`.
- MongoDB duplicate key error code `11000`: return `409`.
- JWT invalid signature, malformed token, and expired token errors: return `401`.
- Unknown errors: return `500`.
- Hide stack traces when `env.NODE_ENV === "production"`.
- Preserve stack traces in development responses only.

## Status Code Reference

| Status | Meaning |
| --- | --- |
| 200 | Request succeeded with a response body. |
| 201 | Resource created. |
| 204 | Request succeeded with no response body. |
| 400 | Bad request format, invalid ObjectId, or malformed input outside validation. |
| 401 | Missing, invalid, or expired authentication. |
| 403 | Authenticated user is not allowed to perform the action. |
| 404 | Resource not found or soft deleted. |
| 409 | Duplicate or conflicting state. |
| 422 | Request validation failed. |
| 429 | Rate limit exceeded. |
| 500 | Unexpected server error. |

## Throw Pattern

Services must always throw `ApiError` for expected failures.

```ts
if (!book) {
  throw new ApiError(404, "Book not found");
}

if (existingBook) {
  throw new ApiError(409, "ISBN already exists");
}
```

Never throw plain `Error` for domain errors, validation errors, authorization failures, or missing resources.
