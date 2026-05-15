# Authentication

## Overview

Authentication is handled entirely by Next.js API routes — no external auth service. The system uses an **HMAC-SHA256 signed session cookie** to identify users across requests.

---

## Session token format

```
<base64url(payload)>.<base64url(HMAC-SHA256(payload, AUTH_SECRET))>
```

The payload is a JSON object:

```json
{ "id": "1", "username": "sivasakthi", "role": "admin" }
```

The two parts are joined with a `.` and stored as a single cookie value. On every request, the server re-signs the payload and compares signatures to detect tampering.

---

## Cookie properties

|Property|Value|Reason|
|---|---|---|
|Name|`session`|Conventional name|
|`HttpOnly`|`true`|JS cannot read it (XSS protection)|
|`SameSite`|`Lax`|Sent on same-site requests + top-level navigations|
|`Max-Age`|7 days|Auto-expiry|
|`Path`|`/`|Sent on all routes|

---

## Auth flow step by step

1. User submits username + password on `/login`.
2. Browser sends `POST /api/login` with `{ username, password }`.
3. `lib/auth.ts → login()` reads `data/users.json`, finds the user, checks the password.
4. On match, `signSession({ id, username, role })` produces the token.
5. Response sets the `session` cookie and returns `{ user }`.
6. Middleware reads the cookie on every subsequent request via `verifySession()`.
7. On logout, `POST /api/logout` clears the cookie by setting `Max-Age=0`.

---

## Key functions in `lib/auth.ts`

|Function|Signature|Description|
|---|---|---|
|`signSession`|`(payload: object) → string`|Builds and signs the token|
|`verifySession`|`(token: string) → payload \| null`|Verifies signature, returns payload or null|
|`login`|`(username, password) → User \| null`|Credential check against JSON storage|
|`getCurrentUser`|`(request: Request) → User \| null`|Reads the cookie and verifies it|

---

## Seed users

Defined in `data/users.json` and committed to the repo.

```json
[
  { "id": "1", "username": "sivasakthi", "password": "12345",    "role": "admin" },
  { "id": "2", "username": "user",        "password": "password", "role": "user"  }
]
```

> **Security note:** Passwords are plaintext per the project spec. For any real deployment, hash with `bcrypt` or `argon2`.

---

## Environment variable

|Variable|Default|Notes|
|---|---|---|
|`AUTH_SECRET`|`dev-secret-change-me`|HMAC signing key. **Must be overridden in production.**|

---

