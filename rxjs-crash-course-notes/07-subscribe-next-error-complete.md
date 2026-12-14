# 07. Subscribe with `next`, `error` and `complete`

> ⏱️ Video timestamp: [25:21](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=1521s)

## Two ways to subscribe

1. **Callback form** (happy path only): `stream$.subscribe(value => ...)`
2. **Observer object** (full form): `stream$.subscribe({ next, error, complete })`

### 💻 Code: full observer object (⚠️ reconstructed from the video)

```ts
import { from } from 'rxjs';

const messagePromise = new Promise<string>((resolve, reject) => {
  setTimeout(() => reject('Server error'), 1000);   // try resolve('Promise resolved') too
});

const message$ = from(messagePromise);

message$.subscribe({
  next: (message) => console.log('next', message),
  error: (err) => console.log('error', err),
  complete: () => console.log('completed'),
});
```

| Case | Console output |
|---|---|
| Promise **rejects** | `error Server error` (no `completed`) |
| Promise **resolves** | `next Promise resolved` then `completed` |

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction (why `complete` didn't log):** the video says complete didn't fire because "by default our stream is never complete". That's not the reason. In the demo the promise was **rejected**, and a stream ends with **either** `error` **or** `complete`, never both. If you switch back to `resolve`, `from(promise)` emits the value **and completes**, so `completed` is logged. Many sources complete on their own: `of`, `from(array)`, `from(promise)`, `HttpClient` requests, `take(n)`, `timer(ms)`. Sources that never complete by themselves: `fromEvent`, `interval`, `Subject`/`BehaviorSubject` (until you call `complete()`), router events, form `valueChanges`.
- In the `error` callback the parameter type is `any` (in practice treat it as `unknown`). Narrow it before use, e.g. `err instanceof HttpErrorResponse`.
- Passing three positional callbacks, `subscribe(next, error, complete)`, is **deprecated** in RxJS 7. Use the object form when you need more than `next`.
- If you don't provide an `error` handler and the stream errors, RxJS rethrows it asynchronously as an unhandled error. In Angular that reaches the `ErrorHandler`. For user-facing calls always handle errors, either in `subscribe({ error })` or in the pipe with `catchError` ([section 14](14-error-handling.md)).

### 💻 Code: Angular 21 component with loading / error / data states

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

interface Todo { id: number; title: string; }

@Component({
  selector: 'app-todos',
  template: `
    @if (loading()) { <p>Loading…</p> }
    @if (error(); as e) { <p class="error">{{ e }}</p> }
    @for (t of todos(); track t.id) { <li>{{ t.title }}</li> }
  `,
})
export class Todos {
  private http = inject(HttpClient);
  todos = signal<Todo[]>([]);
  loading = signal(true);
  error = signal<string | null>(null);

  constructor() {
    this.http
      .get<Todo[]>('https://jsonplaceholder.typicode.com/todos?_limit=5')
      .pipe(takeUntilDestroyed())
      .subscribe({
        next: (todos) => this.todos.set(todos),
        error: (err: HttpErrorResponse) => {
          this.error.set(`Could not load todos (${err.status})`);
          this.loading.set(false);
        },
        complete: () => this.loading.set(false),
      });
  }
}
```

---
[⬅️ Previous](06-observables-vs-promises.md) · [🏠 Index](README.md) · [Next ➡️](08-custom-observables.md)
