# 05. Converting Data Sources to Streams

> ⏱️ Video timestamp: [14:24](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=864s)

The goal: whatever the source (plain data, a promise, a DOM event), turn it into an observable so you can treat everything the same way.

| Source | Function | Emits |
|---|---|---|
| A value (incl. an array as one value) | `of(value)` | once, then completes |
| Each element of an array/iterable | `from(array)` | once per element, then completes |
| A promise | `from(promise)` | the **resolved value** once, then completes (or errors on reject) |
| DOM event | `fromEvent(target, 'click')` | every time the event fires; **never completes** |

### 💻 Code: all three sources (⚠️ reconstructed from the video)

```ts
import { Component } from '@angular/core';
import { from, fromEvent, of } from 'rxjs';

interface User {
  id: string;
  name: string;
  age: number;
}

@Component({ selector: 'app-root', template: `<h1>RxJS course</h1>` })
export class App {
  users: User[] = [
    { id: '1', name: 'John', age: 30 },
    { id: '2', name: 'Jack', age: 30 },
    { id: '3', name: 'Mike', age: 25 },
  ];

  messagePromise = new Promise<string>((resolve) => {
    setTimeout(() => resolve('Promise resolved'), 1000);
  });

  constructor() {
    // 1) Plain data → the whole array once
    const users$ = of(this.users);
    users$.subscribe((users) => console.log('users', users));

    // 2) Promise → the resolved value
    const message$ = from(this.messagePromise);
    message$.subscribe((message) => console.log('message', message));
    // after 1s: message Promise resolved

    // 3) DOM event → a value on every click
    const bodyClick$ = fromEvent<PointerEvent>(document, 'click');
    bodyClick$.subscribe((event) => console.log('event', event));
  }
}
```

### Why `from` and not `of` for promises

`of(promise)` emits the **Promise object itself** (the video shows a `ZoneAwarePromise` in the console). `from(promise)` waits and emits the **resolved value**.

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction (memory leak):** `fromEvent(document, 'click')` **never completes**. Subscribing in a component without unsubscribing keeps the listener alive after the component is destroyed. In Angular 21 always add `takeUntilDestroyed()`:

```ts
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

fromEvent<PointerEvent>(document, 'click')
  .pipe(takeUntilDestroyed())          // valid in constructor / field initializer
  .subscribe((e) => console.log(e.clientX, e.clientY));
```

- ❗ **Correction (Angular 21 console output):** in a zoneless Angular 21 app, `of(promise)` logs a normal `Promise`, not `ZoneAwarePromise`. `ZoneAwarePromise` only appears when `zone.js` is loaded.
- In Angular, prefer template event bindings (`(click)="..."`) or `host: { '(document:click)': 'onClick($event)' }` for simple handlers. Reach for `fromEvent` when you need **stream operators** on the events: `debounceTime` on `scroll`/`resize`, `throttleTime`, `pairwise` for drag, etc.
- The fix to `of` vs `from` with promises is common, but in real Angular code you rarely wrap promises yourself: `HttpClient` already returns observables.
- `from(promise)` is **not lazy**: the promise is already running before anyone subscribes. Use `defer(() => fetch(url))` if you want a promise-based call to start only on subscribe (and re-run per subscriber).

---
[⬅️ Previous](04-of-and-from.md) · [🏠 Index](README.md) · [Next ➡️](06-observables-vs-promises.md)
