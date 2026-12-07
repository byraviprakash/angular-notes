# 60. Populate Data in Angular Form

> ⏱️ Video timestamp: [9:51:36](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=35496s)

## Edit page: load one user into the form

- Route with id: `{ path: "edit/:id", component: EditUser }`.
- List page: **Edit** button → ``this.router.navigate([`edit/${id}`])``.
- Service: ``getUser(id: string) { return this.http.get<users>(`${this.url}/${id}`) }``.
- `EditUser.ngOnInit` reads the id from `snapshot.paramMap`, fetches the user and fills the controls with `setValue(...)` (age converted with `toString()`).

### 💻 Code: Edit page with pre-filled form

_Source: [branch `user-detail-api`](https://github.com/anil-sidhu/angular-21/tree/user-detail-api) of the course repo._

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { UserList } from './components/user-list/user-list';
import { AddUser } from './components/add-user/add-user';
import { EditUser } from './components/edit-user/edit-user';
export const routes: Routes = [
    {path:"",component:UserList},
    {path:"add",component:AddUser},
    {path:"edit/:id",component:EditUser},

    
];
```

**`src/app/components/edit-user/edit-user.html`**

```html
<h1>Edit User</h1>

<div>
    <input type="text" placeholder="enter name" name="name" [formControl]="name">
    <br><br>

     <input type="text" placeholder="enter email" name="email" [formControl]="email">
    <br><br>

     <input type="text" placeholder="enter age" name="age" [formControl]="age">
    <br><br>

    <button (click)="editUser()" >Add User</button>
</div>
```

**`src/app/components/edit-user/edit-user.ts`**

```ts
import { Component } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { ActivatedRoute } from '@angular/router';
import { UserService } from '../../services/user-service';

@Component({
  selector: 'app-edit-user',
  imports: [ReactiveFormsModule],
  templateUrl: './edit-user.html',
  styleUrl: './edit-user.css',
})
export class EditUser {

  name = new FormControl("");
  age = new FormControl("");
  email = new FormControl("");
  constructor(private activeRouter:ActivatedRoute, private userService: UserService){}

  ngOnInit(){
    let id = this.activeRouter.snapshot.paramMap.get('id');
    console.log(id);
    if(id){
  this.userService.getUser(id).subscribe((data)=>{
    console.log(data);
    this.name.setValue(data.name);
    this.age.setValue(data.age.toString());
    this.email.setValue(data.email);

    
  })
    }
    
    
  }
  editUser(){

  }
}
```

**`src/app/components/user-list/user-list.html`**

```html
<h1>User List</h1>

<ul>
    @for(user of usersData(); track user.id){
      <div class="user-ul">
          <ul >
            <li> Name :{{user.name}}</li>
            <li> Age :{{user.age}}</li>
            <li> Email :{{user.email}}</li>
            <li> id :{{user.id}}</li>
        </ul>
       <div>
         <button (click)="deleteUser(user.id)" >Delete</button>
         <button (click)="editUser(user.id)" >Edit</button>
       </div>
      </div>
    }
</ul>
```

**`src/app/components/user-list/user-list.ts`**

```ts
import { Component, signal } from '@angular/core';
import { UserService } from '../../services/user-service';
import { users } from '../../services/user-data-type';
import { Router } from '@angular/router';

@Component({
  selector: 'app-user-list',
  imports: [],
  templateUrl: './user-list.html',
  styleUrl: './user-list.css',
})
export class UserList {
  usersData = signal<users[] | undefined>(undefined)
  constructor(private userService: UserService, private router:Router) { }
  ngOnInit() {
    this.getUser()
  }

  getUser() {
    this.userService.getUsers().subscribe((data) => {
      console.log(data);
      this.usersData.set(data)

    })
  }

  deleteUser(id: number | undefined) {

    if (id) {
      this.userService.deleteUser(id).subscribe((resp) => {
        if (resp) {
          this.getUser()
        }
      })
    }

  }
  editUser(id:number | undefined){
    this.router.navigate([`edit/${id}`])
    // console.log(id);
    
  }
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
  deleteUser(id:number){
    return this.http.delete(`${this.url}/${id}`)
  }
   getUser(id:string){
    return this.http.get<users>(`${this.url}/${id}`)
  }
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ The edit page's button still says **"Add User"** in this commit; it's renamed to "Update User" in the next lesson.
- With a `FormGroup` you can fill all fields in one call: `this.form.patchValue(user)`.
- The edit and add forms are nearly identical. In real projects, reuse **one form component** for both create and edit modes.

---
[⬅️ Previous](59-call-delete-api-in-angular-22.md) · [🏠 Index](README.md) · [Next ➡️](61-call-put-api-to-update-data.md)
