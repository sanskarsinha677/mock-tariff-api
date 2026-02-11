# Versioning Strategy — Mock Tariff Retrieval API

## 1) Goals
This API uses explicit versioning to:
- provide stability for API consumers,
- allow the API to evolve without breaking existing integrations,
- support a clear deprecation path for older versions.

## 2) Versioning approach
### 2.1 URI-based versioning
The API version is part of the URL path:

- v1: `/v1/tariffs`
- v2: `/v2/tariffs`

This makes it easy for clients, documentation, and routing infrastructure to distinguish versions.

### 2.2 Semantic meaning of versions
- **Major version (v1 → v2)**: Breaking changes are allowed.
- **Minor/patch changes within v1**: Only non-breaking changes are allowed (no URL change).

## 3) Backward compatibility rules

### 3.1 Non-breaking changes (allowed within v1)
The following changes are considered backward-compatible and MAY be released within `/v1`:
- Adding new optional response fields (clients should ignore unknown fields).
- Adding new optional query parameters.
- Adding new error codes (as long as the existing error format remains stable).
- Expanding example sets or documentation.
- Performance improvements with no behavior change.

### 3.2 Breaking changes (require v2)
The following changes are considered breaking and MUST trigger a new major version (`/v2`):
- Removing response fields or changing existing field names.
- Changing the meaning/units of existing fields (e.g., `rate` semantics).
- Making an optional field required.
- Changing validation rules in a way that causes previously valid requests to fail.
- Changing error response structure (Problem Details fields) in incompatible ways.

## 4) Deprecation and sunset policy (recommended)
If a v1 endpoint is to be retired:
1. Announce deprecation with a documented timeline.
2. Maintain v1 and v2 in parallel for a defined period.
3. Optionally add response headers:
   - `Deprecation: true`
   - `Sunset: <date>`
4. After the sunset date, v1 may be disabled or return a clear error response.

(For this mock project, this policy is documented but not enforced technically.)

## 5) Example evolution plan (v2 candidates)
v2 may introduce additional tariff complexity without breaking v1 clients by adding new fields and/or new endpoints.

Potential v2 changes:
- Add `origin_country` to support preferential tariffs and trade agreements.
- Return multiple measures, not only a single `tariff` object (e.g., quotas, specific duties):
  - Replace `tariff` with `measures: []` (breaking, thus v2).
- Add richer legal/source metadata (e.g., regulation identifiers, chapter headings).
- Add bulk retrieval endpoint:
  - `POST /v2/tariffs:lookup` with an array of HS codes/countries.
- Add localization (e.g., `language` parameter for notes/descriptions).

## 6) Compatibility guidance for API consumers
Clients integrating with this API SHOULD:
- Treat unknown response fields as ignorable.
- Use stable fields (`hs_code`, `country`, `effective_date_used`, `tariff.rate`, etc.) as the primary contract.
- Implement error handling based on `status` + `code` (and not solely on `detail` text).