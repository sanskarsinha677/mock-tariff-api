# API Examples — Mock Tariff Retrieval API (v1)

This document provides ready-to-run request examples for the mock tariff retrieval endpoint and shows typical responses.

**Endpoint:** `GET /v1/tariffs`  
**Query params:** `hs_code` (required), `country` (required), `effective_date` (optional)

---

## 1) Success (200)

### Request
```bash
curl "http://localhost:4010/v1/tariffs?hs_code=847130&country=DE&effective_date=2024-01-01"