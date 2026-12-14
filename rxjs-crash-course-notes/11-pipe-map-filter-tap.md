# 11. `pipe`, `map`, `filter`, `tap`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 1 of 8. RxJS version used by Angular 21: **7.8.x**.

## `pipe()` in one minute

Operators are pure functions that take an observable and return a **new** observable. You chain them with `.pipe()`. Nothing runs until someone subscribes.

```ts
source$.pipe(op1(), op2(), op3()).subscribe(...)
```

All operators are imported from `'rxjs'` (since RxJS 7.2 you don't need `'rxjs/operators'`).

## 1. `map`: transform each value

**When:** reshape API responses, derive a field, convert units. Same as `Array.map`, but over time.

### 💻 Code

```ts
import { inject, Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { map, Observable } from 'rxjs';

interface ApiUser { id: number; first_name: string; last_name: string; }
export interface User { id: number; fullName: string; }

@Injectable({ providedIn: 'root' })
export class UserApi {
  private http = inject(HttpClient);

  getUsers(): Observable<User[]> {
    return this.http.get<{ data: ApiUser[] }>('/api/users').pipe(
      map((res) => res.data),                                   // unwrap envelope
      map((users) =>
        users.map((u) => ({ id: u.id, fullName: `${u.first_name} ${u.last_name}` })),
      ),                                                        // DTO → view model
    );
  }
}
```

> Don't confuse the RxJS `map` (one emission → one emission) with the `Array.map` inside it (one array → one array). The second `map` above uses both.

## 2. `filter`: let only some values through

**When:** ignore empty input, only react to certain router events, skip `null`s.

### 💻 Code: router events, with a type guard

```ts
import { inject } from '@angular/core';
import { NavigationEnd, Router } from '@angular/router';
import { filter, map } from 'rxjs';
import { toSignal } from '@angular/core/rxjs-interop';

export class Shell {
  private router = inject(Router);

  currentUrl = toSignal(
    this.router.events.pipe(
      filter((e): e is NavigationEnd => e instanceof NavigationEnd), // type guard narrows the type
      map((e) => e.urlAfterRedirects),
    ),
    { initialValue: this.router.url },
  );
}
```

> Senior tip: write the predicate as a **type guard** (`(e): e is NavigationEnd => ...`) so the next operator knows the narrowed type. Same for removing nulls: `filter((x): x is User => x !== null)`.

## 3. `tap`: side effects without changing the value

**When:** logging, analytics, setting a loading flag, writing to a cache. `tap` must **not** change the value; if you're tempted to, you want `map`.

### 💻 Code

```ts
loading = signal(false);

load() {
  this.loading.set(true);
  return this.api.getUsers().pipe(
    tap({
      next: (users) => console.debug('loaded', users.length),
      error: (err) => console.error('load failed', err),
      finalize: () => this.loading.set(false),   // runs on complete, error OR unsubscribe
    }),
  );
}
```

(`tap` with an object also supports `subscribe`, `unsubscribe` and `finalize` callbacks. The standalone `finalize()` operator does the same.)

## 🧑‍🏫 Senior engineer notes

- Operators **don't mutate** the source; each returns a new observable. `obs$.pipe(map(...))` without using the result does nothing.
- Keep `subscribe()` callbacks thin. Put logic in operators; that keeps it testable and composable.
- Overusing `tap` to push values into class fields is a smell. In Angular 21 usually you want `toSignal()` on the final stream instead.

---
[⬅️ Previous](10-sync-vs-async-observables.md) · [🏠 Index](README.md) · [Next ➡️](12-flattening-operators.md)
