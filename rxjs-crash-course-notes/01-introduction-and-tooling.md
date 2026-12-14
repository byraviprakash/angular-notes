# 01. Introduction and Tooling

> ⏱️ Video timestamp: [0:00](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=0s) (editor and Prettier at [1:40](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=100s))

## What this video covers

This is the first chapter of a larger RxJS course by Alexander (Monsterlessons Academy). It teaches the core of RxJS: **observables, observers, streams**, how to turn any data source into a stream, and how observables differ from promises. Angular is used only as a playground, because Angular ships with RxJS and TypeScript out of the box.

> RxJS = **R**eactive E**x**tensions for **J**ava**S**cript. It is a library for working with values that arrive **over time** (clicks, HTTP responses, timers, WebSocket messages) using one consistent API.

## Recommended tools

| Tool | Why |
|---|---|
| **VS Code** | Free, cross-platform, great TypeScript support and auto-imports (very handy because every RxJS function must be imported from `'rxjs'`). |
| **Prettier** | Opinionated formatter. Install the VS Code extension and turn on *Format on Save* so you never think about indentation. |
| **Angular Language Service** (extension) | *Not in the video, recommended.* Autocomplete and type checking inside templates. |

### 💻 Suggested VS Code settings (`.vscode/settings.json`)

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "typescript.preferences.importModuleSpecifier": "relative"
}
```

### 💻 Minimal `.prettierrc` for Angular projects

New Angular 21 projects already include a Prettier config in `package.json`. If you want a standalone file:

```json
{
  "printWidth": 100,
  "singleQuote": true,
  "overrides": [{ "files": "*.html", "options": { "parser": "angular" } }]
}
```

## 🧑‍🏫 Senior engineer notes

- RxJS is **not** an Angular feature. It is a standalone library; everything in these notes works in plain TypeScript, React or Vue too. Angular simply uses it heavily (`HttpClient`, router events, reactive forms `valueChanges`).
- In modern Angular (signals era), you use RxJS for **events and async workflows** (search-as-you-type, cancellation, retries, websockets) and **signals for state** that the template reads. Sections 11–19 of these notes show exactly where that boundary is.

---
[🏠 Index](README.md) · [Next ➡️](02-project-setup.md)
