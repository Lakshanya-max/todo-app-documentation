# JSON Storage

## Overview

The app uses plain JSON files instead of a database. All reads and writes go through `lib/storage.ts`, which wraps Node.js `fs` calls with typed helper functions.

---

## File locations

|File|Purpose|
|---|---|
|`data/users.json`|User records (seeded, committed to repo)|
|`data/todos.json`|Todo records (created at runtime)|

The directory path defaults to `<project-root>/data`. Override with the `DATA_DIR` environment variable — used by tests to point to `tests/fixtures/` instead.

---

## How it works

Every helper function follows the same pattern:

1. Read the JSON file with `fs.readFileSync`.
2. Parse and cast to the expected type.
3. Apply the operation (find, add, update, delete).
4. Write the full array back with `fs.writeFileSync`.

This is a **read-modify-write cycle** on every call. There is no in-memory cache or write batching.

---

## `lib/storage.ts` — function reference

### User functions

|Function|Signature|Description|
|---|---|---|
|`getUsers`|`() → User[]`|Returns all users|
|`findUser`|`(username, password) → User \| null`|Credential lookup|
|`getUserById`|`(id: string) → User \| null`|Find user by ID|

### Todo functions

|Function|Signature|Description|
|---|---|---|
|`getTodos`|`() → Todo[]`|Returns all todos|
|`addTodo`|`(title, ownerId) → Todo`|Creates todo with `status: "todo"`|
|`updateTodo`|`(id, patch) → Todo \| null`|Merges patch; returns `null` if not found|
|`deleteTodo`|`(id) → boolean`|Removes todo; returns `false` if not found|

---

## Limitations and known constraints

**Not concurrency-safe.** If two requests arrive simultaneously and both call `getTodos()` → modify → `writeTodos()`, the second write will overwrite the first. Acceptable for a single-user local environment, not suitable for multi-instance deployments.

**No transactions.** A crash between read and write leaves data in an inconsistent state.

**No indexing.** All lookups scan the full array. Irrelevant at the scale of this app (dozens of todos), but would not scale.

**No schema validation.** The JSON files are not validated against a schema on startup. Corrupting a file manually (e.g. invalid JSON) will cause a runtime error on the next read.

---

## Overriding the data directory (tests)

```ts
// In jest.config.js or test setup:
process.env.DATA_DIR = path.join(__dirname, 'tests/fixtures')
```

`lib/storage.ts` reads `process.env.DATA_DIR` on every function call, so tests can set it before running without mocking the `fs` module.

---

