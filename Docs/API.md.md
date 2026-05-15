# Auth API

Base path: `/api`

All endpoints accept and return JSON. No `Authorization` header needed — authentication uses the `session` cookie automatically.

---

## POST `/api/login`

Verifies credentials and issues a session cookie.

**Auth required:** No

**Request body:**

```json
{ "username": "sivasakthi", "password": "12345" }
```

**Success response — `200 OK`:**

```json
{
  "user": {
    "id": "1",
    "username": "sivasakthi",
    "role": "admin"
  }
}
```

Sets cookie:

```
Set-Cookie: session=<token>; HttpOnly; SameSite=Lax; Max-Age=604800; Path=/
```

**Failure response — `401 Unauthorized`:**

```json
{ "error": "Invalid credentials" }
```

---

## POST `/api/logout`

Clears the session cookie.

**Auth required:** No (safe to call when already logged out)

**Request body:** None

**Response — `200 OK`:**

```json
{ "ok": true }
```

Clears cookie:

```
Set-Cookie: session=; Max-Age=0; Path=/
```

---

## GET `/api/me`

Returns the currently authenticated user.

**Auth required:** Yes (valid `session` cookie)

**Response — `200 OK`:**

```json
{
  "user": {
    "id": "1",
    "username": "sivasakthi",
    "role": "admin"
  }
}
```

**No valid session — `401 Unauthorized`:**

```json
{ "error": "Unauthorized" }
```

---

## Error reference

|Status|Body|Cause|
|---|---|---|
|`401`|`{ "error": "Invalid credentials" }`|Wrong username or password|
|`401`|`{ "error": "Unauthorized" }`|Missing or invalid session cookie|

---

## Example — curl

```bash
# Login
curl -c cookies.txt -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"sivasakthi","password":"12345"}'

# Check current user
curl -b cookies.txt http://localhost:3000/api/me

# Logout
curl -b cookies.txt -c cookies.txt -X POST http://localhost:3000/api/logout
```

---

