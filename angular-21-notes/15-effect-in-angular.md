# 15. Effect in Angular

> ⏱️ Video timestamp: [2:24:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=8678s)

## effect()

- An effect is a function that **runs whenever a signal it reads changes** (and once at start).
- Create effects in the **constructor** (they need an injection context).
- You can have **multiple effects**; each tracks only its own signals. Changing `fruit` runs only the second effect.
- Typical use: logging, syncing to `localStorage`, changing non-signal values like `color` here.
- The example changes the speed text color: green below 80, orange 80–119, red 120+. `[style.color]="color"` applies it.

### 💻 Code: Effects: speed meter and fruit

_Source: [branch `effects`](https://github.com/anil-sidhu/angular-21/tree/effects) of the course repo._

**`src/app/app.html`**

```html
<h1>Effects</h1>
<h2 [style.color]="color" >{{speed()}}</h2>
<button (click)="increaseSpeed()" >Increase Speed</button>
<hr />
<h2>{{fruit()}}</h2>
<button (click)="changeFruit()" >Change fruit</button>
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
  speed=signal(0);
  fruit=signal('apple')
  color="black"

  constructor(){
    effect(()=>{
      if(this.speed()>0 && this.speed()<80){
        this.color='green'
      }
      if(this.speed()>=80 && this.speed()<120){
        this.color='orange'
      }
      if(this.speed()>=120 ){
        this.color='red'
        
      }
    console.log("speed :",this.speed());
   
      
    })
    effect(()=>{
      console.log(this.fruit());
      
    })
  }

  increaseSpeed(){
    this.speed.set(this.speed()+10)
  }

  changeFruit(){
    this.fruit.set('banana')
  }
}
```

### Extra in the repo: an effect that reads no signal
A small commit later in the repo (after the pipes lesson) shows an effect that reads **no** signal. It runs only once, even when `count` changes, because effects track only the signals they read.

### 💻 Code: Effect without dependencies

_Source: [commit `2b2cef6`](https://github.com/anil-sidhu/angular-21/commit/2b2cef6) of the course repo._

**`src/app/app.html`**

```html
<h1>{{count()}}</h1>
<button (click)="count.set(count()+1)" >Update</button>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, effect, signal } from '@angular/core';
@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
count=signal(0)
constructor(){
  effect(()=>{
    console.log("count val is :");
    
  })
}
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Better pattern**: the speed colour is *derived state*, so it should be a `computed`, not an effect writing a plain field. Writing a non-signal field from an effect is fragile under OnPush/zoneless change detection.

```ts
speed = signal(0);
color = computed(() => {
  const s = this.speed();
  if (s >= 120) return 'red';
  if (s >= 80) return 'orange';
  if (s > 0) return 'green';
  return 'black';
});
```

```html
<h2 [style.color]="color()">{{speed()}}</h2>
```

- Effects run **asynchronously** (during change detection), not immediately after `set()`.
- Effects created in a component are destroyed with the component. If you create one outside an injection context, pass `{ injector }`.

---
[⬅️ Previous](14-computed-signals-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](16-angular-signals-data-types.md)
