# 12. Angular Signals

> ⏱️ Video timestamp: [2:03:28](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=7408s)

## What is a signal?

A **signal** is a wrapper around a value that **notifies Angular when the value changes**, so only the parts of the UI that use it update. Signals are the base of zoneless change detection in Angular 21.

```ts
import { signal } from '@angular/core';
count = signal(0);        // create
this.count();             // read (call it like a function)
this.count.set(5);        // set a new value
this.count.update(v => v + 1); // update based on old value
```

In the template, read it with `{{count()}}`.

### Normal variable vs signal
In the example, `data` is a plain number and `count` is a signal. The `effect()` runs again **only when a signal it reads changes** (`count()`), not when `data` changes. The effect also resets the count to 0 when it reaches 10.

### 💻 Code: Signal vs normal property

_Source: [branch `signals`](https://github.com/anil-sidhu/angular-21/tree/signals) of the course repo._

**`src/app/app.html`**

```html
<h1>Signals</h1>
<button (click)="updateData()">Update Data</button>
<h2>{{data}}</h2>

<button (click)="updateCount()">Update Count</button>
<h2>Signal : {{count()}}</h2>
```

**`src/app/app.ts`**

```ts
import { Component, effect, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  data =10;
  count= signal(0)

  constructor(){
    effect(()=>{
      // console.log("this is data",this.data);
      console.log("this is count",this.count())
      if(this.count()==10){
        this.count.set(0)
      }
      
    })
  }

  updateData(){
    this.data++
  }

  updateCount(){
    this.count.set(this.count()+1)
  }
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Correction / best practice**: the example **writes to a signal inside an effect** (`this.count.set(0)` when it reaches 10). It works, but the Angular docs discourage it: it can cause extra change-detection cycles or loops. Put the rule where the change happens instead:

```ts
updateCount() {
  this.count.update(c => (c + 1 >= 10 ? 0 : c + 1));
}
```

- `update(fn)` is preferred over `set(this.count() + 1)` because it derives the new value from the current one in one step.
- Signals are **synchronous** and always have a value; Observables (RxJS) are for streams/async events. Interop: `toSignal()` and `toObservable()` from `@angular/core/rxjs-interop`.

---
[⬅️ Previous](11-angular-property-binding.md) · [🏠 Index](README.md) · [Next ➡️](13-types-of-angular-signals.md)
