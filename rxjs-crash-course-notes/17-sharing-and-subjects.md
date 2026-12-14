# 17. Sharing and Subjects: `shareReplay`, `Subject`, `BehaviorSubject`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 7 of 8.

## Cold vs hot (why sharing exists)

A plain observable is **cold**: every subscriber triggers its own execution ([section 03](03-observable-and-observer.md)). Two subscribers to one `http.get` = two requests.

### 💻 Code: the duplicate-request bug

```ts
const user$ = this.http.get<User>('/api/me');

user$.subscribe(...);   // request #1
user$.subscribe(...);   // request #2  ← surprise
```

A common way this happens in templates: `{{ (user$ | async)?.name }}` and `{{ (user$ | async)?.email }}` = two requests.

## 14. `shareReplay`: share one execution and cache the last value

### 💻 Code: cached config in a service

```ts
import { inject, Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { shareReplay } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class ConfigService {
  private http = inject(HttpClient);

  readonly config$ = this.http
    .get<AppConfig>('/api/config')
    .pipe(shareReplay({ bufferSize: 1, refCount: true }));
}
```

- `bufferSize: 1`: late subscribers immediately get the last value (the cache).
- `refCount`:
  - `true`: when the subscriber count drops to 0, unsubscribe from the source. The next subscriber triggers a fresh request. Safe default for streams that **don't complete** (prevents leaks).
  - `false` (default with `shareReplay(1)`): keep the source subscription and cache forever. Fine for an HTTP call (it completes anyway) when you **want** a permanent cache.
- `share()` shares the execution but **doesn't replay** to late subscribers.

> ⚠️ A `shareReplay` that cached an **error** does not cache it; the next subscriber retries. But a cached **value** is never refreshed. If the data can go stale, add an explicit refresh trigger (see below) instead of relying on `shareReplay`.

## Subjects: observables you can push into

| Type | Initial value? | Late subscriber gets |
|---|---|---|
| `Subject<T>` | no | only future values |
| `BehaviorSubject<T>` | **yes** (required) | the current value immediately |
| `ReplaySubject<T>(n)` | no | the last `n` values |

### 💻 Code: refreshable list (Subject as a trigger + switchMap)

```ts
import { inject, Injectable } from '@angular/core';
import { BehaviorSubject, shareReplay, switchMap } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class TodoStore {
  private http = inject(HttpClient);
  private refresh$ = new BehaviorSubject<void>(undefined);

  readonly todos$ = this.refresh$.pipe(
    switchMap(() => this.http.get<Todo[]>('/api/todos')),
    shareReplay({ bufferSize: 1, refCount: true }),
  );

  refresh() {
    this.refresh$.next();
  }
}
```

### 💻 Code: the classic `BehaviorSubject` store vs the Angular 21 signal store

```ts
// Classic RxJS store (you'll see this in many codebases)
@Injectable({ providedIn: 'root' })
export class CartStoreRx {
  private readonly items = new BehaviorSubject<CartItem[]>([]);
  readonly items$ = this.items.asObservable();          // expose read-only
  readonly total$ = this.items$.pipe(map((xs) => xs.reduce((s, x) => s + x.price * x.qty, 0)));

  add(item: CartItem) {
    this.items.next([...this.items.value, item]);       // immutable update
  }
}

// Angular 21: synchronous state belongs in signals
@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly _items = signal<CartItem[]>([]);
  readonly items = this._items.asReadonly();
  readonly total = computed(() => this._items().reduce((s, x) => s + x.price * x.qty, 0));

  add(item: CartItem) {
    this._items.update((xs) => [...xs, item]);
  }
}
```

## 🧑‍🏫 Senior engineer notes

- Always expose `subject.asObservable()` (or `signal.asReadonly()`), never the subject itself. Otherwise any component can call `.next()` and your state has no owner.
- In Angular 21, **state** (cart, current user, UI flags) → signals. **Events and async workflows** (refresh triggers, websockets, debounced input) → RxJS. `BehaviorSubject` stores still work and are everywhere in existing code, so you must be able to read them.
- `shareReplay` without `refCount: true` on a **never-completing** source keeps the source subscription alive forever: a classic leak.

---
[⬅️ Previous](16-unsubscribing.md) · [🏠 Index](README.md) · [Next ➡️](18-rxjs-interop-signals.md)
