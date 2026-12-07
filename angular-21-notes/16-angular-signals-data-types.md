# 16. Angular Signals Data Types

> ⏱️ Video timestamp: [2:36:17](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=9377s)

## Typing signals

- `WritableSignal<T>` – type of a signal created with `signal()`.
- `Signal<T>` – read-only type (e.g. a `computed()`).
- Generic on creation: `signal<string>("anil")`.
- Arrays: `WritableSignal<string[]>`; add an item immutably with `update`:
  `this.users.update(item => [...item, 'bruce'])`.

```ts
import { Signal, WritableSignal, signal, computed } from '@angular/core';
```

### 💻 Code: Signal data types

_Source: [branch `signals-data-type`](https://github.com/anil-sidhu/angular-21/tree/signals-data-type) of the course repo._

**`src/app/app.html`**

```html
<h1>Signals Data Type</h1>
<button (click)="handleData()" >Show Updated Users</button>
```

**`src/app/app.ts`**

```ts
import { Component, computed, effect, Signal, signal, WritableSignal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  data:WritableSignal<string > = signal<string>("anil");
  users:WritableSignal<string[]>= signal(['anil','sidhu','peter'])
  speed:Signal<number> = computed<number>(()=>90)

  handleData(){
    this.data.set("Sidhu")
    this.users.update((item)=>[...item,'bruce'])
    console.log(this.users());
    
  
  }
}
```

### Extra in the repo: Counter app with signals
This small project (branch `counter-app-with-signal`) uses `update()` for increment/decrement and `set(0)` for reset.

### 💻 Code: Counter app

_Source: [branch `counter-app-with-signal`](https://github.com/anil-sidhu/angular-21/tree/counter-app-with-signal) of the course repo._

**`src/app/app.css`**

```css
.counter-card {
  width: 280px;
  margin: 60px auto;
  padding: 24px;
  text-align: center;
  border-radius: 12px;
  background: #ffffff;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
  font-family: Arial, sans-serif;
}

.counter-card h2 {
  margin-bottom: 20px;
  color: #333;
}

.count {
  font-size: 48px;
  font-weight: bold;
  margin-bottom: 20px;
  color: #1976d2;
}

.buttons {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

button {
  flex: 1;
  padding: 10px;
  font-size: 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  background: #1976d2;
  color: #fff;
  transition: background 0.2s ease;
}

button:hover {
  background: #125aa0;
}

button:nth-child(2) {
  background: #9e9e9e;
}

button:nth-child(2):hover {
  background: #7d7d7d;
}
```

**`src/app/app.html`**

```html
<div class="counter-card">
  <h2>Counter App</h2>
  <div class="count">
    {{counter()}}
  </div>
  <div class="buttons">
    <button (click)="decrement()">-</button>
    <button (click)="reset()" >reset</button>
    <button (click)="increment()">+</button>
  </div>
</div>
```

**`src/app/app.ts`**

```ts
import { Component, computed, effect, Signal, signal, WritableSignal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 
  counter:WritableSignal<number>=signal<number>(0)

  increment(){
    this.counter.update((val)=>val+1)
  }
  decrement(){
    if(this.counter()>0){
    this.counter.update((val)=>val-1)
    }
  }
   reset(){
    this.counter.set(0)
  }

  
}
```

## 🧑‍🏫 Senior engineer notes


- Usually you don't need to write `WritableSignal<string>`; TypeScript **infers** it from `signal("anil")`. Add explicit generics when the initial value doesn't describe the full type: `signal<User | null>(null)`, `signal<string[]>([])`.
- **Never mutate** arrays/objects inside a signal (`this.users().push('x')`). The signal won't notify because the reference didn't change. Always create a new array/object with `update(list => [...list, x])`.
- Expose read-only views from services: `readonly count = this._count.asReadonly();`.

---
[⬅️ Previous](15-effect-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](17-get-and-set-values-with-input-fields.md)
