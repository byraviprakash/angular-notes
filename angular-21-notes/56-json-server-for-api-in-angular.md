# 56. JSON Server for API in Angular

> ⏱️ Video timestamp: [9:08:30](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=32910s)

## Fake REST API with json-server

[json-server](https://github.com/typicode/json-server) creates a full REST API from a JSON file. Good for learning and prototyping.

```bash
npm install -g json-server        # or: npx json-server db.json
json-server --watch db.json       # v0.17 syntax; v1+: json-server db.json
```

It runs at <http://localhost:3000>, and every top-level key becomes an endpoint:

| Method | URL | Action |
|---|---|---|
| GET | `/users` | list |
| GET | `/users/1` | one user |
| POST | `/users` | create |
| PUT / PATCH | `/users/1` | update |
| DELETE | `/users/1` | delete |

> ⚠️ **Reconstructed file**: `db.json` is not in the course repo. This sample matches the `users` interface (`id, name, age, email`) used in the next lessons.

```json
{
  "users": [
    { "id": "1", "name": "Anil", "age": 29, "email": "anil@test.com" },
    { "id": "2", "name": "Sam", "age": 25, "email": "sam@test.com" },
    { "id": "3", "name": "Peter", "age": 40, "email": "peter@test.com" }
  ]
}
```

Keep `db.json` outside `src/` (e.g. project root) and run json-server in a **second terminal** next to `ng serve`.

## 🧑‍🏫 Senior engineer notes


- json-server **v1** (current) changed a few things compared to v0.17: `--watch` is the default, ids are generated as **strings**, and some query options differ. If ids come back as strings, type `id` as `string | number` or `string` in your interface.
- json-server is for **development only**: no auth, no validation, writes directly to `db.json`.
- Put the API base URL in one place (an `environment` file or an `InjectionToken`), not repeated in every service.

---
[⬅️ Previous](55-dynamic-routing-with-api.md) · [🏠 Index](README.md) · [Next ➡️](57-integrate-json-server-api-in-angular.md)
