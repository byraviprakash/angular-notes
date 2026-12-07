# 58. Integrate POST API in Angular

> ⏱️ Video timestamp: [9:29:06](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=34146s)

## Create a user (POST)

- Service: `saveUser(data: users) { return this.http.post<users>(this.url, data) }`.
- `id` becomes optional in the interface (`id?: number`) because the server generates it.
- `AddUser` component uses three `FormControl`s, builds the object, converts age with `Number(age)`, calls `saveUser`, and navigates back to the list with `this.router.navigate(['/'])`.
- Routes: `""` → list, `"add"` → add form.

### 💻 Code: Add user with POST

_Source: [branch `post-api`](https://github.com/anil-sidhu/angular-21/tree/post-api) of the course repo._

**`src/app/app.html`**

```html
<ul>
    <li><a routerLink="">User List</a></li>
   <li><a routerLink="/add">Add User</a></li>

</ul>
<router-outlet></router-outlet>
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { UserList } from './components/user-list/user-list';
import { AddUser } from './components/add-user/add-user';
export const routes: Routes = [
    {path:"",component:UserList},
    {path:"add",component:AddUser}
];
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { RouterLink, RouterOutlet } from '@angular/router';


@Component({
  selector: 'app-root',
  imports: [CommonModule,RouterOutlet,RouterLink],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 
 
}
```

**`src/app/components/add-user/add-user.html`**

```html
<h1>Add New User</h1>

<div>
    <input type="text" placeholder="enter name" name="name" [formControl]="name">
    <br><br>

     <input type="text" placeholder="enter email" name="email" [formControl]="email">
    <br><br>

     <input type="text" placeholder="enter age" name="age" [formControl]="age">
    <br><br>

    <button (click)="addUser()" >Add User</button>
</div>
```

**`src/app/components/add-user/add-user.ts`**

```ts
import { Component } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { UserService } from '../../services/user-service';
import { users } from '../../services/user-data-type';
import { Router } from '@angular/router';

@Component({
  selector: 'app-add-user',
  imports: [ReactiveFormsModule],
  templateUrl: './add-user.html',
  styleUrl: './add-user.css',
})
export class AddUser {
  name = new FormControl('');
  email = new FormControl('');
  age = new FormControl('');
  constructor(private userService: UserService, private router: Router) { }

  addUser() {
    let name = this.name.value;
    let age = this.age.value;
    let email = this.email.value;

    console.log(name, age, email);
    if (name && age && email) {
      let data: users = {
        name: name,
        age: Number(age),
        email: email
      }
      this.userService.saveUser(data).subscribe((resp) => {
        if (resp) {
          this.router.navigate(['/'])
        }
      })
    }
  }
}
```

**`src/app/services/user-data-type.ts`**

```ts
export interface users{
    id?:number,
    name:string,
    age:number,
    email:string
}
```

**`src/app/services/user-service.ts`**

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { users } from './user-data-type';

@Injectable({
  providedIn: 'root',
})
export class UserService {
  url="http://localhost:3000/users"
  constructor(private http:HttpClient){

  }
  getUsers(){
    return this.http.get<users[]>(this.url)
  }
  saveUser(data:users){
  return this.http.post<users>(this.url,data)
  }
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ Input values for age come as strings; the example correctly converts with `Number(age)`. Better: `<input type="number">` with a typed `FormControl<number | null>`.
- Use a `FormGroup` with validators instead of three loose `FormControl`s, and disable the button while submitting to prevent **double submits**.
- `if (resp)` after POST is fine, but also handle the `error` callback and show feedback to the user.

---
[⬅️ Previous](57-integrate-json-server-api-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](59-call-delete-api-in-angular-22.md)
