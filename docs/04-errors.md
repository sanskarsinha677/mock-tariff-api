# Error Catalogue — Mock Tariff Retrieval API (v1)

This document defines the standard error response format and error codes for the Tariff Retrieval API.

---

## 1) Error response format (Problem Details)

All non-2xx responses MUST return JSON using a Problem Details style object.

- **Content-Type:** `application/problem+json`
- **HTTP status codes used:** 400, 404, 429 (optional), 500

### 1.1 Required fields
| Field | Type | Required | Description |
|---|---|---:|---|
| `type` | string | Yes | A URI/URN identifying the error category (stable identifier). |
| `title` | string | Yes | Short, human-readable summary of the problem. |
| `status` | integer | Yes | HTTP status code. |
| `detail` | string | Yes | Human-readable explanation of the error. |
| `instance` | string | Yes | The request path (e.g., `/v1/tariffs`) or a URI pointing to the specific occurrence. |

### 1.2 Optional extension fields (recommended)
| Field | Type | Required | Description |
|---|---|---:|---|
| `code` | string | No | Stable, application-specific error code (see section 2). |
| `errors` | array | No | Field-level validation errors (see 1.3). |
| `request_id` | string | No | Correlation ID for tracing; SHOULD match response header `X-Request-Id` if used. |

### 1.3 Field-level validation errors (`errors`)
When returning `400`, the API SHOULD include an `errors` array with items:

| Field | Type | Required | Description |
|---|---|---:|---|
| `field` | string | Yes | The parameter name (e.g., `hs_code`). |
| `message` | string | Yes | What is wrong with the field. |

---

## 2) Error codes (canonical list)

| code | HTTP | type | When it happens |
|---|---:|---|---|
| `MISSING_PARAMETER` | 400 | `urn:mock-tariff-api:error:missing-parameter` | A required query parameter is missing (e.g., `country` or `hs_code`). |
| `INVALID_PARAMETER` | 400 | `urn:mock-tariff-api:error:invalid-parameter` | A query parameter is present but invalid (format/length/value). |
| `NOT_FOUND` | 404 | `urn:mock-tariff-api:error:not-found` | Inputs are valid, but no tariff record exists for the provided combination (and date, if supplied). |
| `RATE_LIMITED` | 429 | `urn:mock-tariff-api:error:rate-limited` | (Optional) Too many requests in a short period. |
| `INTERNAL_ERROR` | 500 | `urn:mock-tariff-api:error:internal` | Unexpected server-side failure. No sensitive details should be returned. |

---

## 3) Validation rules that can trigger `INVALID_PARAMETER` (400)

### 3.1 `hs_code`
- Must be a string of digits only: `^[0-9]+$`
- Length must be **6–10** characters inclusive

### 3.2 `country`
- Must be ISO 3166-1 alpha-2: `^[A-Z]{2}$`

### 3.3 `effective_date` (optional)
- If provided, must match `YYYY-MM-DD`
- If invalid, return `INVALID_PARAMETER`

---

## 4) Single example (template)

> All errors follow the same structure. The values change depending on `code`, `type`, and `detail`.

```json
{
  "type": "urn:mock-tariff-api:error:missing-parameter",
  "title": "Missing required query parameter",
  "status": 400,
  "detail": "Query parameter 'country' is required.",
  "instance": "/v1/tariffs",
  "code": "MISSING_PARAMETER",
  "errors": [
    { "field": "country", "message": "Required query parameter is missing." }
  ],
  "request_id": "b2f1f2e6c0f14b6db4b0d0b1a2f3c4d5"
}