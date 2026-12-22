## Bug 1: Syntax error in request model

- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the priority field, so the app crashed on startup.
- Fix: Added the missing comma.

## Bug 2: Admin check broken
- File: src/middleware/auth.js
- Why it happened: `=` assigned the admin role instead of comparing it.
- Fix: Used `===`.

## Bug 3: Statuses could be skipped
- File: src/utils/workflow.js
- Why it happened: Any later status was allowed.
- Fix: Allowed only the next status.

## Bug 4: Wrong unresolved statistics
- File: src/routes/requests.js
- Why it happened: Only Resolved was excluded, so Closed was counted.
- Fix: Counted only open statuses.

## Bug 5: Other students' requests visible
- File: src/routes/requests.js
- Why it happened: GET by ID had no ownership check.
- Fix: Added the owner or admin check.

## Bug 6: Password hash exposed
- File: src/models/User.js
- Why it happened: The whole user document was returned.
- Fix: Removed the password when converting to JSON.

## Bug 7: Unsafe error responses
- File: src/middleware/errorHandler.js
- Why it happened: Stack traces were sent, and invalid input returned 500.
- Fix: Removed the stack and returned 400 for invalid input.

## Warning: Duplicate email index
- File: src/models/User.js
- Why it happened: The index was declared twice.
- Fix: Removed the extra declaration.