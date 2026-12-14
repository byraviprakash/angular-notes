# 04. `of` and `from`

> ⏱️ Video timestamp: [9:08](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=548s)

## `of(value)`: emit the value as-is

`of([1, 2, 3, 4, 5])` creates an `Observable<number[]>` that emits **one** value (the whole array) and then completes.

## `from(iterable | promise)`: emit item by item

`from([1, 2, 3, 4, 5])` creates an `Observable<number>` that emits **five** values (1, then 2 … then 5) and then completes.

## Naming convention

End observable variable names with `$` (`numbers$`, `users$`). It's a convention, not a rule, but it makes streams obvious at a glance.

### 💻 Code: `of` vs `from` (as shown in the video, in Angular 21 file names)

**`src/app/app.ts`**

```ts
import { Component } from '@angular/core';
import { from, of } from 'rxjs';

@Component({
  selector: 'app-root',
  templateUrl: './app.html',
})
export class App {
  data = 0;

  constructor() {
    const numbersOf$ = of([1, 2, 3, 4, 5]);
    numbersOf$.subscribe((data) => console.log('of subscriber', data));
    // of subscriber [1, 2, 3, 4, 5]   ← ONE emission

    const numbers$ = from([1, 2, 3, 4, 5]);
    numbers$.subscribe((data) => {
      console.log('from subscriber', data); // 1, 2, 3, 4, 5  ← FIVE emissions
      this.data = data;
    });
  }
}
```

**`src/app/app.html`**

```html
<h1>RxJS course</h1>
<p>Last value: {{ data }}</p>  <!-- shows 5 -->
```

The page shows **5** because all five values arrive (synchronously) and the last one wins.

### 💻 Code: the Angular 21 way (signal for template state)

```ts
import { Component, signal } from '@angular/core';
import { from } from 'rxjs';

@Component({
  selector: 'app-root',
  template: `<p>Last value: {{ data() }}</p>`,
})
export class App {
  data = signal(0);

  constructor() {
    from([1, 2, 3, 4, 5]).subscribe((n) => this.data.set(n));
  }
}
```

Even shorter, with `toSignal` (see [section 18](18-rxjs-interop-signals.md)):

```ts
data = toSignal(from([1, 2, 3, 4, 5]), { initialValue: 0 });
```

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction (terminology):** the video calls `of` and `from` "operators". They are **creation functions**. "Operators" in RxJS usually means **pipeable operators** that go inside `.pipe()` (`map`, `filter`, `switchMap`…). Interviewers notice this difference.
- ❗ **Correction (why the plain field works here):** the plain `data = 0` field renders 5 only because `from([...])` emits **synchronously inside the constructor**, before Angular's first render. If the source were async (HTTP, timer, click), a zoneless Angular 21 app would not re-render after `this.data = ...`. Use a signal.
- The video mentions `learnrxjs.io` as friendlier than the official docs. It's a good learning site, but some pages are old; **rxjs.dev** is the source of truth for current (RxJS 7.8) signatures and deprecations.
- `from` also accepts promises, iterables (`Set`, `Map`, generators) and other observable-like objects. Strings are iterable too: `from('abc')` emits `'a'`, `'b'`, `'c'`, which surprises people.

---
[⬅️ Previous](03-observable-and-observer.md) · [🏠 Index](README.md) · [Next ➡️](05-converting-data-sources-to-streams.md)
