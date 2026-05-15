# Role-Based Access Control (RBAC)

## Overview

The app has two roles: `user` and `admin`. Role is stored in the session token and checked by both `middleware.ts` (on every request) and inside each page/route handler (secondary guard).

---

## Roles and permissions

|Permission|`user`|`admin`|
|---|:-:|:-:|
|Access `/login`|✅|✅|
|Access `/todos`|✅|✅|
|Access `/board`|❌|✅|
|View own todos (`GET /api/todos`)|✅|✅ (sees all)|
|Create a todo|✅|✅|
|Edit / delete own todo|✅|✅|
|Edit / delete any todo|❌|✅|

---

## How roles are enforced

### Layer 1 — Middleware (`middleware.ts`)

Runs before any page or route handler. Checks every request to `/board/*`:

```
Request to /board
  └─ verifySession(cookie)
        ├─ No session → redirect /login
        ├─ role === "admin" → allow
        └─ role !== "admin" → redirect /todos?error=forbidden
```

### Layer 2 — Page-level guard

The `/board` server component calls `getCurrentUser()` and redirects if the role is wrong — a belt-and-suspenders check in case middleware is bypassed or misconfigured.

### Layer 3 — API route-level guard

`PATCH /api/todos/:id` and `DELETE /api/todos/:id` check ownership:

```
currentUser.role === "admin"  → allow
currentUser.id === todo.ownerId → allow
otherwise → 403 Forbidden
```

---

## Role assignment

Role is set at user creation time (in `data/users.json`). There is no UI to promote/demote users — it requires editing the JSON file directly.

```json
{ "id": "1", "username": "Lakshanya", "role": "admin" }
{ "id": "2", "username": "user",        "role": "user"  }
```

---

## What `user` sees

- Lands on `/todos` after login.
- Sees only their own todos.
- Visiting `/board` directly redirects to `/todos?error=forbidden`.

## What `admin` sees

- Lands on `/board` after login.
- Board shows todos for all users across Kanban columns.
- Can move any todo to a different status column.
- Can also visit `/todos`.

---

