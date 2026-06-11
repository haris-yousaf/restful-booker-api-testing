# Test Cases: Restful Booker API

## Endpoint Coverage Summary

| Method | Endpoint        | Operation              |
|--------|-----------------|------------------------|
| GET    | /ping           | Health check           |
| POST   | /auth           | Generate token         |
| GET    | /booking        | Get all booking IDs    |
| POST   | /booking        | Create booking         |
| GET    | /booking/:id    | Get booking by ID      |
| PUT    | /booking/:id    | Full update booking    |
| PATCH  | /booking/:id    | Partial update booking |
| DELETE | /booking/:id    | Delete booking         |

---

## TC-001: Health Check

| Field | Detail |
|---|---|
| Test Case ID | TC-001 |
| Endpoint | GET /ping |
| Description | Verify the API is alive and reachable |
| Pre-conditions | None |
| Request Body | None |
| Expected Status | 201 |
| Expected Response | `Created` |
| Type | Functional |

---

## TC-002: Generate Token with Valid Credentials

| Field | Detail |
|---|---|
| Test Case ID | TC-002 |
| Endpoint | POST /auth |
| Description | Valid credentials return an auth token |
| Pre-conditions | None |
| Request Body | `{ "username": "admin", "password": "password123" }` |
| Expected Status | 200 |
| Expected Response | Response contains `token` field, value is a non-empty string |
| Type | Functional / Auth |

---

## TC-003: Generate Token with Wrong Password

| Field | Detail |
|---|---|
| Test Case ID | TC-003 |
| Endpoint | POST /auth |
| Description | Wrong password returns error message, not a token |
| Pre-conditions | None |
| Request Body | `{ "username": "admin", "password": "wrongpassword" }` |
| Expected Status | 200 |
| Expected Response | `{ "reason": "Bad credentials" }` — no token field present |
| Type | Negative / Auth |

---

## TC-004: Generate Token with Missing Fields

| Field | Detail |
|---|---|
| Test Case ID | TC-004 |
| Endpoint | POST /auth |
| Description | Empty request body returns error, not a token |
| Pre-conditions | None |
| Request Body | `{}` |
| Expected Status | 200 |
| Expected Response | `{ "reason": "Bad credentials" }` |
| Type | Negative |

---

## TC-005: Get All Bookings (No Filter)

| Field | Detail |
|---|---|
| Test Case ID | TC-005 |
| Endpoint | GET /booking |
| Description | Returns a list of all booking ID objects |
| Pre-conditions | At least one booking exists |
| Request Body | None |
| Expected Status | 200 |
| Expected Response | Array of objects, each containing a `bookingid` integer field |
| Type | Functional |

---

## TC-006: Filter Bookings by First Name

| Field | Detail |
|---|---|
| Test Case ID | TC-006 |
| Endpoint | GET /booking?firstname=Jim |
| Description | Returns only bookings matching the given first name |
| Pre-conditions | A booking with firstname "Jim" exists |
| Request Body | None |
| Expected Status | 200 |
| Expected Response | Array of booking ID objects (may be empty if no match) |
| Type | Functional |

---

## TC-007: Filter Bookings by Check-in Date

| Field | Detail |
|---|---|
| Test Case ID | TC-007 |
| Endpoint | GET /booking?checkin=2024-01-01 |
| Description | Returns bookings with check-in on or after the given date |
| Pre-conditions | None |
| Request Body | None |
| Expected Status | 200 |
| Expected Response | Array of booking ID objects |
| Type | Functional |

---

## TC-008: Create Booking with Valid Data

| Field | Detail |
|---|---|
| Test Case ID | TC-008 |
| Endpoint | POST /booking |
| Description | Valid request body creates a new booking and returns it with an ID |
| Pre-conditions | None |
| Request Body | See below |
| Expected Status | 200 |
| Expected Response | Object containing `bookingid` (integer) and `booking` (object with all submitted fields) |
| Type | Functional |

Request body:
```json
{
  "firstname": "Haris",
  "lastname": "Yousaf",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2025-01-01",
    "checkout": "2025-01-05"
  },
  "additionalneeds": "Breakfast"
}
```

---

## TC-009: Create Booking with Missing Required Field

| Field | Detail |
|---|---|
| Test Case ID | TC-009 |
| Endpoint | POST /booking |
| Description | Missing `firstname` field returns an error response |
| Pre-conditions | None |
| Request Body | Full body minus `firstname` |
| Expected Status | 400 or 500 |
| Expected Response | Error message indicating bad request |
| Type | Negative |

---

## TC-010: Create Booking with Wrong Data Type

| Field | Detail |
|---|---|
| Test Case ID | TC-010 |
| Endpoint | POST /booking |
| Description | Passing a string for `totalprice` (expects integer) to observe API behavior |
| Pre-conditions | None |
| Request Body | Full body with `"totalprice": "onehundred"` |
| Expected Status | 400 or 500 |
| Expected Response | Error message — if 200 is returned, this is a bug worth documenting |
| Type | Negative / Boundary |

---

## TC-011: Get Booking by Valid ID

| Field | Detail |
|---|---|
| Test Case ID | TC-011 |
| Endpoint | GET /booking/:id |
| Description | Returns the full booking object for a valid existing ID |
| Pre-conditions | A booking exists (use ID saved from TC-008) |
| Request Body | None |
| Expected Status | 200 |
| Expected Response | Full booking object with all fields matching what was created |
| Type | Functional |

---

## TC-012: Get Booking by Non-Existent ID

| Field | Detail |
|---|---|
| Test Case ID | TC-012 |
| Endpoint | GET /booking/9999999 |
| Description | Non-existent ID returns 404 |
| Pre-conditions | None |
| Request Body | None |
| Expected Status | 404 |
| Expected Response | `Not Found` |
| Type | Negative |

---

## TC-013: Get Booking by Invalid ID Format

| Field | Detail |
|---|---|
| Test Case ID | TC-013 |
| Endpoint | GET /booking/abc |
| Description | Non-integer ID returns 404 |
| Pre-conditions | None |
| Request Body | None |
| Expected Status | 404 |
| Expected Response | `Not Found` |
| Type | Negative / Boundary |

---

## TC-014: Full Update Booking with Valid Token

| Field | Detail |
|---|---|
| Test Case ID | TC-014 |
| Endpoint | PUT /booking/:id |
| Description | Authenticated full update replaces the booking with new data |
| Pre-conditions | Valid token from TC-002, booking ID from TC-008 |
| Auth | Cookie: `token=<saved_token>` |
| Request Body | Full booking object with updated values |
| Expected Status | 200 |
| Expected Response | Full updated booking object reflecting new values |
| Type | Functional / Auth |

---

## TC-015: Full Update Booking Without Auth

| Field | Detail |
|---|---|
| Test Case ID | TC-015 |
| Endpoint | PUT /booking/:id |
| Description | Request with no auth header/cookie is rejected |
| Pre-conditions | A valid booking ID exists |
| Auth | None |
| Request Body | Full valid booking object |
| Expected Status | 403 |
| Expected Response | `Forbidden` |
| Type | Auth / Negative |

---

## TC-016: Full Update Booking with Invalid Token

| Field | Detail |
|---|---|
| Test Case ID | TC-016 |
| Endpoint | PUT /booking/:id |
| Description | Invalid token value is rejected |
| Pre-conditions | A valid booking ID exists |
| Auth | Cookie: `token=invalidtoken123` |
| Request Body | Full valid booking object |
| Expected Status | 403 |
| Expected Response | `Forbidden` |
| Type | Auth / Negative |

---

## TC-017: Partial Update Booking with Valid Token

| Field | Detail |
|---|---|
| Test Case ID | TC-017 |
| Endpoint | PATCH /booking/:id |
| Description | Authenticated partial update modifies only the specified fields |
| Pre-conditions | Valid token, valid booking ID |
| Auth | Cookie: `token=<saved_token>` |
| Request Body | `{ "firstname": "Partial", "lastname": "Updated" }` |
| Expected Status | 200 |
| Expected Response | Full booking object with only the patched fields changed |
| Type | Functional / Auth |

---

## TC-018: Partial Update Booking Without Auth

| Field | Detail |
|---|---|
| Test Case ID | TC-018 |
| Endpoint | PATCH /booking/:id |
| Description | Request with no auth is rejected |
| Pre-conditions | A valid booking ID exists |
| Auth | None |
| Request Body | `{ "firstname": "Updated" }` |
| Expected Status | 403 |
| Expected Response | `Forbidden` |
| Type | Auth / Negative |

---

## TC-019: Delete Booking with Valid Token

| Field | Detail |
|---|---|
| Test Case ID | TC-019 |
| Endpoint | DELETE /booking/:id |
| Description | Authenticated delete removes the booking |
| Pre-conditions | Valid token, valid booking ID |
| Auth | Cookie: `token=<saved_token>` |
| Request Body | None |
| Expected Status | 201 |
| Expected Response | `Created` (this is the API's chosen response for successful delete) |
| Type | Functional / Auth |

---

## TC-020: Delete Booking Without Auth

| Field | Detail |
|---|---|
| Test Case ID | TC-020 |
| Endpoint | DELETE /booking/:id |
| Description | Unauthenticated delete is rejected |
| Pre-conditions | A valid booking ID exists |
| Auth | None |
| Request Body | None |
| Expected Status | 403 |
| Expected Response | `Forbidden` |
| Type | Auth / Negative |

---

## TC-021: Delete Already Deleted Booking

| Field | Detail |
|---|---|
| Test Case ID | TC-021 |
| Endpoint | DELETE /booking/:id |
| Description | Attempting to delete a booking that no longer exists |
| Pre-conditions | Booking deleted in TC-019 |
| Auth | Cookie: `token=<saved_token>` |
| Request Body | None |
| Expected Status | 404 |
| Actual Status | 405 |
| Expected Response | `Not Found` |
| Actual Response | `Method Not Allowed` |
| Type | Negative |

---

## TC-022: Get Deleted Booking

| Field | Detail |
|---|---|
| Test Case ID | TC-022 |
| Endpoint | GET /booking/:id |
| Description | Fetching a deleted booking returns 404 |
| Pre-conditions | Booking deleted in TC-019 |
| Request Body | None |
| Expected Status | 404 |
| Expected Response | `Not Found` |
| Type | Negative |