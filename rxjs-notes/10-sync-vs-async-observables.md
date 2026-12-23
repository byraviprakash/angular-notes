# 10. Are Observables Asynchronous?

## The common claim

Observables are often said to be asynchronous "exactly like promises", with the advice to **always treat them as asynchronous**. The advice is good. The claim is wrong.

## ❗ Observables are synchronous unless the source is asynchronous

An observable runs its producer **synchronously at the moment you call `subscribe()`**. If the producer emits right away (`of`, `from(array)`, `new Observable` that calls `next` directly, `BehaviorSubject`), the subscriber runs **before the next line of code**. It is only async when the source is async (HTTP, timers, events, promises).

### 💻 Code: prove it

```ts
import { from, of } from 'rxjs';

console.log(1);
from([10, 20]).subscribe({
  next: (v) => console.log('next', v),
  complete: () => console.log('complete'),
});
console.log(2);

// Output:
// 1
// next 10
// next 20
// complete
// 2          ← subscriber ran synchronously, BEFORE this line
```

Compare with a promise, whose `.then` is **always** async (microtask), even if already resolved:

```ts
console.log(1);
Promise.resolve('x').then((v) => console.log('then', v));
console.log(2);

// 1
// 2
// then x     ← after the current code
```

(A synchronous source prints `1`, then all the `next`/`complete` logs, then `2`.)

## The good advice: write code that works either way

Don't write code that reads a variable right after `subscribe()` and expects it to be set:

### 💻 Code: wrong vs right

```ts
// ❌ Relies on timing. Works with of(), breaks with HttpClient.
let user: User | undefined;
this.user$.subscribe((u) => (user = u));
console.log(user?.name);

// ✅ Do the work inside the stream, or expose state as a signal.
this.user$.pipe(map((u) => u.name)).subscribe((name) => console.log(name));

// ✅ Angular 21: let the template read a signal.
user = toSignal(this.user$);                 // Signal<User | undefined>
// template: @if (user(); as u) { {{ u.name }} }
```

## 🧑‍🏫 Senior engineer notes

- There's no `async/await` equivalent for multi-value observables; that's the design. For a single value you can `await firstValueFrom(obs$)` (see [section 06](06-observables-vs-promises.md)). In templates, `toSignal()` or the `async` pipe handle the timing for you.
- You can force async delivery with schedulers: `of(1).pipe(observeOn(asapScheduler))`. You rarely need this; it's mostly for tests and edge cases.
- This sync behaviour is why `BehaviorSubject` and `toSignal(..., { requireSync: true })` work: they rely on getting a value synchronously on subscribe.

---
[⬅️ Previous](09-custom-observer-class.md) · [🏠 Index](README.md) · [Next ➡️](11-pipe-map-filter-tap.md)
