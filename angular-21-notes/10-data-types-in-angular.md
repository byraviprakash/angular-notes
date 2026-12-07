# 10. Data Types in Angular

> ⏱️ Video timestamp: [1:39:19](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=5959s)

## TypeScript types in components

- Type a property: `data: number = 20`. Assigning a string later gives a compile error.
- `any` turns off type checking: `data: any = 20` (avoid when possible).
- **Function parameter types**: `updateData(val: number, user: string)`.
- **Return types**: `sum(a: number, b: number): number`.
- **Union types**: `string | number`, or for events `PointerEvent | Event | MouseEvent`.
- Common types: `string`, `number`, `boolean`, `any`, `unknown`, arrays `string[]`, objects, `undefined`/`null`.
- Angular's template checker also checks the types used in templates (e.g. passing a string to a `number` parameter is an error).

### 💻 Code: Data types

_Source: [branch `data-type`](https://github.com/anil-sidhu/angular-21/tree/data-type) of the course repo._

**`src/app/app.html`**

```html
<h1>Data Type</h1>
<h2>{{data}}</h2>
<button (click)="updateData(60,'anil sidhu')" >Update Data</button>
<button (click)="handleEvent($event)" >Click</button>
<input type="text" (change)="handleEvent($event)" >
<div (mouseenter)="handleEvent($event)">
    <h1>Test event</h1>
</div>
```

**`src/app/app.ts`**

```ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  data:any = 20

  updateData(val:number,user:string){
    
    this.data=val
    console.log(user);

    console.log(this.sum(10,20));
    
    
  }

  sum(a:number,b:number):number{
    return a+b
  }

  handleEvent(event:PointerEvent | Event | MouseEvent){
    console.log(event);
    
  }
 
  
}
```

## 🧑‍🏫 Senior engineer notes


- Avoid `any`; it silently switches TypeScript off. If you really don't know the type, use `unknown` and narrow it.
- For events, type the parameter as the specific event (`MouseEvent`, `KeyboardEvent`, `Event`) and cast the target: `(event.target as HTMLInputElement).value`.
- Turn on and keep **`strict: true`** in `tsconfig.json` (the CLI does by default). It catches most beginner bugs at compile time.

---
[⬅️ Previous](09-events-and-click-event-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](11-angular-property-binding.md)
