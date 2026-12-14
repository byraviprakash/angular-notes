# 12. Flattening Operators: `switchMap`, `mergeMap`, `concatMap`, `exhaustMap`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 2 of 8.

## The problem they solve

You have a stream of *triggers* (clicks, route params, search terms) and each trigger starts an *inner* observable (usually an HTTP call). `map` would give you an `Observable<Observable<T>>`. A flattening operator subscribes to the inner observable for you and emits its values.

The **only** difference between the four: **what happens when a new trigger arrives while the previous inner observable is still running.**

| Operator | New trigger while busy | Order | Typical use |
|---|---|---|---|
| `switchMap` | **cancel** the previous, start the new one | latest only | search, route param → load, "latest wins" reads |
| `mergeMap` | run **in parallel** | as they finish | independent fire-and-forget writes, bulk uploads |
| `concatMap` | **queue**; start after previous completes | strict input order | ordered writes (saves, reorder), anything order-sensitive |
| `exhaustMap` | **ignore** new triggers until done | first wins | submit/login buttons, refresh, prevent double clicks |

Memory trick: **s**witch = **s**top old, **m**erge = **m**any at once, **c**oncat = **c**ueue, **e**xhaust = **e**ignore (busy, go away).

## 4. `switchMap`: load details when the route param changes

### 💻 Code

```ts
import { Component, inject } from '@angular/core';
import { CurrencyPipe } from '@angular/common';
import { ActivatedRoute } from '@angular/router';
import { HttpClient } from '@angular/common/http';
import { toSignal } from '@angular/core/rxjs-interop';
import { map, switchMap } from 'rxjs';

interface Product { id: number; title: string; price: number; }

@Component({
  selector: 'app-product-detail',
  imports: [CurrencyPipe],
  template: `
    @if (product(); as p) {
      <h2>{{ p.title }}</h2> <p>{{ p.price | currency }}</p>
    } @else { <p>Loading…</p> }
  `,
})
export class ProductDetail {
  private route = inject(ActivatedRoute);
  private http = inject(HttpClient);

  product = toSignal(
    this.route.paramMap.pipe(
      map((params) => params.get('id')!),
      switchMap((id) => this.http.get<Product>(`https://dummyjson.com/products/${id}`)),
    ),
  );
}
```

If the user clicks product 1 → 2 → 3 quickly, the requests for 1 and 2 are **cancelled** (the `HttpClient` request is aborted), so you never render a stale product.

> ⚠️ Don't use `switchMap` for **writes** (POST/PUT/DELETE). Cancelling the client side doesn't undo the server side; you can end up with a save that happened but whose response you threw away.

## 5. `mergeMap`: parallel, independent requests

### 💻 Code: delete several selected items at once

```ts
import { from, mergeMap, toArray } from 'rxjs';

deleteSelected(ids: number[]) {
  return from(ids).pipe(
    mergeMap((id) => this.http.delete(`/api/items/${id}`), 3), // at most 3 concurrent requests
    toArray(),                                                // emit once when all are done
  );
}
```

> The second argument (`concurrent`) is the senior move: unlimited `mergeMap` over 500 ids = 500 simultaneous requests.

## 6. `concatMap`: keep order

### 💻 Code: autosave a form, one save at a time, in order

```ts
import { Component, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { FormBuilder } from '@angular/forms';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { concatMap, debounceTime } from 'rxjs';

@Component({ /* ... */ })
export class ProfileForm {
  private fb = inject(FormBuilder);
  private http = inject(HttpClient);

  form = this.fb.nonNullable.group({ name: '', bio: '' });

  constructor() {
    this.form.valueChanges
      .pipe(
        debounceTime(500),
        concatMap((value) => this.http.put('/api/profile', value)), // save #2 waits for save #1
        takeUntilDestroyed(),
      )
      .subscribe();
  }
}
```

With `mergeMap` here, an older save could finish **after** a newer one and overwrite it on the server.

## 7. `exhaustMap`: ignore double submits

### 💻 Code: login button that can't fire twice

```ts
import { Component, inject } from '@angular/core';
import { Subject, exhaustMap, catchError, EMPTY } from 'rxjs';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { AuthService } from './auth.service'; // your service: login(): Observable<User>

@Component({
  selector: 'app-login',
  template: `<button (click)="submit$.next()">Log in</button>`,
})
export class Login {
  private auth = inject(AuthService);
  submit$ = new Subject<void>();

  constructor() {
    this.submit$
      .pipe(
        exhaustMap(() =>
          this.auth.login().pipe(
            catchError(() => EMPTY),   // keep the outer stream alive on failure (see section 14)
          ),
        ),
        takeUntilDestroyed(),
      )
      .subscribe(() => console.log('logged in'));
  }
}
```

Clicking 5 times while the request is in flight sends **one** request.

## 🧑‍🏫 Senior engineer notes

- Choosing wrong is a real bug source. Ask: *"If a new trigger arrives while the old one is running, what should happen?"* Cancel → `switchMap`; parallel → `mergeMap`; queue → `concatMap`; ignore → `exhaustMap`.
- **Never nest subscribes** (`a$.subscribe(x => b$.subscribe(...))`). Nested subscribes can't be cancelled or ordered and leak easily. Any time you see it, replace it with one of these four.
- Put `catchError` **inside** the inner observable (as in the login example) if the outer stream must survive errors.

---
[⬅️ Previous](11-pipe-map-filter-tap.md) · [🏠 Index](README.md) · [Next ➡️](13-search-typeahead.md)
