# 47. Reactive Forms Validation

> ⏱️ Video timestamp: [7:39:45](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=27585s)

## Validators

- Add validators as the 2nd argument: `new FormControl('', [Validators.required, Validators.maxLength(20)])`.
- Built-ins: `required`, `email`, `minLength(n)`, `maxLength(n)`, `min`, `max`, `pattern(regex)`.
- **Getters** make the template short: `get name() { return this.loginForm.get('name') }`.
- Show errors only after the user touched the field: `@if (name?.hasError('required') && name?.touched)`.
- Check specific errors: `name?.errors?.['maxlength']` (keys are **lowercase**: `maxlength`, `minlength`).
- Disable submit while invalid: `[disabled]="loginForm.invalid"`.

### 💻 Code: Reactive form validation

_Source: [branch `reactive-forms-validation`](https://github.com/anil-sidhu/angular-21/tree/reactive-forms-validation) of the course repo._

**`src/app/app.html`**

```html
<h1>Reactive Form</h1>
<br><br>
<form [formGroup]="loginForm" (ngSubmit)="handleProfile()" method="post">
<input type="text" formControlName="name" placeholder="enter Name">
@if(name?.hasError('required') && name?.touched){
    <span class="error">This name field is required</span>
}
@if(name?.errors?.['maxlength'] && name?.touched){
    <span class="error">Name is not valid</span>
}

<br><br>
<input type="text" formControlName="email" placeholder="enter email">
@if(email?.hasError('required') && email?.touched){
    <span class="error">This email field is required</span>
}

@if(email?.errors?.['email'] && email?.touched){
    <span class="error">This email is not valid</span>
}

<br><br>
<input type="password" formControlName="password" placeholder="enter password">
@if(password?.hasError('required') && password?.touched){
    <span class="error"> password field is required</span>
}

@if(password?.errors?.['minlength'] && password?.touched){
    <span class="error">This password is not valid</span>
}

<br><br>
<button [disabled]="loginForm.invalid" >Submit</button>
<button (click)="reset()" >Reset</button>


</form>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component} from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
@Component({
  selector: 'app-root',
  imports: [CommonModule, ReactiveFormsModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
loginForm=new FormGroup({
  name:new FormControl('',[Validators.required,Validators.maxLength(20)]),
  email:new FormControl('',[Validators.required,Validators.email]),
  password:new FormControl('',[Validators.required,Validators.minLength(5)]),
})

get name(){
  return this.loginForm.get("name")
}

get email(){
  return this.loginForm.get("email")
}
get password(){
  return this.loginForm.get("password")
}

handleProfile(){
  console.log(this.loginForm.value);
}
reset(){
  this.loginForm.setValue({
    name:'',
    password:'',
    email:''
  })
}

}
```

**`src/styles.css`**

```css
.error{
    color: red;
    padding-left: 10px;
}
```

## 🧑‍🏫 Senior engineer notes


- Same Reset-button bug as above: add `type="button"`.
- Show errors on `touched || dirty`, and also mark everything as touched on submit (`this.loginForm.markAllAsTouched()`), so users see what's missing when they click Submit.
- `Validators.email` is permissive (`a@b` passes). Use a `pattern` or server-side validation if you need stricter rules.
- Client validation is for UX only. **Always validate again on the server.**

---
[⬅️ Previous](46-reactive-forms-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](48-signal-forms-in-angular-22.md)
