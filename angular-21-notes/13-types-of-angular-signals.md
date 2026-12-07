# 13. Types of Angular Signals

> ⏱️ Video timestamp: [2:12:33](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=7953s)

## Kinds of signals

| Type | Created with | Can you `set()` it? | Use |
|---|---|---|---|
| **Writable signal** | `signal(initial)` | ✅ `set()` / `update()` | State you change directly |
| **Computed signal** | `computed(() => ...)` | ❌ read-only | Value derived from other signals; recalculated automatically and cached |
| **Effect** | `effect(() => ...)` | – (not a value) | Side effects (logging, DOM, localStorage) that run when the signals they read change |

Other signal APIs you will meet in modern Angular: `linkedSignal()`, `input()` / `output()` / `model()` signal-based component APIs, and `resource()` / `httpResource()` for async data.

```ts
// Illustrative summary (each type is covered with full code in the next sections)
count = signal(0);                          // WritableSignal<number>
double = computed(() => this.count() * 2);  // Signal<number> (read-only)
constructor() {
  effect(() => console.log('count is', this.count()));
}
```

> This short section is theory; the code for each type is in **Computed Signals**, **Effect** and **Signals Data Types**.

## 🧑‍🏫 Senior engineer notes


- Rule of thumb: **if you can express it as `computed`, don't use `effect`**. Effects are for talking to the outside world (logging, `localStorage`, analytics, third-party DOM libs).
- `linkedSignal()` = a writable signal that **resets** when a source signal changes (e.g. "selected item" that resets when the list changes).
- For HTTP data in modern Angular, look at **`httpResource()`** / `resource()`: they expose `value()`, `isLoading()`, `error()` as signals.

---
[⬅️ Previous](12-angular-signals.md) · [🏠 Index](README.md) · [Next ➡️](14-computed-signals-in-angular.md)
