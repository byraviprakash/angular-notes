# 50. Template-Driven Forms

> ⏱️ Video timestamp: [8:08:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=29318s)

## Template-driven forms

- Import `FormsModule`.
- `<form #userForm="ngForm" (ngSubmit)="addUser(userForm.value)">` creates an `NgForm` and a template variable.
- Each input needs a **`name`** attribute and the **`ngModel`** directive to be part of the form.
- On submit, `userForm.value` is an object like `{ userName, password, gender, range, userBio }`.
- Works with `input`, `select`, `range`, `textarea`.

### 💻 Code: Template-driven form

_Source: [branch `template-driven-form`](https://github.com/anil-sidhu/angular-21/tree/template-driven-form) of the course repo._

**`src/app/app.html`**

```html
<h1>Template Driven Form</h1>
<ul>
    <li>Name. : {{userDetails?.userName}}</li>
    <li>Gender. : {{userDetails?.gender}}</li>
    <li>Range. : {{userDetails?.range}}</li>
    <li>Bio. : {{userDetails?.userBio}}</li>

</ul>
<form #userForm="ngForm" (ngSubmit)="addUser(userForm.value)">
    <input type="text" name="userName" placeholder="enter user name" ngModel>
    <br>
    <br>
    <input type="text" name="password" placeholder="enter password" ngModel>
<br>
<br>
    <select name="gender" id="" ngModel>
        <option value="">Select Gender</option>
        <option value="male">Male</option>
        <option value="female">Female</option>
    </select>
    <br><br>
    <input type="range" name="range" ngModel>
    <br>
    <br>
    <textarea name="userBio" ngModel id=""></textarea>
    <br>
    <br>
    <button>Add User</button>
</form>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component } from '@angular/core';
import { FormsModule, NgForm } from '@angular/forms';
@Component({
  selector: 'app-root',
  imports: [CommonModule,FormsModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  
  userDetails:any=undefined
  addUser(data:NgForm){
    console.log(data);
    this.userDetails=data
    
  }
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ The password field uses `type="text"`; use **`type="password"`**.
- ❗ `addUser(data: NgForm)` receives `userForm.value` (a plain object), **not** an `NgForm`. Either pass `userForm` and read `.value`, or type the parameter as an interface.
- `userDetails: any = undefined` is a plain field; make it a signal (`signal<UserDetails | null>(null)`) for OnPush-safe updates.
- Add validation with HTML attributes (`required`, `minlength="5"`) plus `#name="ngModel"` to read `name.errors` in the template.

---
[⬅️ Previous](49-signal-forms-validation.md) · [🏠 Index](README.md) · [Next ➡️](51-services-in-angular.md)
