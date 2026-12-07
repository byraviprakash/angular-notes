# 57. Integrate JSON Server API in Angular

> ⏱️ Video timestamp: [9:19:54](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=33594s)

## GET users from json-server

- `UserService` with `url = "http://localhost:3000/users"` and `getUsers()` returning `this.http.get<users[]>(this.url)`.
- `users` interface in `services/user-data-type.ts`.
- `UserList` component subscribes in `ngOnInit` and renders the list.

### 💻 Code: User list from json-server

_Source: [branch `get-api-integration-with-json-server`](https://github.com/anil-sidhu/angular-21/tree/get-api-integration-with-json-server) of the course repo._

**`src/app/app.html`**

```html
<app-user-list></app-user-list>
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
export const routes: Routes = [
];
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { UserList } from './components/user-list/user-list';

@Component({
  selector: 'app-root',
  imports: [CommonModule, UserList],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 
 
}
```

**`src/app/components/user-list/user-list.css`**

```css
.user-ul{
    border-bottom: 1px solid #ddd;
    padding: 10px;
}
```

**`src/app/components/user-list/user-list.html`**

```html
<h1>User List</h1>

<ul>
    @for(user of usersData(); track user.id){
        <ul class="user-ul">
            <li> Name :{{user.name}}</li>
            <li> Age :{{user.age}}</li>
            <li> Email :{{user.email}}</li>
            <li> id :{{user.id}}</li>

        </ul>
    }
</ul>
```

**`src/app/components/user-list/user-list.ts`**

```ts
import { Component, signal } from '@angular/core';
import { UserService } from '../../services/user-service';
import { users } from '../../services/user-data-type';

@Component({
  selector: 'app-user-list',
  imports: [],
  templateUrl: './user-list.html',
  styleUrl: './user-list.css',
})
export class UserList {
  usersData=signal<users[]| undefined>(undefined)
constructor(private userService:UserService){}
ngOnInit(){
  this.userService.getUsers().subscribe((data)=>{
    console.log(data);
    this.usersData.set(data)
    
  })
}
}
```

**`src/app/services/user-data-type.ts`**

```ts
export interface users{
    id:number,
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
}
```

## 🧑‍🏫 Senior engineer notes


- Name things consistently: an interface for one record should be singular (`User`), and the list is `User[]`. The repo's `users` interface for one user is confusing.
- Add a **loading** state (`isLoading = signal(true)`) and an empty state (`@empty`) to the list.

---
[⬅️ Previous](56-json-server-for-api-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](58-integrate-post-api-in-angular.md)
