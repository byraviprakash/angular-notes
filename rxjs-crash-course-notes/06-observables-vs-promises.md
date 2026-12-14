# 06. Observables vs Promises

> ⏱️ Video timestamp: [20:38](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=1238s)

## The "just convert it to a promise" trap

Beginners often avoid learning RxJS by converting everything to a promise:

### 💻 Code: what the video shows (don't do this by default)

```ts
import { firstValueFrom } from 'rxjs';

// Old way, deprecated in RxJS 7 and removed in RxJS 8:
// users$.toPromise().then((users) => console.log(users));

// Replacement suggested by the deprecation message:
firstValueFrom(users$).then((users) => console.log(users));
```

`firstValueFrom` resolves with the **first** value and then unsubscribes. For a stream like clicks, you lose every later value. That's why converting streams to promises is the wrong default.

## Differences

| | Promise | Observable |
|---|---|---|
| Values | exactly **one** (or a rejection) | **0..∞** over time |
| Starts | **eagerly**, as soon as it's created | **lazily**, only when subscribed |
| Cancel | not cancellable | `unsubscribe()` cancels (e.g. aborts an `HttpClient` request) |
| Helpers | `.then`, `.catch`, `.finally`, `Promise.all/race/any/allSettled` | 100+ operators: `map`, `filter`, `retry`, `takeUntil`, `switchMap`… |
| Errors | via `.catch` / `try…await` on the promise chain | delivered to the subscriber's `error` callback, or handled in the pipe with `catchError` |
| Multicast | one result shared by every `.then` | each subscriber runs its own execution (unless shared) |
| Async? | `.then` callbacks are **always async** (microtask) | **sync or async**, depending on the source |

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction (`toPromise` replacement):** `toPromise()` resolved with the **last** value when the stream completed. Its exact equivalent is **`lastValueFrom()`**, not `firstValueFrom()`. Use `firstValueFrom` when you want the first value (and don't want to wait for completion, e.g. a store selector). For `HttpClient`, both give the same result because it emits once and completes.
- ❗ **Correction ("never use promises in Angular"):** the video calls promises in Angular an anti-pattern. That's too strong. Angular itself uses promises (`router.navigate()` returns `Promise<boolean>`), and `await firstValueFrom(http.get(...))` is perfectly fine in one-shot code such as a submit handler, a guard, or an `APP_INITIALIZER`-style setup. The real anti-pattern is converting **multi-value** streams (events, state, websockets) to promises, or using promises when you need cancellation.
- `firstValueFrom` / `lastValueFrom` reject with `EmptyError` if the stream completes without emitting. Pass `{ defaultValue: x }` if that's possible.

### 💻 Code: where a promise is a reasonable choice

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Router } from '@angular/router';
import { firstValueFrom } from 'rxjs';

@Component({
  selector: 'app-save-button',
  template: `<button (click)="save()" [disabled]="saving()">Save</button>`,
})
export class SaveButton {
  private http = inject(HttpClient);
  private router = inject(Router);
  saving = signal(false);

  async save() {
    this.saving.set(true);
    try {
      const created = await firstValueFrom(
        this.http.post<{ id: number }>('/api/items', { name: 'New' }),
      );
      await this.router.navigate(['/items', created.id]);
    } finally {
      this.saving.set(false);
    }
  }
}
```

---
[⬅️ Previous](05-converting-data-sources-to-streams.md) · [🏠 Index](README.md) · [Next ➡️](07-subscribe-next-error-complete.md)
