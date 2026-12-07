# 22. Two-Way Data Binding

> ⏱️ Video timestamp: [3:37:45](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=13065s)

## Two-way binding

Two-way binding = **property binding + event binding** together: the input shows the value and changes the value.

1. **Manual way with signals**: `[value]="name()"` + `(input)="name.set($event.target.value)"`.
2. **`[(ngModel)]`** ("banana in a box"): needs `FormsModule` in `imports`.
   `[(ngModel)]="age"` is shorthand for `[ngModel]="age" (ngModelChange)="age = $event"`.
3. **Updating one key of a signal object**:
   `this.userData.update(item => ({...item, [key]: val}))`.

> `[(ngModel)]` doesn't bind directly to a signal's inner value; see the next section for getter/setter.

### 💻 Code: Two-way binding

_Source: [branch `two-way-binding`](https://github.com/anil-sidhu/angular-21/tree/two-way-binding) of the course repo._

**`src/app/app.html`**

```html
<!-- <h1>{{name()}}</h1>
<input type="text" [value]="name()" (input)="name.set($event.target.value)">
<hr> -->

<!-- <h1>{{age}}</h1> -->
<!-- <input type="text"  [(ngModel)]="age" > -->
<!-- <input type="text" [ngModel]="age" (ngModelChange)="age = $event" > -->

<h1>{{userData().name}}</h1>
<input type="text" [value]="userData().name" 
(input)="updateUserData('name',$event.target.value)" 
 >

 <hr>
 <h1>{{userData().age}}</h1>
<input type="text" [value]="userData().age" 
(input)="updateUserData('age',$event.target.value)" 
 >

 <hr>
 <h1>{{userData().email}}</h1>
<input type="text" [value]="userData().email" 
(input)="updateUserData('email',$event.target.value)" 
 >
```

**`src/app/app.ts`**

```ts

import { Component, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-root',
  imports: [FormsModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
//  name=signal('anil')
//  age=20
userData=signal({
  name:"anil sidhu",
  age:25,
  email:"anil@test.com"
})

updateUserData(key:string,val:string){
this.userData.update((item)=>({...item,[key]:val}))
}

}
```

## 🧑‍🏫 Senior engineer notes


- In Angular 17.2+ you can create your own two-way bindable inputs with **`model()`**: `value = model('')` in a child lets the parent write `<app-x [(value)]="name" />`.
- `[(ngModel)]` works with a **writable signal** directly in recent versions: `[(ngModel)]="name"` where `name = signal('')`.
- The object-update pattern `update(item => ({...item, [key]: val}))` is correct, but `key: string` loses type safety. Use `key: keyof typeof this.userData` or a typed interface to avoid typos.
- Note: values from `<input>` are always **strings**. `age` becomes `"25"` (string) after typing. Use `type="number"` + `valueAsNumber` or convert with `Number()`.

---
[⬅️ Previous](21-switch-and-switch-statement-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](23-angular-signals-getter-and-setter.md)
