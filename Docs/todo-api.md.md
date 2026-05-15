# Todo API

Base path: `/api/todos`

All endpoints require a valid `session` cookie. Responses are JSON.

---

## GET `/api/todos`

Returns todos for the current user. Admins receive all todos; regular users receive only their own.

**Auth required:** Yes

**Response — `200 OK`:**

```json
{
  "todos": [
    {
      "id": "abc-123",
      "title": "Write tests",
      "status": "in_progress",
      "ownerId": "1"
    }
  ]
}
```

**No valid session — `401`:**

```json
{ "error": "Unauthorized" }
```

---

## POST `/api/todos`

Creates a new todo owned by the current user.

**Auth required:** Yes

**Request body:**

```json
{ "title": "Deploy to production" }
```

**Response — `201 Created`:**

```json
{
  "todo": {
    "id": "def-456",
    "title": "Deploy to production",
    "status": "todo",
    "ownerId": "2"
  }
}
```

|Field|Default|Notes|
|---|---|---|
|`status`|`"todo"`|Always starts as `"todo"`|
|`ownerId`|current user's id|Set server-side from session|

---

## PATCH `/api/todos/:id`

Updates the title and/or status of an existing todo.

**Auth required:** Yes. Owner or admin only.

**Request body** (all fields optional):

```json
{ "title": "Updated title", "status": "done" }
```

**Response — `200 OK`:**

```json
{
  "todo": {
    "id": "abc-123",
    "title": "Updated title",
    "status": "done",
    "ownerId": "1"
  }
}
```

**Error responses:**

|Status|Cause|
|---|---|
|`401`|Not authenticated|
|`403`|Authenticated but not owner or admin|
|`404`|Todo not found|

---

## DELETE `/api/todos/:id`

Deletes a todo permanently.

**Auth required:** Yes. Owner or admin only.

**Response — `200 OK`:**

```json
{ "ok": true }
```

**Error responses:**

|Status|Cause|
|---|---|
|`401`|Not authenticated|
|`403`|Not owner or admin|
|`404`|Todo not found|

---

## Status values

|Value|Meaning|
|---|---|
|`"todo"`|Not started|
|`"in_progress"`|In progress|
|`"done"`|Completed|

---

## Example — curl

```bash
# List todos (requires session cookie from login)
curl -b cookies.txt http://localhost:3000/api/todos

# Create a todo
curl -b cookies.txt -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy milk"}'

# Update status
curl -b cookies.txt -X PATCH http://localhost:3000/api/todos/abc-123 \
  -H "Content-Type: application/json" \
  -d '{"status":"done"}'

# Delete
curl -b cookies.txt -X DELETE http://localhost:3000/api/todos/abc-123

# Test without cookie → should return 401
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"No session"}'
```

---

