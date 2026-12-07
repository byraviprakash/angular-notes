# 49. Signal Forms Validation

> ⏱️ Video timestamp: [7:58:32](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=28712s)

## Validation with a schema function

Pass a second argument to `form()`: a function that receives the field paths and applies validators:

```ts
form(this.loginModel, (field) => {
  required(field.email, { message: 'please enter email address' });
  email(field.email, { message: 'please enter valid email address' });
  minLength(field.password, 5, { message: '...' });
});
```

- Validators: `required`, `email`, `minLength`, `maxLength`, `min`, `max`, `pattern`, and `validate()` for custom rules.
- Show messages: `@for (error of loginForm.email().errors(); track error) { <li>{{error.message}}</li> }`.
- Whole-form state: `loginForm().invalid()` to disable the button.

### 💻 Code: Signal form validation

_Source: [branch `signal-form-validation`](https://github.com/anil-sidhu/angular-21/tree/signal-form-validation) of the course repo._

**`src/app/app.html`**

```html
<h1> Forms With Signals</h1>
 <input type="text" placeholder="enter email" [field]="loginForm.email">
 @if(loginForm.email().touched() && loginForm.email().invalid()){
    <ul>
        @for(error of loginForm.email().errors(); track error){
            <li>{{error.message}}</li>
        }
    </ul>
 }
 <br>
 <br>
 <input type="password" placeholder="enter password" [field]="loginForm.password">
 @if(loginForm.password().touched() && loginForm.password().invalid()){
    <ul>
        @for(error of loginForm.password().errors(); track error){
            <li>{{error.message}}</li>
        }
    </ul>
 }
 <br>
 <br>
 <button [disabled]="loginForm().invalid()" (click)="login()" >Login</button>
 <button (click)="reset()" >Reset</button>


 <h3>{{loginForm.email().value()}}</h3>
 <h3>{{loginForm.password().value().length}}</h3>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { email, Field, form, maxLength, minLength, required } from '@angular/forms/signals';
@Component({
  selector: 'app-root',
  imports: [CommonModule, Field],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  loginModel = signal({
    email: '',
    password: ''
  })
  loginForm = form(this.loginModel,(field)=>{
    required(field.email,{message:"please enter email address"});
    minLength(field.email,5,{message:"please enter valid email"});
    email(field.email,{message:"please enter valid email address"});

    required(field.password,{message:"please enter a password email"});
    minLength(field.password,5,{message:"please enter valid password"});
    maxLength(field.password,10,{message:"please enter valid password"});

  })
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


- Same API note as the previous section (`Field` / `[field]` vs `FormField` / `[formField]`).
- Small message typo in the example: `"please enter a password email"` should be `"please enter a password"`.
- `minLength(field.email, 5)` together with `email()` is redundant; the email validator is enough.
- For the submit flow, Signal Forms provide a `submit()` helper that marks all fields touched and runs your async save only when valid. Check the docs for your version.

---
[⬅️ Previous](48-signal-forms-in-angular-22.md) · [🏠 Index](README.md) · [Next ➡️](50-template-driven-forms.md)
