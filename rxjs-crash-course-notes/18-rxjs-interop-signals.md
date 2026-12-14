# 18. RxJS ↔ Signals: `toSignal`, `toObservable`, `rxResource`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 8 of 8. All functions here come from `@angular/core/rxjs-interop`.

## Who does what in Angular 21

| | Signals | RxJS |
|---|---|---|
| Best at | **state**: current value, derived values, what the template reads | **events over time**: cancellation, debouncing, retries, combining async sources |
| Sync/async | always synchronous, always has a value | sync or async, 0..∞ values |
| Cleanup | automatic | you manage it (or let interop do it) |

The interop functions are the bridge.

| API | Status in Angular 21 | Purpose |
|---|---|---|
| `toSignal(obs$)` | stable | Observable → Signal (subscribes + auto-unsubscribes) |
| `toObservable(sig)` | stable | Signal → Observable (to use RxJS operators on signal changes) |
| `takeUntilDestroyed()` | stable | complete on destroy ([section 16](16-unsubscribing.md)) |
| `outputFromObservable(obs$)` / `outputToObservable(ref)` | stable | bridge component outputs and observables |
| `rxResource({ params, stream })` | experimental | async data as a resource (value / isLoading / error / reload) with an Observable loader |
| `pendingUntilEvent()` | developer preview | keep SSR from serializing until the stream emits |

## 15. `toSignal`: render a stream in the template

### 💻 Code: the options you'll actually use

```ts
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { interval, map } from 'rxjs';

@Component({
  selector: 'app-demo',
  template: `
    <p>Tick: {{ tick() }}</p>
    <p>User: {{ user()?.name ?? 'loading…' }}</p>
    <p>Online: {{ online() }}</p>
  `,
})
export class Demo {
  private api = inject(UserApi);
  private auth = inject(AuthStore); // exposes currentUser$: BehaviorSubject-backed observable

  // 1) initialValue → Signal<number> (no undefined)
  tick = toSignal(interval(1000), { initialValue: 0 });

  // 2) no initial value → Signal<User | undefined> until the first emission
  user = toSignal(this.api.getMe());

  // 3) requireSync → the source MUST emit synchronously on subscribe (BehaviorSubject, startWith)
  online = toSignal(
    this.auth.currentUser$.pipe(map((u) => !!u)),
    { requireSync: true },
  ); // Signal<boolean>, no undefined in the type
}
```

Rules to remember:

- Call `toSignal` in an **injection context** (field initializer or constructor). Elsewhere, pass `{ injector }`.
- It **subscribes immediately** (not lazily) and unsubscribes when the component/service is destroyed.
- If the observable **errors**, reading the signal **throws**. Handle errors in the pipe (`catchError`) before converting.
- Don't call `toSignal` inside a method or a `computed()`; each call creates a new subscription.

## 16. `toObservable`: use RxJS operators on a signal

### 💻 Code: a signal input drives a debounced, cancellable fetch

```ts
import { Component, inject, input } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs';

@Component({
  selector: 'app-user-card',
  template: `@if (user(); as u) { <h3>{{ u.name }}</h3> }`,
})
export class UserCard {
  private api = inject(UserApi);
  userId = input.required<number>();

  user = toSignal(
    toObservable(this.userId).pipe(
      distinctUntilChanged(),
      debounceTime(100),
      switchMap((id) => this.api.getUser(id)),
    ),
  );
}
```

`toObservable` emits the current value first, then each **settled** change (it's driven by an `effect`, so it emits asynchronously and coalesces several synchronous `set()` calls into one emission).

## `rxResource`: the shortest version of the pattern above

### 💻 Code

```ts
import { Component, inject, input } from '@angular/core';
import { rxResource } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-user-card',
  template: `
    @if (user.isLoading()) { <p>Loading…</p> }
    @else if (user.error()) { <p>Failed. <button (click)="user.reload()">Retry</button></p> }
    @else if (user.hasValue()) { <h3>{{ user.value().name }}</h3> }
  `,
})
export class UserCard {
  private api = inject(UserApi);
  userId = input.required<number>();

  user = rxResource({
    params: () => ({ id: this.userId() }),          // re-runs when userId changes
    stream: ({ params }) => this.api.getUser(params.id), // previous request is cancelled (switchMap semantics)
  });
}
```

You get `value()`, `isLoading()`, `error()`, `hasValue()`, `status()` and `reload()` for free. It's **experimental** in Angular 21, so the API may still change; for production code some teams stick to `toSignal` + `switchMap` until it's stable.

## `outputFromObservable`: expose a stream as a component output

### 💻 Code

```ts
import { Component } from '@angular/core';
import { outputFromObservable } from '@angular/core/rxjs-interop';
import { Subject, debounceTime } from 'rxjs';

@Component({
  selector: 'app-search-box',
  template: `<input (input)="typed$.next($any($event.target).value)" />`,
})
export class SearchBox {
  protected typed$ = new Subject<string>();
  search = outputFromObservable(this.typed$.pipe(debounceTime(300))); // (search)="onSearch($event)"
}
```

## 🧑‍🏫 Senior engineer notes

- Decision rule: if it's a **value the UI shows**, end with a signal. If it's **"something happened, react with async work"**, model it as a stream and convert at the edge with `toSignal`.
- Don't bounce back and forth (`toSignal(toObservable(toSignal(...)))`). Each hop adds a tick of async delay and makes debugging harder.
- `toSignal` replaces the `async` pipe in new code: no `| async`, no `null` initial value, works in `computed()`.
- Avoid using an `effect()` to call `.subscribe()` or `.next()` in response to a signal. `toObservable` or `rxResource` express the same thing declaratively and handle cleanup.

---
[⬅️ Previous](17-sharing-and-subjects.md) · [🏠 Index](README.md) · [Next ➡️](19-rxjs-cheatsheet.md)
