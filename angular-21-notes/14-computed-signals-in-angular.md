# 14. Computed Signals in Angular

> ⏱️ Video timestamp: [2:15:40](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=8140s)

## computed()

- `area = computed(() => this.height() * this.width())`
- A computed signal **automatically recalculates** when any signal it reads (`height`, `width`) changes.
- It is **read-only**: you can't call `area.set()`.
- It is **lazy and memoized**: it only recalculates when read *and* a dependency changed.
- With a plain variable (`this.area = this.height * this.width`) you'd have to recalculate manually every time (see the commented line).

### 💻 Code: Computed area

_Source: [branch `computed-signals`](https://github.com/anil-sidhu/angular-21/tree/computed-signals) of the course repo._

**`src/app/app.html`**

```html
<h1>Computed Signals</h1>
<h1>Area :{{area()}}</h1>
<!-- <h2>Height : {{height()}}</h2> -->

<button (click)="handleHeight()" >Update Height</button>
```

**`src/app/app.ts`**

```ts
import { Component, computed, effect, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
height= signal(100);
width=signal(20);
area= computed(()=> this.height()*this.width())
constructor(){
  effect(()=>{
    // console.log("area is :", this.area());
    console.log("is updating?");
  
  })
}

handleHeight(){
  this.height.set(this.height()+10)
  // this.area= this.height*this.width;
}

}
```

## 🧑‍🏫 Senior engineer notes


- Computed signals must be **pure**: no side effects, no `set()` calls inside, just return a value.
- Dependencies are tracked dynamically: only signals actually *read* during the last run are dependencies. If a branch (`if`) skips reading a signal, changes to that signal won't recompute it, which is correct and efficient.
- The effect in the example logs `"is updating?"` but reads no signal, so it runs **only once**. That's a nice demo of dependency tracking.

---
[⬅️ Previous](13-types-of-angular-signals.md) · [🏠 Index](README.md) · [Next ➡️](15-effect-in-angular.md)
