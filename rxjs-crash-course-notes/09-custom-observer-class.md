# 09. Custom Observer Class

> ⏱️ Video timestamp: [31:32](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=1892s)

## Idea

The object you pass to `subscribe({ next, error, complete })` can also be an instance of a class that `implements Observer<T>`. The only benefit is **reuse**: the same handling logic in several places. The video itself says this is rare in practice; you just need to recognise it.

### 💻 Code: the reusable observer (⚠️ reconstructed from the video)

**`src/app/custom-observer.ts`**

```ts
import { Observer } from 'rxjs';

export class CustomObserver implements Observer<number> {
  next(data: number): void {
    console.log('next', data);
  }

  error(err: unknown): void {
    console.log('error', err);
  }

  complete(): void {
    console.log('complete');
  }
}
```

**`src/app/app.ts`**

```ts
import { Component } from '@angular/core';
import { from } from 'rxjs';
import { CustomObserver } from './custom-observer';

@Component({ selector: 'app-root', template: `<h1>RxJS course</h1>` })
export class App {
  constructor() {
    const numbers$ = from([1, 2, 3, 4, 5]);
    numbers$.subscribe(new CustomObserver());
    // next 1 … next 5, complete
  }
}
```

`complete` fires because `from(array)` knows the last element and completes after it.

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction (error type):** the video types the error parameter as `string`. In the `Observer<T>` interface it's `error: (err: any) => void`, and in practice an error can be anything (`Error`, `HttpErrorResponse`, a string). Type it as `unknown` and narrow.
- If you want shared behaviour across streams, a **custom operator** is usually the better tool than an observer class, because it stays composable inside `pipe()`:

### 💻 Code: reusable logging as an operator instead of an observer class

```ts
import { MonoTypeOperatorFunction, tap } from 'rxjs';

export function debugLog<T>(label: string): MonoTypeOperatorFunction<T> {
  return tap<T>({
    next: (v) => console.log(`[${label}] next`, v),
    error: (e) => console.error(`[${label}] error`, e),
    complete: () => console.log(`[${label}] complete`),
  });
}

// usage
numbers$.pipe(debugLog('numbers')).subscribe();
```

---
[⬅️ Previous](08-custom-observables.md) · [🏠 Index](README.md) · [Next ➡️](10-sync-vs-async-observables.md)
