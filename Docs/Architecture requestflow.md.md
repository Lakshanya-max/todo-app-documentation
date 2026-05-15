# Request Flow

How a request travels through the application from browser to response.

---

## 1. Middleware runs first (every request)

`middleware.ts` intercepts all requests matching `/`, `/login`, `/todos/*`, and `/board/*` before any page or API handler runs.

```
Browser Request
      │
      ▼
middleware.ts
  ├─ Read `session` cookie
  ├─ Call verifySession(token)
  │
  ├─ No valid session?
  │     └─ Redirect → /login
  │
  ├─ Valid session, requesting /board, role !== "admin"?
  │     └─ Redirect → /todos?error=forbidden
  │
  └─ Valid session + correct role?
        └─ Allow request through ──────────────────────────────┐
                                                               │
```

---

## 2. Page render (server component)

```
                                                               │
                                                               ▼
                                                    Next.js Server Component
                                                      ├─ Call getCurrentUser(request)
                                                      ├─ Secondary guard (belt-and-suspenders)
                                                      └─ Render page HTML → Browser
```

Pages do their own session check as a second guard — middleware is the first gate, page-level is the fallback.

---

## 3. API route (data mutation)

```
Browser (fetch / form submit)
      │
      ▼
app/api/todos/route.ts  (or [id]/route.ts)
  ├─ getCurrentUser(request)    → reads + verifies session cookie
  ├─ 401 if no valid session
  ├─ Read/write lib/storage.ts
  └─ Return JSON response → Browser
```

---

## Login flow (detailed)

```
POST /api/login  { username, password }
      │
      ▼
lib/auth.ts → login()
  ├─ Read data/users.json
  ├─ Find matching username
  ├─ Compare password (plaintext, see security notes)
  ├─ 401 if no match
  │
  └─ Build session payload: { id, username, role }
        │
        ▼
     signSession(payload)
        ├─ base64url(payload)
        └─ base64url(HMAC-SHA256(payload, AUTH_SECRET))
              │
              ▼
        Set cookie: session=<token>
        HttpOnly, SameSite=Lax, Max-Age=7 days
              │
              ▼
        200 { user } → Browser redirects to /board or /todos
```

---

## Logout flow

```
POST /api/logout
      │
      ▼
app/api/logout/route.ts
  └─ Set cookie: session="" Max-Age=0  (clears the cookie)
        │
        ▼
  200 { ok: true } → Browser redirects to /login
```

---

## Session verification (every protected request)

```
verifySession(token)
  ├─ Split token at "."
  ├─ Re-sign the payload with AUTH_SECRET
  ├─ Compare signature (timing-safe)
  ├─ Mismatch → return null (treated as unauthenticated)
  └─ Match → parse and return payload { id, username, role }
```

---

