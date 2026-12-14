# 08. Custom Observables with `new Observable`

> ⏱️ Video timestamp: [28:01](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=1681s)

## How `of` and `from` work under the hood

`new Observable(subscriber => { ... })` takes a function that runs **each time someone subscribes**. Inside it you push values with `subscriber.next()`, and finish with `subscriber.complete()` or `subscriber.error()`.

### 💻 Code: manual emits and completion (⚠️ reconstructed from the video)

```ts
import { Observable } from 'rxjs';

const users$ = new Observable<number>((observer) => {
  observer.next(1);
  observer.next(2);
  observer.next(3);
  observer.next(4);
  observer.complete();
  observer.next(5);           // ignored: the stream is already complete
});

users$.subscribe({
  next: (value) => console.log('users', value),
  complete: () => console.log('completed'),
});
// users 1, users 2, users 3, users 4, completed
```

### 💻 Code: re-implementing `of` and `from`

```ts
interface User { id: string; name: string; age: number; }

const users: User[] = [
  { id: '1', name: 'John', age: 30 },
  { id: '2', name: 'Jack', age: 30 },
  { id: '3', name: 'Mike', age: 25 },
];

// like of(users): one emission (the array)
const usersOf$ = new Observable<User[]>((subscriber) => {
  subscriber.next(users);
  subscriber.complete();
});

// like from(users): one emission per user
const usersFrom$ = new Observable<User>((subscriber) => {
  users.forEach((user) => subscriber.next(user));
  subscriber.complete();
});
```

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction (missing teardown):** the video's custom observables don't return a cleanup function. That's fine for sync data, but any custom observable that starts something (a timer, a listener, a socket) **must return a teardown function**. RxJS calls it on `unsubscribe`, `complete` or `error`. Without it you leak.

### 💻 Code: a correct custom observable with teardown

```ts
import { Observable } from 'rxjs';

function ticker(ms: number): Observable<number> {
  return new Observable<number>((subscriber) => {
    let count = 0;
    const id = setInterval(() => subscriber.next(count++), ms);

    // teardown: runs on unsubscribe / complete / error
    return () => {
      clearInterval(id);
      console.log('ticker cleaned up');
    };
  });
}

const sub = ticker(1000).subscribe((n) => console.log(n));
setTimeout(() => sub.unsubscribe(), 3500); // 0, 1, 2, then "ticker cleaned up"
```

### 💻 Code: a real-world custom observable (ResizeObserver)

```ts
import { ElementRef } from '@angular/core';
import { Observable } from 'rxjs';

export function elementSize$(el: ElementRef<HTMLElement>) {
  return new Observable<DOMRectReadOnly>((subscriber) => {
    const ro = new ResizeObserver((entries) => subscriber.next(entries[0].contentRect));
    ro.observe(el.nativeElement);
    return () => ro.disconnect();
  });
}
```

- ❗ **Correction (observer methods):** the video lists the observer's methods as next, error, complete *or unsubscribe*. The `Subscriber` you receive inside `new Observable` has `next`, `error`, `complete`, plus `closed` and `add()`. `unsubscribe()` is normally called on the **`Subscription`** returned by `subscribe()`, by the consumer, not by the producer.
- Before writing `new Observable`, check whether a creation function already exists: `timer`, `interval`, `fromEvent`, `defer`, `EMPTY`, `throwError(() => err)`. Custom observables are for wrapping non-RxJS APIs.

---
[⬅️ Previous](07-subscribe-next-error-complete.md) · [🏠 Index](README.md) · [Next ➡️](09-custom-observer-class.md)
