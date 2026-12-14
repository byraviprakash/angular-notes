# 03. Observable and Observer

> ⏱️ Video timestamp: [7:32](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=452s)

## The core pattern

```
 Data provider          Observable                Observers (subscribers)
 (API, array,   ──►   (stream of values)   ──►   subscriber A: next(value)
  DOM event,                                      subscriber B: next(value)
  timer...)                                       ...
```

- **Data provider**: anything that produces values. An HTTP response, a local array, a click, a timer, a WebSocket.
- **Observable**: a *stream* that delivers those values over time.
- **Observer / subscriber**: the code that reacts to each value. You attach it with `.subscribe()`.
- Every time the observable emits, **each subscriber is notified**.
- The pattern is identical whether the source is synchronous (an array) or asynchronous (an HTTP call). That uniformity is the whole point of RxJS.

## The three notifications

An observable can send three kinds of notifications to an observer:

| Notification | How many times | Meaning |
|---|---|---|
| `next(value)` | 0..∞ | A new value |
| `error(err)` | 0 or 1 | Something failed; **the stream is over** |
| `complete()` | 0 or 1 | No more values; **the stream is over** |

After `error` **or** `complete`, nothing more is delivered. A stream never gets both.

### 💻 Code: the smallest possible example

```ts
import { Observable } from 'rxjs';

const numbers$ = new Observable<number>((observer) => {
  observer.next(1);
  observer.next(2);
  observer.complete();
});

numbers$.subscribe({
  next: (n) => console.log('value', n),
  complete: () => console.log('done'),
});
// value 1
// value 2
// done
```

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction / nuance:** the video describes the observable as something that "has data inside" and notifies subscribers "when it gets new data". That describes a **Subject** (a hot, shared source). A plain `Observable` is closer to a **function**: it does nothing until you subscribe, and **each subscriber gets its own independent execution**. Example: two subscribers to `http.get(...)` cause **two** HTTP requests. Remember this; it explains `shareReplay` in [section 17](17-sharing-and-subjects.md).
- Mental model that works in interviews: *Promise = one future value, eager. Observable = zero to many values over time, lazy, cancellable.*

---
[⬅️ Previous](02-project-setup.md) · [🏠 Index](README.md) · [Next ➡️](04-of-and-from.md)
