# 23. Angular Signals Getter and Setter

> ⏱️ Video timestamp: [3:51:20](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=13880s)

## Using ngModel with signals via get/set

`[(ngModel)]` needs a normal property. Wrap a signal with a **getter and setter**:

```ts
get uName() { return this.userName(); }
set uName(val: string) { this.userName.set(val); }
```

Then use `[(ngModel)]="uName"`. The same works for one key of an object signal (`userCollege`).

> Tip: `[(ngModel)]="userName"` also accepts a writable signal directly in recent Angular versions, but the getter/setter is the pattern taught here.

### 💻 Code: Getter/setter with signals

_Source: [branch `two-way-binding-get-set`](https://github.com/anil-sidhu/angular-21/tree/two-way-binding-get-set) of the course repo._

**`src/app/app.html`**

```html
<h1>{{uName}}</h1>

<input type="text" [(ngModel)]="uName" >

<hr>

<h2>{{userCollege   }}</h2>
<input type="text" [(ngModel)]="userCollege">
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

  userName=signal("Anil sidhu")
  userData=signal({
    college:'iet alwar',
    email:"anil@test.com"
  })

  get uName(){
    return this.userName();
  }
  set uName(val:string){
    this.userName.set(val)
  }

  get userCollege(){
    return this.userData().college
  }

   set userCollege(val){
     this.userData.update((item)=>({...item,college:val}))
  }

}
```

## 🧑‍🏫 Senior engineer notes


- Getter/setter pairs are a good bridge for older APIs, but they add boilerplate. For simple cases, bind the signal directly (`[(ngModel)]="userName"`) or use `model()`/Signal Forms.
- The setter `set userCollege(val)` has an implicit `any` parameter; type it: `set userCollege(val: string)`.

---
[⬅️ Previous](22-two-way-data-binding.md) · [🏠 Index](README.md) · [Next ➡️](24-to-do-list-with-signals.md)
