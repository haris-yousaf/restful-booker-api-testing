# Bug Reports: Restful Booker API

---

## BUG-001: Auth Endpoint Returns 200 for Invalid Credentials

| Field | Detail |
|---|---|
| Bug ID | BUG-001 |
| Severity | Medium |
| Related Test Case | TC-003 |
| Endpoint | POST /auth |
| Environment | https://restful-booker.herokuapp.com |

**Request:**
- Method: POST
- URL: https://restful-booker.herokuapp.com/auth
- Headers: Content-Type: application/json
- Body:
```json
{
  "username": "admin",
  "password": "wrongpassword"
}
```

**Actual Response:**
- Status: 200
- Body: `{ "reason": "Bad credentials" }`

**Expected Response:**
- Status: 401
- Body: `{ "reason": "Bad credentials" }`

**Description:**
The API returns HTTP 200 when authentication fails due to wrong credentials.
Per REST standards, a failed authentication attempt should return 401 Unauthorized.
Returning 200 signals success at the HTTP level, which is misleading to any client consuming this API.

**Standard Reference:**
RFC 7235 defines 401 as the correct status code for failed authentication.

---

## BUG-002: Missing Required Field Returns 500 Instead of 400

| Field | Detail |
|---|---|
| Bug ID | BUG-002 |
| Severity | Medium |
| Related Test Case | TC-009 |
| Endpoint | POST /booking |
| Environment | https://restful-booker.herokuapp.com |

**Request:**
- Method: POST
- URL: https://restful-booker.herokuapp.com/booking
- Headers: Content-Type: application/json
- Body:
{
  "lastname": "Yousaf",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2025-01-01",
    "checkout": "2025-01-05"
  },
  "additionalneeds": "Breakfast"
}

**Actual Response:**
- Status: 500
- Body: "Internal Server Error"

**Expected Response:**
- Status: 400
- Body: Error message indicating which required field is missing

**Description:**
When a required field (firstname) is omitted from the request body, the API crashes with a 500 Internal Server Error instead of returning a structured 400 Bad Request. A 500 indicates an unhandled server-side exception, meaning the API has no input validation for missing required fields. This is a server stability issue in addition to an incorrect status code.

**Standard Reference:**
RFC 9110 defines 400 Bad Request as the correct response for malformed or incomplete client input. A 500 should never be the intended response for predictable invalid input.

---

## BUG-003: Wrong Data Type for totalprice Accepted, Field Stored as Null

| Field | Detail |
|---|---|
| Bug ID | BUG-003 |
| Severity | High |
| Related Test Case | TC-010 |
| Endpoint | POST /booking |
| Environment | https://restful-booker.herokuapp.com |

**Request:**
- Method: POST
- URL: https://restful-booker.herokuapp.com/booking
- Headers: Content-Type: application/json
- Body:
{
  "firstname": "Haris",
  "lastname": "Yousaf",
  "totalprice": "onehundred",
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2025-01-01",
    "checkout": "2025-01-05"
  },
  "additionalneeds": "Breakfast"
}

**Actual Response:**
- Status: 200
- Body: Booking created with "totalprice": null

**Expected Response:**
- Status: 400
- Body: Error message indicating totalprice must be an integer

**Description:**
When a string value is passed for totalprice (which expects an integer), the API accepts the request, creates the booking, and silently stores totalprice as null. This is a data integrity failure. The API should reject the request with a 400. Instead it creates corrupt data without any error signal to the client.

**Standard Reference:**
APIs must validate input types and reject requests that violate the contract defined in their specification. Silent data corruption is more dangerous than an error response because the client has no way of knowing the data is wrong.

---

## BUG-004: Deleting Already Deleted Booking Returns 405 Instead of 404

| Field | Detail |
|---|---|
| Bug ID | BUG-004 |
| Severity | Low |
| Related Test Case | TC-021 |
| Endpoint | DELETE /booking/:id |
| Environment | https://restful-booker.herokuapp.com |

**Request:**
- Method: DELETE
- URL: https://restful-booker.herokuapp.com/booking/{{bookingId}}
- Headers: Cookie: token={{token}}
- Body: None

**Actual Response:**
- Status: 405
- Body: "Method Not Allowed"

**Expected Response:**
- Status: 404
- Body: "Not Found"

**Description:**
When attempting to delete a booking that has already been deleted, the API returns 405 Method Not Allowed instead of 404 Not Found. A 405 indicates the HTTP method is not supported on this endpoint, which is incorrect since DELETE is a valid method here. The likely cause is that once a booking is deleted, the route itself stops resolving, making the server treat the request as hitting an unsupported route rather than a missing resource. The correct response is 404.

**Standard Reference:**
RFC 9110 defines 404 Not Found as the correct response when the target resource does not exist. 405 Method Not Allowed is reserved for cases where the HTTP method is genuinely not supported on the endpoint.