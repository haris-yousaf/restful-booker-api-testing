# Restful Booker API Testing

[![Restful Booker API Tests](https://github.com/haris-yousaf/restful-booker-api-testing/actions/workflows/newman.yml/badge.svg)](https://github.com/haris-yousaf/restful-booker-api-testing/actions/workflows/newman.yml)

Manual and automated API test suite for the [Restful Booker API](https://restful-booker.herokuapp.com/apidoc/index.html) — a purpose-built REST API for QA practice covering full CRUD operations and token-based authentication.

---

## Project Summary

| Item | Detail |
|---|---|
| API Under Test | Restful Booker (`restful-booker.herokuapp.com`) |
| Total Test Cases | 22 |
| Total Assertions | 60 |
| Bugs Found | 4 |
| Auth Types Tested | Token (Cookie), Basic Auth |
| CI/CD | GitHub Actions via Newman |

---

## What Was Tested

| Method | Endpoint | Operation |
|---|---|---|
| GET | /ping | Health check |
| POST | /auth | Token generation |
| GET | /booking | Get all bookings, filter by name and date |
| POST | /booking | Create booking |
| GET | /booking/:id | Get booking by ID |
| PUT | /booking/:id | Full update |
| PATCH | /booking/:id | Partial update |
| DELETE | /booking/:id | Delete booking |

### Test Types Covered

- Functional: valid input returns correct response and data
- Negative: missing fields, wrong data types, non-existent IDs
- Authentication: valid token, invalid token, missing auth, token saved dynamically
- Boundary: invalid ID formats, empty request bodies

---

## Bugs Found

| Bug ID | Endpoint | Issue | Severity |
|---|---|---|---|
| BUG-001 | POST /auth | Returns 200 for failed auth instead of 401 | Medium |
| BUG-002 | POST /booking | Missing required field causes 500 instead of 400 | Medium |
| BUG-003 | POST /booking | Wrong data type accepted silently, field stored as null | High |
| BUG-004 | DELETE /booking/:id | Deleting already-deleted booking returns 405 instead of 404 | Low |

Full bug reports with request/response evidence are in [`docs/bug-reports.md`](docs/bug-reports.md).

---

## Repository Structure

```
restful-booker-api-testing/
├── .github/
│   └── workflows/
│       └── newman.yml          # CI/CD pipeline
├── postman/
│   ├── restful-booker-collection.json
│   └── restful-booker-environment.json
├── docs/
│   ├── test-plan.md            # Scope, tools, entry/exit criteria
│   ├── test-cases.md           # All 22 test cases with expected results
│   └── bug-reports.md          # 4 bugs with full request/response evidence
├── reports/
│   └── newman-report.html      # Sample HTML report from last run
└── README.md
```

---

## How to Run Locally

**Prerequisites:** Node.js, Newman, newman-reporter-htmlextra

```bash
npm install -g newman newman-reporter-htmlextra
```

**Run the collection:**
```bash
newman run postman/restful-booker-collection.json \
  -e postman/restful-booker-environment.json \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export reports/newman-report.html
```

---

## CI/CD

Tests run automatically on every push via GitHub Actions. The workflow installs Newman, runs the full collection, and uploads the HTML report as a downloadable artifact.

To view the latest run: go to the **Actions** tab and download the `newman-report` artifact.

---

## Documentation

- [Test Plan](docs/test-plan.md)
- [Test Cases](docs/test-cases.md)
- [Bug Reports](docs/bug-reports.md)
