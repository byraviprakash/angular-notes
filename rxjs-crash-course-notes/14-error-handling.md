# 14. Error Handling: `catchError`, `retry`, `finalize`

> 📚 Bonus section (not in the video). Commonly used RxJS in Angular 21, part 4 of 8.

## 10. `catchError`: recover or rethrow

Remember from [section 07](07-subscribe-next-error-complete.md): an `error` **ends** the stream. `catchError` intercepts the error and lets you **replace** the failed stream with another observable.

Three things you can return from `catchError`:

| Return | Effect |
|---|---|
| `of(fallback)` | emit a fallback value, then complete |
| `EMPTY` | complete silently, emit nothing |
| `throwError(() => newError)` | rethrow (often after mapping to a domain error) |

### 💻 Code: service that maps HTTP errors to a friendly message

```ts
import { inject, Injectable } from '@angular/core';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { catchError, Observable, throwError } from 'rxjs';

export class AppError extends Error {}

@Injectable({ providedIn: 'root' })
export class OrdersApi {
  private http = inject(HttpClient);

  getOrders(): Observable<Order[]> {
    return this.http.get<Order[]>('/api/orders').pipe(
      catchError((err: HttpErrorResponse) => {
        const message =
          err.status === 0 ? 'You appear to be offline.'
          : err.status === 401 ? 'Please sign in again.'
          : 'Could not load orders.';
        return throwError(() => new AppError(message));
      }),
    );
  }
}
```

## `retry`: try again, with back-off

### 💻 Code: retry 3 times with exponential back-off, only for server/network errors

```ts
import { HttpErrorResponse } from '@angular/common/http';
import { catchError, of, retry, throwError, timer } from 'rxjs';

this.http.get<Order[]>('/api/orders').pipe(
  retry({
    count: 3,
    delay: (error, retryCount) => {
      const retriable = error instanceof HttpErrorResponse && (error.status === 0 || error.status >= 500);
      if (!retriable) return throwError(() => error);     // don't retry 400/401/404
      return timer(2 ** retryCount * 250);                // 500ms, 1s, 2s
    },
  }),
  catchError(() => of([] as Order[])),                    // final fallback
);
```

> `retryWhen` is deprecated in RxJS 7; use `retry({ count, delay })` like above.

## `finalize`: always clean up

Runs when the stream completes, errors **or is unsubscribed**. Perfect for turning a spinner off.

```ts
this.loading.set(true);
this.api.getOrders().pipe(finalize(() => this.loading.set(false))).subscribe(...);
```

## 🧑‍🏫 Senior engineer notes

- **Where** you put `catchError` decides what survives. On the outer stream of a `switchMap`, the first error completes the whole thing (your search box stops working). Inside the inner observable, only that one request fails. See the pattern in [section 13](13-search-typeahead.md).
- Don't swallow errors silently with `EMPTY` in services. Services should rethrow meaningful errors; components decide what to show.
- For app-wide concerns (auth token refresh, global toasts, logging) use an **HTTP interceptor** (`withInterceptors([...])`) instead of repeating `catchError` in every service.

### 💻 Code: functional interceptor with retry + logging

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, retry, throwError, timer } from 'rxjs';

export const resilienceInterceptor: HttpInterceptorFn = (req, next) => {
  const logger = inject(Logger);
  return next(req).pipe(
    retry({ count: req.method === 'GET' ? 2 : 0, delay: () => timer(500) }), // only retry safe GETs
    catchError((err) => {
      logger.error('HTTP failed', req.url, err);
      return throwError(() => err);
    }),
  );
};

// app.config.ts
// provideHttpClient(withInterceptors([resilienceInterceptor]))
```

---
[⬅️ Previous](13-search-typeahead.md) · [🏠 Index](README.md) · [Next ➡️](15-combination-operators.md)
