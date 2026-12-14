# 15. Combining Streams: `forkJoin`, `combineLatest`, `withLatestFrom`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 5 of 8.

| Function | Emits | Waits for | Use for |
|---|---|---|---|
| `forkJoin` | **once**, the last value of each | **all to complete** | parallel one-shot HTTP calls (like `Promise.all`) |
| `combineLatest` | every time **any** input emits (after each has emitted at least once) | each to emit once | combining live state: filters + data, params + query params |
| `withLatestFrom` | when the **main** stream emits, attaching the latest of the others | the others to have emitted | "on click, read the current value of X" |
| `merge` | every value from every input, as-is | nothing | several event sources → one handler |
| `zip` | pairs values by index | one from each | rare; pairing request/response by order |

## 11. `forkJoin`: load a dashboard in parallel

### 💻 Code

```ts
import { Component, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { rxResource } from '@angular/core/rxjs-interop';
import { forkJoin } from 'rxjs';

@Component({
  selector: 'app-dashboard',
  template: `
    @if (dashboard.hasValue()) {
      @let d = dashboard.value();
      <h2>Hello {{ d.user.name }}</h2>
      <p>{{ d.orders.length }} orders · {{ d.notifications.length }} notifications</p>
    } @else if (dashboard.error()) {
      <p>Couldn't load the dashboard.</p>
    } @else {
      <p>Loading…</p>
    }
  `,
})
export class Dashboard {
  private http = inject(HttpClient);

  dashboard = rxResource({
    stream: () =>
      forkJoin({                                   // object form → typed, named result
        user: this.http.get<User>('/api/me'),
        orders: this.http.get<Order[]>('/api/orders'),
        notifications: this.http.get<Notification[]>('/api/notifications'),
      }),
  });
}
```

> `rxResource` is still marked **experimental** in Angular 21 (fine for learning; see [section 18](18-rxjs-interop-signals.md)). The classic alternative is `toSignal(forkJoin({...}))` or subscribing and setting signals.

> ⚠️ `forkJoin` pitfalls: (1) if **any** input errors, the whole thing errors (add `catchError` per input if partial data is OK); (2) if any input **never completes** (e.g. a `BehaviorSubject`, `valueChanges`), `forkJoin` never emits; (3) if any input completes **without** emitting, `forkJoin` completes with no value.

## 12. `combineLatest`: filters + data

### 💻 Code: client-side filtering of a list by two controls

```ts
import { Component, inject } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { toSignal } from '@angular/core/rxjs-interop';
import { combineLatest, map, startWith } from 'rxjs';

@Component({
  selector: 'app-employee-list',
  imports: [ReactiveFormsModule],
  template: `
    <input [formControl]="search" placeholder="Name" />
    <select [formControl]="dept">
      <option value="">All</option><option>Engineering</option><option>Sales</option>
    </select>
    @for (e of visible(); track e.id) { <li>{{ e.name }} ({{ e.dept }})</li> }
  `,
})
export class EmployeeList {
  private api = inject(EmployeeApi);

  search = new FormControl('', { nonNullable: true });
  dept = new FormControl('', { nonNullable: true });

  visible = toSignal(
    combineLatest([
      this.api.getAll(),                                        // Observable<Employee[]>
      this.search.valueChanges.pipe(startWith(this.search.value)),
      this.dept.valueChanges.pipe(startWith(this.dept.value)),
    ]).pipe(
      map(([employees, term, dept]) =>
        employees.filter(
          (e) => e.name.toLowerCase().includes(term.toLowerCase()) && (!dept || e.dept === dept),
        ),
      ),
    ),
    { initialValue: [] },
  );
}
```

> The `startWith` calls matter: `combineLatest` emits nothing until **every** input has emitted once, and `valueChanges` doesn't emit the initial value.
>
> In Angular 21, if all three inputs were signals, you'd just write a `computed()`. Use `combineLatest` when the inputs are genuinely streams.

## `withLatestFrom`: read current state on an event

### 💻 Code

```ts
this.saveClick$.pipe(
  withLatestFrom(this.store.selectedCart$),           // read, don't react to cart changes
  concatMap(([, cart]) => this.http.post('/api/checkout', cart)),
  takeUntilDestroyed(),
).subscribe();
```

## 🧑‍🏫 Senior engineer notes

- `forkJoin` = "all of these, once". `combineLatest` = "keep these in sync forever". Mixing them up is the #1 combination bug.
- Prefer the **object form** (`forkJoin({ a, b })`, `combineLatest({ a, b })`) over arrays. Named results beat `res[2]`.
- `combineLatest` with many fast inputs can emit a lot; add `debounceTime(0)` or `auditTime(0)` if it triggers expensive work for every intermediate combination.

---
[⬅️ Previous](14-error-handling.md) · [🏠 Index](README.md) · [Next ➡️](16-unsubscribing.md)
