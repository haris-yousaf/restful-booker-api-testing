# Test Plan: Restful-Booker API

## 1. Objective

Validate the functional correctness, authentication behavior, and negative handling of the Restful Booker REST API across all available endpoints and HTTP methods.

## 2. Scope

### In Scope
- All 8 operations across 4 endpoint paths
- Authentication via token (Bearer cookie) and Basic Auth
- Positive, negative, boundary, and authorization test cases
- Response status codes, response body structure, and field-level assertions

### Out of Scope
- UI testing
- Performance or load testing
- Database-level validation
- Automated code-based testing (covered in Phase 5)

## 3. Test Types

| Type | Description |
|---|---|
| Functional | Does each endpoint return the correct response for valid input? |
| Negative | Does the API handle invalid input, missing fields, and wrong types correctly? |
| Authentication | Does the API correctly allow/deny access based on auth state? |
| Boundary | Do edge-case values (empty strings, very long inputs, 0, -1) behave correctly? |

## 4. Tools

| Tool | Purpose |
|---|---|
| Postman | Manual test execution and scripting |
| Newman | CLI-based collection runner |
| GitHub Actions | CI/CD pipeline to run Newman on push |
| Newman HTMLextra | HTML report generation |

## 5. Entry Criteria

- Restful Booker API is reachable (verified via `/ping` endpoint returning 201)
- Postman collection and environment file are created with base URL variable set
- Test cases are written before execution begins

## 6. Exit Criteria

- All planned test cases have been executed
- All failures are documented as bug reports with full request/response evidence
- Postman collection and environment exported and pushed to GitHub
- Newman runs successfully via GitHub Actions on push
- HTML report generated and uploaded as a CI artifact
- README and test-cases.md are complete

## 7. Risks and Assumptions

| Risk | Mitigation |
|---|---|
| API is a public demo and may be unstable or reset periodically | Re-run failed tests before logging as bugs. Note environment in bug reports. |
| Booking IDs created during testing may be deleted by other users | Use dynamic variables to store and reference IDs within the same run |
| No real auth security (demo API) | Document auth behavior as observed, note deviations from standard behavior |