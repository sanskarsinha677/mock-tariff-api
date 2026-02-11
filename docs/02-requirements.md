# Requirements — Mock Tariff Retrieval REST API (v1)

## 1. Purpose
Provide a contract-first REST API that returns an indicative (mock) **MFN import tariff rate** for a given **HS code** and **destination country**, with realistic validation and standardized error responses.

## 2. Definitions
- **HS code**: Harmonized System commodity code. In v1 the API accepts **6–10 digits** to support both HS (6) and extended national subheadings (up to 10).
- **Destination country**: Importing country, ISO 3166-1 alpha-2 (e.g., `DE`).
- **MFN tariff**: “Most-favoured-nation” baseline duty rate (not preferential).
- **Effective date**: Date at which the tariff rate is considered valid.

## 3. In scope (v1)
- Endpoint: `GET /v1/tariffs`
- Inputs: `hs_code`, `country`, optional `effective_date`
- Outputs: tariff rate details + metadata
- Standardized error model across validation, not-found, and server errors
- Versioning strategy via URI path (`/v1/...`)

## 4. Out of scope (v1)
- Preferential tariffs based on origin country/trade agreements
- Complex customs measures (quotas, anti-dumping, VAT/excise, licensing)
- HS classification from text/product description
- Bulk retrieval / pagination
- Authentication/authorization enforcement beyond documentation (optional extension)

---

## 5. User stories
**US-1 Tariff lookup**
- As an API consumer, I want to retrieve the MFN duty rate for a product HS code when importing into a destination country, so I can estimate landed cost and compliance impact.

**US-2 Time-aware tariff lookup**
- As an API consumer, I want to request the tariff as of a specific effective date, so that I can reproduce historical calculations.

**US-3 Consistent error handling**
- As an API consumer, I want a consistent, machine-readable error response format, so I can implement reliable client-side validation and retries.

**US-4 Traceability**
- As an operator/developer, I want responses to include a request correlation identifier, so I can trace requests in logs and support troubleshooting.

---

## 6. Functional requirements (FR)

### FR-1 Endpoint availability
The API SHALL provide the endpoint:
- `GET /v1/tariffs`

**Priority:** Must

---

### FR-2 Required query parameters
The endpoint SHALL require the following query parameters:
- `hs_code`
- `country`

If a required parameter is missing, the API SHALL return `400 Bad Request`.

**Priority:** Must

---

### FR-3 HS code validation
The API SHALL validate `hs_code` as:
- type: string
- pattern: digits only (`^[0-9]+$`)
- length: **6 to 10** characters inclusive

If validation fails, return `400 Bad Request` with an error that references `hs_code`.

**Priority:** Must

---

### FR-4 Country validation
The API SHALL validate `country` as:
- ISO 3166-1 alpha-2 (two uppercase letters, e.g., `DE`)

If validation fails, return `400 Bad Request` with an error that references `country`.

**Priority:** Must

---

### FR-5 Optional effective_date
The endpoint SHOULD accept:
- `effective_date` in format `YYYY-MM-DD`

If `effective_date` is provided and invalid, return `400 Bad Request` referencing `effective_date`.

If `effective_date` is not provided, the API SHALL use the “current/latest” effective record from the mock dataset.

**Priority:** Should

---

### FR-6 Successful response content
On success (`200 OK`), the response SHALL include at minimum:
- `hs_code` (normalized)
- `country`
- `effective_date_used`
- `tariff` object including:
  - `rate_type`
  - `rate`
  - `unit`
- metadata including:
  - `source`
  - `last_updated`

Optional fields MAY include:
- `notes`
- `legal_basis` (if later added to mock data)

**Priority:** Must

---

### FR-7 Not found handling
If inputs are valid but no tariff record exists for the combination (and effective date, if supplied), the API SHALL return:
- `404 Not Found`

**Priority:** Must

---

### FR-8 Error response format
All error responses (`4xx`, `5xx`) SHALL be returned in a consistent JSON structure using **Problem Details** (RFC 7807) style fields, including at minimum:
- `type`
- `title`
- `status`
- `detail`
- `instance`

The response SHOULD include a stable application-specific `code` and optional field-level error list.

**Priority:** Must

---

### FR-9 Server error handling
Unexpected failures (unhandled exceptions, dependency failures in a real system) SHALL return:
- `500 Internal Server Error`
- Problem Details response body

**Priority:** Must

---

## 7. Acceptance criteria (Given/When/Then)

### AC-1 Success (basic)
**Given** `hs_code=847130` and `country=DE` exist in the dataset  
**When** the client calls `GET /v1/tariffs?hs_code=847130&country=DE`  
**Then** the API returns `200`  
**And** the response body matches the `TariffResponse` schema  
**And** contains `tariff.rate`, `tariff.rate_type`, and `tariff.unit`.

---

### AC-2 Success (effective date)
**Given** a tariff record exists for `hs_code=847130`, `country=DE` on `2024-01-01`  
**When** the client calls `GET /v1/tariffs?hs_code=847130&country=DE&effective_date=2024-01-01`  
**Then** the API returns `200`  
**And** `effective_date_used` equals `2024-01-01` (or the resolved date per dataset rule).

---

### AC-3 Missing country
**Given** `country` is omitted  
**When** the client calls `GET /v1/tariffs?hs_code=847130`  
**Then** the API returns `400`  
**And** the error response uses the Problem Details format  
**And** the error indicates `country` is missing.

---

### AC-4 Invalid HS code format
**Given** `hs_code=84A130` (non-numeric)  
**When** the client calls `GET /v1/tariffs?hs_code=84A130&country=DE`  
**Then** the API returns `400`  
**And** the error indicates `hs_code` is invalid.

---

### AC-5 Invalid HS code length
**Given** `hs_code=12345` (length < 6)  
**When** the client calls `GET /v1/tariffs?hs_code=12345&country=DE`  
**Then** the API returns `400`  
**And** the error indicates `hs_code` length must be 6–10.

---

### AC-6 Not found
**Given** `hs_code` and `country` are valid format but no record exists  
**When** the client calls `GET /v1/tariffs?...`  
**Then** the API returns `404`  
**And** the error response uses the Problem Details format.

---

### AC-7 Server error
**Given** an unexpected server exception occurs  
**When** the client calls `GET /v1/tariffs?...`  
**Then** the API returns `500`  
**And** the error response uses the Problem Details format  
**And** does not leak sensitive internal details.

---

## 8. Non-functional requirements (NFR)
- **NFR-1 Consistency:** Responses SHALL be JSON and follow the documented schemas.
- **NFR-2 Versioning:** All endpoints SHALL be under `/v1/` to allow evolution without breaking clients.
- **NFR-3 Traceability:** The API SHOULD return `X-Request-Id` (generated if not provided by client).
- **NFR-4 Documentation:** OpenAPI spec SHALL include examples for 200/400/404/500.
- **NFR-5 Determinism (mock):** For the same inputs, responses SHOULD be deterministic based on the mock dataset.

---

## 9. Open questions / future v2 candidates
- Add `origin_country` and preferential tariff logic (trade agreements).
- Add multi-measure responses (e.g., specific duty, mixed, quotas).
- Add bulk endpoint and pagination.
- Add authentication, rate limiting, and caching headers as enforceable policies.okay i have cm