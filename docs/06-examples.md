# API Examples — Mock Tariff Retrieval API (v1)

This document provides ready-to-run request examples for the mock tariff retrieval endpoint and shows typical responses.

**Endpoint:** `GET /v1/tariffs`  
**Query params:** `hs_code` (required), `country` (required), `effective_date` (optional)

---

## 1) Success (200)

### Request
```bash
curl "http://localhost:4010/v1/tariffs?hs_code=847130&country=DE&effective_date=2024-01-01"
Example Response (200)
JSON

{
  "hs_code": "847130",
  "country": "DE",
  "effective_date_used": "2024-01-01",
  "tariff": {
    "rate_type": "ad_valorem",
    "rate": 0,
    "unit": "%"
  },
  "source": "mock-dataset",
  "last_updated": "2026-02-11T00:00:00Z",
  "notes": "Illustrative only."
}
2) Missing required parameter country (400)
Request
Bash

curl "http://localhost:4010/v1/tariffs?hs_code=847130"
Example Response (400)
JSON

{
  "type": "urn:mock-tariff-api:error:missing-parameter",
  "title": "Missing required query parameter",
  "status": 400,
  "detail": "Query parameter 'country' is required.",
  "instance": "/v1/tariffs",
  "code": "MISSING_PARAMETER",
  "errors": [
    {
      "field": "country",
      "message": "Required query parameter is missing."
    }
  ],
  "request_id": "example-request-id"
}
3) Invalid hs_code (400)
Request (non-numeric)
Bash

curl "http://localhost:4010/v1/tariffs?hs_code=84A130&country=DE"
Example Response (400)
JSON

{
  "type": "urn:mock-tariff-api:error:invalid-parameter",
  "title": "Invalid query parameter",
  "status": 400,
  "detail": "Query parameter 'hs_code' must be 6–10 digits.",
  "instance": "/v1/tariffs",
  "code": "INVALID_PARAMETER",
  "errors": [
    {
      "field": "hs_code",
      "message": "Must be a numeric string with length 6–10."
    }
  ],
  "request_id": "example-request-id"
}
4) Not found (404)
Request
Bash

curl "http://localhost:4010/v1/tariffs?hs_code=999999&country=DE"
Example Response (404)
JSON

{
  "type": "urn:mock-tariff-api:error:not-found",
  "title": "Tariff not found",
  "status": 404,
  "detail": "No tariff data found for hs_code=999999 and country=DE.",
  "instance": "/v1/tariffs",
  "code": "NOT_FOUND",
  "request_id": "example-request-id"
}
5) Server error (500)
In a mock/demo environment, a 500 can be simulated by forcing an internal error in the implementation.
This example shows the expected structure.

Example Response (500)
JSON

{
  "type": "urn:mock-tariff-api:error:internal",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred.",
  "instance": "/v1/tariffs",
  "code": "INTERNAL_ERROR",
  "request_id": "example-request-id"
}
text


---

### After saving, commit the update
```bash
cd ~/mock-tariff-api
git add docs/06-examples.md
git commit -m "Expand API usage examples"