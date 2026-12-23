# RxJS Notes (Angular 21)

Section-by-section notes on RxJS, using Angular as the playground. One file per section.

Sections 1–10 cover the core concepts. Sections 11–19 cover the RxJS operators and patterns you'll use most in real Angular 21 apps, plus the signals interop.

## About these notes

- **❗** marks a common mistake or misconception. The fix is explained right there.
- Every section ends with **🧑‍🏫 Senior engineer notes**: best practices, pitfalls, and interview angles.
- Library versions: Angular 21, RxJS 7.8.

## Contents

### Part 1: Core concepts

| # | Section |
|---|---|
| 01 | [Introduction and Tooling](01-introduction-and-tooling.md) |
| 02 | [Project Setup](02-project-setup.md) |
| 03 | [Observable and Observer](03-observable-and-observer.md) |
| 04 | [`of` and `from`](04-of-and-from.md) |
| 05 | [Converting Data Sources to Streams](05-converting-data-sources-to-streams.md) |
| 06 | [Observables vs Promises](06-observables-vs-promises.md) |
| 07 | [Subscribe with `next`, `error` and `complete`](07-subscribe-next-error-complete.md) |
| 08 | [Custom Observables with `new Observable`](08-custom-observables.md) |
| 09 | [Custom Observer Class](09-custom-observer-class.md) |
| 10 | [Are Observables Asynchronous?](10-sync-vs-async-observables.md) |

### Part 2: Commonly used RxJS in Angular 21

| # | Section | Covers |
|---|---|---|
| 11 | [`pipe`, `map`, `filter`, `tap`](11-pipe-map-filter-tap.md) | operators 1–3 |
| 12 | [Flattening operators](12-flattening-operators.md) | 4 `switchMap`, 5 `mergeMap`, 6 `concatMap`, 7 `exhaustMap` |
| 13 | [Search-as-you-type](13-search-typeahead.md) | 8 `debounceTime`, 9 `distinctUntilChanged`, `startWith` |
| 14 | [Error handling](14-error-handling.md) | 10 `catchError`, `retry`, `finalize`, interceptors |
| 15 | [Combining streams](15-combination-operators.md) | 11 `forkJoin`, 12 `combineLatest`, `withLatestFrom` |
| 16 | [Unsubscribing](16-unsubscribing.md) | 13 `takeUntilDestroyed`, `takeUntil`, `take`, `first` |
| 17 | [Sharing and Subjects](17-sharing-and-subjects.md) | 14 `shareReplay`, `Subject`, `BehaviorSubject` |
| 18 | [RxJS ↔ Signals](18-rxjs-interop-signals.md) | 15 `toSignal`, 16 `toObservable`, `rxResource`, `outputFromObservable` |
| 19 | [Senior cheat sheet](19-rxjs-cheatsheet.md) | "which operator?" table, code review red flags, interview one-liners |

## ❗ Common mistakes at a glance

| Section | Common mistake | Actually |
|---|---|---|
| 03 | An observable "holds data" and notifies subscribers | That's a Subject. A plain observable is lazy and runs **separately for each subscriber** |
| 04 | `of` / `from` are "operators" | They're **creation functions**; operators go in `pipe()` |
| 05 | No cleanup for `fromEvent` | `fromEvent` never completes. Add `takeUntilDestroyed()` or you leak |
| 06 | `firstValueFrom` replaces `toPromise` | The exact equivalent is **`lastValueFrom`**; `firstValueFrom` takes the first value |
| 06 | Using promises in Angular is an anti-pattern | Too strong. Promises are fine for one-shot work; the anti-pattern is converting **multi-value** streams |
| 07 | `complete` didn't run because streams "never complete by default" | It didn't run because the promise **rejected**: a stream ends with error **or** complete, never both. Many sources complete on their own |
| 08 | Custom observable without teardown | Return a cleanup function when you start timers/listeners |
| 09 | Observer `error` param typed as `string` | It can be anything; type as `unknown` |
| 10 | Observables are asynchronous like promises | Observables are **synchronous** unless the source is async |
| 02, 04 | Assign values to plain class fields in `subscribe` | Angular 21 apps are zoneless by default; use **signals** / `toSignal` so the view updates after async emissions |
