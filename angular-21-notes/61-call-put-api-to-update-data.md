# 61. Call PUT API to Update Data

> ⏱️ Video timestamp: [10:06:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=36360s)

## Update a user (PUT)

- Service: ``userEdit(data: users, id: string) { return this.http.put<users>(`${this.url}/${id}`, data) }``.
- `editUser()` reads the controls, builds the object, calls `userEdit`, then navigates to `/`.
- `PUT` replaces the whole record; `PATCH` updates only the sent fields.

### 💻 Code: Update user with PUT

_Source: [branch `put-api, style-with-cline`](https://github.com/anil-sidhu/angular-21/tree/put-api) of the course repo._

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

    <button (click)="editUser()" >Update User</button>
</div>
```

**`src/app/components/edit-user/edit-user.ts`**

```ts
import { Component } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';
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
  constructor(private activeRouter:ActivatedRoute, 
    private userService: UserService,
    private router:Router
  ){}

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
    let name= this.name.value;
    let age= this.age.value;
    let email= this.email.value;
    let id = this.activeRouter.snapshot.paramMap.get('id');
    if(name && age && email && id){
      let data ={
        name:name,
        age:Number(age),
        email:email,
      }
      this.userService.userEdit(data,id).subscribe((item)=>{
        this.router.navigate(['/'])
      })
    }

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
   userEdit(data:users, id:string){
    return this.http.put<users>(`${this.url}/${id}`,data)
  }
}
```

## 🧑‍🏫 Senior engineer notes


- `PUT` replaces the entire resource, so send **all** fields. Use `PATCH` when you only change some fields.
- The id is read from the route twice (in `ngOnInit` and `editUser`); store it once in a field or signal.
- After saving, show a success message (snackbar/toast) so the user knows the update worked.

---
[⬅️ Previous](60-populate-data-in-angular-form.md) · [🏠 Index](README.md) · [Next ➡️](62-tailwind-css-with-angular.md)
