# Mock Tariff Retrieval API (Contract-First)

A contract-first mock REST API for retrieving an indicative **MFN import tariff rate** using an **HS code** and a **destination country**.  
This project focuses on API requirements, validation rules, error modeling, JSON Schema, OpenAPI documentation, and versioning strategy.

> Note: This is a learning/demo project. Tariff values are illustrative and not legally binding.

---

## API (v1)

### Endpoint
`GET /v1/tariffs`

### Query parameters
- `hs_code` (required): numeric string, **6–10 digits** (e.g., `847130`)
- `country` (required): ISO 3166-1 alpha-2, **uppercase** (e.g., `DE`)
- `effective_date` (optional): `YYYY-MM-DD`

### Success response (200)
Returns a normalized echo of inputs, the resolved effective date, a tariff object (rate type/rate/unit), and metadata.

### Error responses
Errors use a Problem Details style JSON object (`application/problem+json`) with stable error `code` values and optional field-level errors.

See:
- `docs/04-errors.md`

---

## Repository structure

- `openapi.yaml` — OpenAPI 3.1 contract (source of truth)
- `schemas/`
  - `TariffResponse.schema.json` — JSON Schema for success responses
  - `ProblemDetails.schema.json` — JSON Schema for error responses
- `docs/`
  - `01-scope.md` — problem + scope
  - `02-requirements.md` — functional + non-functional requirements and acceptance criteria
  - `04-errors.md` — error model + codes
  - `05-versioning.md` — versioning strategy (v1/v2)
  - `06-examples.md` — example requests + responses
- `data/tariffs.mock.json` — mock dataset (illustrative)

---

## Validate the OpenAPI contract

### Option A: Swagger Editor (no install)
1. Open https://editor.swagger.io/
2. Paste the contents of `openapi.yaml`
3. Ensure there are no validation errors/warnings

### Option B: (Optional) Lint locally with Redocly
```bash
npm i -D @redocly/cli
npx redocly lint openapi.yaml