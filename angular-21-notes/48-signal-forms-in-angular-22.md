# 48. Signal Forms in Angular 22

> ⏱️ Video timestamp: [7:51:08](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=28268s)

## Signal Forms basics

1. Keep the form data in a **signal model**: `loginModel = signal({ email: '', password: '' })`.
2. Create the form: `loginForm = form(this.loginModel)`.
3. Bind inputs to fields: `[field]="loginForm.email"` (import `Field` from `@angular/forms/signals`).
4. Each field is a function returning its state: `loginForm.email().value()`, `.touched()`, `.invalid()`, `.errors()`.
5. Set a value: `loginForm.email().value.set('')` (this also updates the model signal).

> ⚠️ **Note**: Signal Forms are experimental in Angular 21. See the senior-engineer notes below if `[field]` doesn't work in your project.

### 💻 Code: Signal form basics

_Source: [branch `signal-form-basics`](https://github.com/anil-sidhu/angular-21/tree/signal-form-basics) of the course repo._

**`src/app/app.html`**

```html
<h1> Forms With Signals</h1>
 <input type="text" placeholder="enter email" [field]="loginForm.email">
 <br>
 <br>
 <input type="password" placeholder="enter password" [field]="loginForm.password">
 <br>
 <br>
 <button (click)="login()" >Login</button>
 <button (click)="reset()" >Reset</button>


 <h3>{{loginForm.email().value()}}</h3>
 <h3>{{loginForm.password().value().length}}</h3>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { Field, form } from '@angular/forms/signals';
@Component({
  selector: 'app-root',
  imports: [CommonModule, Field],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  loginModel = signal({
    email: 'abc',
    password: '123'
  })
  loginForm = form(this.loginModel)
  login() {
    console.log(this.loginForm.email().value());
    console.log(this.loginForm.password().value());

  }
  reset() {
    this.loginForm.email().value.set('')
   this.loginForm.password().value.set('')

  }
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Experimental API**: the course uses `import { Field, form } from '@angular/forms/signals'` and `[field]="loginForm.email"`. Because Signal Forms are experimental, the directive name has changed in some releases to **`FormField`** with the **`[formField]`** binding. If `[field]` gives *"Can't bind to 'field'"* in your project, use:

```ts
import { FormField, form } from '@angular/forms/signals';

@Component({
  imports: [FormField],
  template: `<input type="email" [formField]="loginForm.email" />`
})
```

- The model signal is the **single source of truth**: `loginModel()` always has the current form values, so you can send it straight to an API.

---
[⬅️ Previous](47-reactive-forms-validation.md) · [🏠 Index](README.md) · [Next ➡️](49-signal-forms-validation.md)
