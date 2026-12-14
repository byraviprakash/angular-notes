# 16. Unsubscribing: `takeUntilDestroyed`, `takeUntil`, `take`, `first`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 6 of 8.

## Do I need to unsubscribe?

| Source | Completes by itself? | Unsubscribe needed? |
|---|---|---|
| `HttpClient` calls | yes, after the response | not for leaks, but still good if the component can be destroyed mid-request (cancels the request) |
| `of`, `from(array)`, `timer(ms)` | yes | no |
| `ActivatedRoute.params/paramMap` | Angular cleans up with the route | usually no, but harmless |
| `interval`, `fromEvent`, `Subject`/`BehaviorSubject`, `router.events`, `valueChanges`, store selectors, websockets | **no** | **yes** |
| `toSignal(...)`, `async` pipe, `rxResource` | handled for you | no |

Rule of thumb: if you call `.subscribe()` in a component on something that doesn't complete, **you** own the cleanup.

## 13. `takeUntilDestroyed()`: the Angular 21 default

### 💻 Code: in the constructor / field initializer (injection context)

```ts
import { Component, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { interval } from 'rxjs';

@Component({ selector: 'app-clock', template: `{{ seconds() }}s` })
export class Clock {
  seconds = signal(0);

  constructor() {
    interval(1000)
      .pipe(takeUntilDestroyed())        // completes when the component is destroyed
      .subscribe((n) => this.seconds.set(n));
  }
}
```

### 💻 Code: outside the injection context (e.g. `ngOnInit`, a click handler)

```ts
import { Component, DestroyRef, inject, OnInit } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class LiveFeed implements OnInit {
  private destroyRef = inject(DestroyRef);

  ngOnInit() {
    this.socket.messages$
      .pipe(takeUntilDestroyed(this.destroyRef))   // pass DestroyRef explicitly
      .subscribe((msg) => this.messages.update((m) => [...m, msg]));
  }
}
```

> Calling `takeUntilDestroyed()` with no argument outside an injection context throws `NG0203`. Pass `this.destroyRef`.

## `takeUntil(notifier$)`: the classic pattern

You'll see this in older code and in non-Angular RxJS. It's still the right tool when the "stop" signal isn't component destruction.

### 💻 Code: drag and drop (stop on mouseup)

```ts
import { fromEvent, map, switchMap, takeUntil } from 'rxjs';

// inside a component constructor (injection context)

const down$ = fromEvent<MouseEvent>(handle, 'mousedown');
const move$ = fromEvent<MouseEvent>(document, 'mousemove');
const up$ = fromEvent<MouseEvent>(document, 'mouseup');

const drag$ = down$.pipe(
  switchMap((start) =>
    move$.pipe(
      map((move) => ({ dx: move.clientX - start.clientX, dy: move.clientY - start.clientY })),
      takeUntil(up$),                // this drag ends at mouseup
    ),
  ),
  takeUntilDestroyed(),              // the whole thing ends with the component
);
```

> Lint rule worth enabling: `rxjs/no-unsafe-takeuntil`. `takeUntil` / `takeUntilDestroyed` should be the **last** operator. If a `switchMap` comes after it, the inner subscription can outlive it.

## `take(n)` and `first()`

- `take(1)`: take one value, then complete. Good for "read once" from a never-completing stream.
- `first()`: like `take(1)` but **errors** with `EmptyError` if the source completes without emitting. `first(predicate)` takes the first matching value.

```ts
this.store.currentUser$.pipe(take(1)).subscribe((u) => this.prefill(u));
```

## 🧑‍🏫 Senior engineer notes

- The cleanest code has **no manual `subscribe()`** at all: use `toSignal()` for things the template shows and `rxResource` for async data. Then there's nothing to unsubscribe. Subscribe manually only for **side effects** (saves, navigation, analytics), and pair it with `takeUntilDestroyed`.
- In services with `providedIn: 'root'` there's no component lifecycle; services live for the whole app. Long-lived streams there are usually intentional.
- The old pattern `private destroy$ = new Subject<void>()` + `ngOnDestroy() { this.destroy$.next(); this.destroy$.complete(); }` is fully replaced by `takeUntilDestroyed()`.

---
[⬅️ Previous](15-combination-operators.md) · [🏠 Index](README.md) · [Next ➡️](17-sharing-and-subjects.md)
