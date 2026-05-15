# App Overview

## What this app is

A full-stack **Todo application** built with **Next.js 14 (App Router)**. It runs entirely as a single Next.js project — no separate backend server needed. Data is persisted to local JSON files, and authentication is handled via HMAC-signed session cookies issued by Next.js API routes.

---

## Core capabilities

|Capability|How|
|---|---|
|Authentication|HMAC-signed cookie session (`lib/auth.ts`)|
|Authorization|Role check in `middleware.ts` + page-level guards|
|Data storage|JSON files in `data/` (`lib/storage.ts`)|
|Routing|Next.js App Router (file-system based)|
|Testing|Jest + ts-jest, no DOM required|

---

## User roles

|Role|What they can access|
|---|---|
|`user`|`/todos` — their own personal todo list|
|`admin`|`/todos` + `/board` — Kanban board with all users' todos|

---

## Pages

|Route|Access|Description|
|---|---|---|
|`/login`|Public (redirects if signed in)|Login form|
|`/todos`|Authenticated|Personal todo list|
|`/board`|Admin only|Kanban board (To Do / In Progress / Done)|

---

## Key design decisions

**No database.** Users and todos are stored in `data/users.json` and `data/todos.json`. This is intentional — it keeps setup to zero (no Postgres, no Mongo, no migrations). The tradeoff is that file I/O is not concurrency-safe (fine for local/dev).

**No third-party auth library.** Session tokens are hand-rolled: `base64url(payload) + "." + base64url(HMAC-SHA256(payload, AUTH_SECRET))`. This is transparent and auditable. For production, replace with `next-auth` or `jose`.

**Passwords in plaintext.** The seed file ships `12345` and `password` in plain text, matching the spec. For production, hash with `bcrypt` or `argon2`.

**No UI framework.** Plain CSS only — keeps the project focused on the auth/RBAC logic rather than styling.

---

