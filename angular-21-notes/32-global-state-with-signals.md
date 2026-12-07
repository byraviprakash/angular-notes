# 32. Global State with Signals

> ⏱️ Video timestamp: [5:08:05](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=18485s)

## Shared state with a service + signals

- Create a store service: `ng g s store/counter`.
- `@Injectable({ providedIn: 'root' })` makes **one shared instance** (singleton) for the whole app.
- Put a `signal` and methods (`increment`, `decrement`, `reset`) in the service.
- Inject it into any component (`constructor(public state: Counter){}`) and use it in templates: `{{state.count()}}`.
- Two unrelated components (`DisplayCount`, `ControlCount`) share the same count with no `@Input`/`@Output`.

### 💻 Code: Global counter store

_Source: [branch `global-store`](https://github.com/anil-sidhu/angular-21/tree/global-store) of the course repo._

**`src/app/app.html`**

```html
<h1>Global Store with Signal</h1>
<app-display-count></app-display-count>
<hr />
<app-control-count></app-control-count>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component } from '@angular/core';
import { DisplayCount } from './display-count/display-count';
import { ControlCount } from './control-count/control-count';

@Component({
  selector: 'app-root',
  imports: [CommonModule,DisplayCount,ControlCount],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {

}
```

**`src/app/control-count/control-count.html`**

```html
<button (click)="state.decrement()" >Decrement</button>
<button (click)="state.increment()">Increment</button>
```

**`src/app/control-count/control-count.ts`**

```ts
import { Component } from '@angular/core';
import { Counter } from '../store/counter';

@Component({
  selector: 'app-control-count',
  imports: [],
  templateUrl: './control-count.html',
  styleUrl: './control-count.css',
})
export class ControlCount {
  
constructor(public state:Counter){}
}
```

**`src/app/display-count/display-count.html`**

```html
<h3>{{state.count()}}</h3>
<button (click)="state.reset()" >Reset</button>
```

**`src/app/display-count/display-count.ts`**

```ts
import { Component } from '@angular/core';
import { Counter } from '../store/counter';

@Component({
  selector: 'app-display-count',
  imports: [],
  templateUrl: './display-count.html',
  styleUrl: './display-count.css',
})
export class DisplayCount {
constructor(public state:Counter){}
}
```

**`src/app/store/counter.ts`**

```ts
import { Injectable, signal } from '@angular/core';

@Injectable({
  providedIn: 'root',
})

export class Counter {
  count = signal(10)

  decrement() {
    this.count.update((c) => c - 1)
  }

  increment() {
    this.count.update((c) => c +1)
  }
  reset() {
    this.count.set(0)
  }
}
```

## 🧑‍🏫 Senior engineer notes


- Prefer the **`inject()` function** over constructor injection in modern Angular: `state = inject(Counter);`. It's shorter, works in field initializers and functions, and is what the official docs use now.
- Don't expose writable signals publicly from a store. Keep `private _count = signal(0)` and expose `readonly count = this._count.asReadonly()`, so only the store's methods can change state.
- For bigger apps, look at **NgRx SignalStore** (`@ngrx/signals`), which formalises this exact pattern.

---
[⬅️ Previous](31-pass-data-from-child-to-parent-component.md) · [🏠 Index](README.md) · [Next ➡️](33-to-do-app-in-angular-with-signals.md)
