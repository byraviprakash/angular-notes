# 19. RxJS in Angular 21: Senior Cheat Sheet

> 📚 Bonus section (not in the video). Quick reference for sections 11–18 plus the common mistakes I see in code review.

## "Which operator do I need?"

| I want to… | Use | Section |
|---|---|---|
| transform each value | `map` | [11](11-pipe-map-filter-tap.md) |
| drop some values | `filter` | [11](11-pipe-map-filter-tap.md) |
| log / side effect without changing values | `tap` | [11](11-pipe-map-filter-tap.md) |
| run async work per value, **latest wins** (reads, search) | `switchMap` | [12](12-flattening-operators.md) |
| run async work per value, **in parallel** | `mergeMap` (with a concurrency limit) | [12](12-flattening-operators.md) |
| run async work per value, **in order** (writes) | `concatMap` | [12](12-flattening-operators.md) |
| **ignore** triggers while busy (submit, login) | `exhaustMap` | [12](12-flattening-operators.md) |
| wait until the user stops typing | `debounceTime` | [13](13-search-typeahead.md) |
| skip duplicates | `distinctUntilChanged` | [13](13-search-typeahead.md) |
| recover from an error | `catchError` | [14](14-error-handling.md) |
| retry with back-off | `retry({ count, delay })` | [14](14-error-handling.md) |
| always run cleanup | `finalize` | [14](14-error-handling.md) |
| several HTTP calls in parallel, once | `forkJoin` | [15](15-combination-operators.md) |
| keep several live streams combined | `combineLatest` | [15](15-combination-operators.md) |
| read the current value of another stream on an event | `withLatestFrom` | [15](15-combination-operators.md) |
| stop when the component is destroyed | `takeUntilDestroyed` | [16](16-unsubscribing.md) |
| take just one value | `take(1)` / `first()` | [16](16-unsubscribing.md) |
| avoid duplicate requests / cache | `shareReplay({ bufferSize: 1, refCount: true })` | [17](17-sharing-and-subjects.md) |
| show a stream in the template | `toSignal` | [18](18-rxjs-interop-signals.md) |
| apply operators to a signal | `toObservable` | [18](18-rxjs-interop-signals.md) |
| emit an initial value first | `startWith(x)` | [13](13-search-typeahead.md) |

## Code review red flags

### 💻 Code: ❌ nested subscribe → ✅ flattening operator

```ts
// ❌
this.route.paramMap.subscribe((p) => {
  this.http.get<Product>(`/api/products/${p.get('id')}`).subscribe((prod) => this.product.set(prod));
});

// ✅
product = toSignal(
  this.route.paramMap.pipe(switchMap((p) => this.http.get<Product>(`/api/products/${p.get('id')}`))),
);
```

### 💻 Code: ❌ subscribe and copy into a field → ✅ derive

```ts
// ❌ manual subscription, manual cleanup, zoneless won't re-render a plain field
users: User[] = [];
ngOnInit() { this.api.getUsers().subscribe((u) => (this.users = u)); }

// ✅
users = toSignal(this.api.getUsers(), { initialValue: [] });
```

### 💻 Code: ❌ `catchError` on the outer stream → ✅ inside the inner one

```ts
// ❌ first failed search kills the search box
term$.pipe(switchMap((t) => this.api.search(t)), catchError(() => of([])));

// ✅ only that request fails
term$.pipe(switchMap((t) => this.api.search(t).pipe(catchError(() => of([])))));
```

### Other things I flag

- `switchMap` used for POST/PUT/DELETE → use `concatMap` or `exhaustMap`.
- `subscribe()` on `interval`, `fromEvent`, `valueChanges`, a `Subject`, without `takeUntilDestroyed`.
- `shareReplay(1)` on a never-completing source without `refCount: true`.
- Exposing a `Subject`/`BehaviorSubject` publicly instead of `.asObservable()`.
- `toPromise()` (deprecated; use `lastValueFrom` / `firstValueFrom`).
- `retryWhen`, three-callback `subscribe(next, err, complete)` (both deprecated in RxJS 7).
- `any` on `http.get<any>()` → define an interface.
- Using RxJS for plain synchronous state that should be a `signal` / `computed`.

## Interview one-liners

- **Observable vs Promise?** Lazy, many values, cancellable, operators; promise is eager, one value, not cancellable.
- **Cold vs hot?** Cold starts a new execution per subscriber (HTTP); hot shares one source (Subject, DOM events).
- **switchMap vs mergeMap vs concatMap vs exhaustMap?** Cancel / parallel / queue / ignore.
- **Subject vs BehaviorSubject?** BehaviorSubject needs an initial value and replays the current value to new subscribers.
- **How do you avoid memory leaks?** `toSignal`/`async` pipe, `takeUntilDestroyed`, `take(1)`; avoid manual subscriptions to infinite streams.
- **When RxJS vs signals in Angular 21?** Signals for state, RxJS for async event streams; bridge with `toSignal`/`toObservable`.

---
[⬅️ Previous](18-rxjs-interop-signals.md) · [🏠 Index](README.md)
