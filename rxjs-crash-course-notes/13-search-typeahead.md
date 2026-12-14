# 13. Search-as-you-type: `debounceTime`, `distinctUntilChanged`, `switchMap`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 3 of 8.

This is the most-asked RxJS interview question and the most common real use of RxJS in Angular apps.

## 8. `debounceTime(ms)`: wait for a pause

Emits a value only after the source has been **quiet** for `ms`. Typing "angular" fast produces **one** emission instead of seven.

**When:** search boxes, autosave, resize handlers, validation that hits the server.

## 9. `distinctUntilChanged()`: skip repeats

Drops a value if it's equal (`===`) to the **previous** one. Typing "ab", backspace, "b" again within the debounce window produces "ab" twice; this stops the second request.

For objects pass a comparator: `distinctUntilChanged((a, b) => a.id === b.id)`, or use `distinctUntilKeyChanged('id')`.

## The full pattern

### 💻 Code: product search with signals + RxJS (Angular 21)

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import {
  catchError, debounceTime, distinctUntilChanged, filter, map, of, startWith, switchMap,
} from 'rxjs';

interface Product { id: number; title: string; }
type SearchState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'done'; items: Product[] }
  | { status: 'error'; message: string };

@Component({
  selector: 'app-product-search',
  template: `
    <input
      placeholder="Search products"
      [value]="query()"
      (input)="query.set($any($event.target).value)" />

    @switch (state().status) {
      @case ('loading') { <p>Searching…</p> }
      @case ('error') { <p class="error">Search failed, try again.</p> }
      @case ('done') {
        @for (p of items(); track p.id) { <li>{{ p.title }}</li> }
        @empty { <p>No results</p> }
      }
    }
  `,
})
export class ProductSearch {
  private http = inject(HttpClient);

  query = signal('');

  state = toSignal(
    toObservable(this.query).pipe(
      map((q) => q.trim()),
      debounceTime(300),                 // wait for the user to stop typing
      distinctUntilChanged(),            // ignore "same term again"
      filter((q) => q.length === 0 || q.length >= 2),
      switchMap((q) => {
        if (!q) return of<SearchState>({ status: 'idle' });
        return this.http
          .get<{ products: Product[] }>('https://dummyjson.com/products/search', { params: { q } })
          .pipe(
            map((res): SearchState => ({ status: 'done', items: res.products })),
            startWith<SearchState>({ status: 'loading' }),
            catchError(() => of<SearchState>({ status: 'error', message: 'failed' })),
          );
      }),                                // cancel the stale request when a new term arrives
    ),
    { initialValue: { status: 'idle' } as SearchState },
  );

  items = () => {
    const s = this.state();
    return s.status === 'done' ? s.items : [];
  };
}
```

### Why each piece is there

| Operator | Without it |
|---|---|
| `debounceTime(300)` | a request on every keystroke |
| `distinctUntilChanged()` | duplicate requests for the same term |
| `filter(...)` | a request for one-letter terms |
| `switchMap` | **race condition**: a slow response for "an" can arrive after "angular" and overwrite the right results |
| `catchError` inside `switchMap` | one failed request kills the whole search box forever |
| `startWith(loading)` | no loading state |

## 🧑‍🏫 Senior engineer notes

- Order matters: `debounceTime` **before** `distinctUntilChanged`, so you compare the settled values, not every keystroke.
- `toObservable(signal)` emits asynchronously (after change detection settles), and signals already skip equal values, but keep `distinctUntilChanged` because of the `trim()` step: `"ng"` and `"ng "` are different signal values but the same search.
- `throttleTime` is the cousin of `debounceTime`: emit the **first** value, then ignore for `ms`. Use it for scroll/drag/mousemove where you want regular updates, not "after the user stops".
- Reactive Forms version: replace `toObservable(this.query)` with `this.searchControl.valueChanges`; the rest of the pipe is identical.

---
[⬅️ Previous](12-flattening-operators.md) · [🏠 Index](README.md) · [Next ➡️](14-error-handling.md)
