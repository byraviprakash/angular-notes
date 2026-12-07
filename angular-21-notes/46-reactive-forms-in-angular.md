# 46. Reactive Forms in Angular

> ⏱️ Video timestamp: [7:22:12](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=26532s)

## FormControl

- Import `ReactiveFormsModule`.
- `email = new FormControl("default@test.com")` and bind with `[formControl]="email"`.
- Read: `this.email.value`. Write: `this.email.setValue("")`.

### 💻 Code: FormControl

_Source: [branch `reactive-forms`](https://github.com/anil-sidhu/angular-21/tree/reactive-forms) of the course repo._

**`src/app/app.html`**

```html
<h1>Reactive Form</h1>
<ul>
    <li>Email : {{email.value}}</li>
    <li>Password : {{password.value}}</li>

</ul>
<br>
<input type="text" placeholder="enter email" [formControl]="email" />
<br><br>
<input type="password" placeholder="enter password" [formControl]="password" />
<br><br>
<button (click)="login()">Login</button>
<button (click)="reset()">Reset</button>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component} from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
@Component({
  selector: 'app-root',
  imports: [CommonModule, ReactiveFormsModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
email=new FormControl("default@test.com")
password=new FormControl("12345")

login(){
  console.log(this.email.value,this.password.value);
}

reset(){
  this.email.setValue("");
  this.password.setValue("");

}

}
```

## FormGroup

- Group controls: `loginForm = new FormGroup({ name: new FormControl(''), ... })`.
- Template: `<form [formGroup]="loginForm" (ngSubmit)="handleProfile()">` and `formControlName="name"` on inputs.
- `loginForm.value` gives the whole object. `setValue({...})` needs **all** keys (use `patchValue` for some, or `reset()`).

### 💻 Code: FormGroup

_Source: [branch `reactive-forms-group`](https://github.com/anil-sidhu/angular-21/tree/reactive-forms-group) of the course repo._

**`src/app/app.html`**

```html
<h1>Reactive Form</h1>
<ul>
    <li>Name : {{loginForm.value.name}}</li>
    <li>Password : {{loginForm.value.password}}</li>
    <li>Email : {{loginForm.value.email}}</li>

</ul>
<br><br>
<form [formGroup]="loginForm" (ngSubmit)="handleProfile()" method="post">
<input type="text" formControlName="name" placeholder="enter Name">
<br><br>
<input type="text" formControlName="email" placeholder="enter email">
<br><br>
<input type="password" formControlName="password" placeholder="enter password">
<br><br>
<button>Submit</button>
<button (click)="reset()" >Reset</button>


</form>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component} from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
@Component({
  selector: 'app-root',
  imports: [CommonModule, ReactiveFormsModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
loginForm=new FormGroup({
  name:new FormControl(''),
  email:new FormControl(''),
  password:new FormControl(''),
})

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

## 🧑‍🏫 Senior engineer notes


- ❗ **Bug**: the **Reset** button is inside the `<form>`. A `<button>` in a form defaults to `type="submit"`, so clicking Reset also **submits the form**. Use `<button type="button" (click)="reset()">`.
- Use `this.loginForm.reset()` instead of `setValue` with every key; it also clears touched/dirty state.
- Use **typed forms** (default since v14): `new FormControl('', { nonNullable: true })` makes `value` a `string` instead of `string | null`. `FormBuilder` (`inject(NonNullableFormBuilder)`) keeps big forms short.
- `loginForm.value` excludes **disabled** controls; use `getRawValue()` to include them.

---
[⬅️ Previous](45-forms-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](47-reactive-forms-validation.md)
