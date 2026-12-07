# 42. Dynamic Routing in Angular

> ⏱️ Video timestamp: [6:44:17](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=24257s)

## List → details page

- A `UserService` returns a list of users.
- `Users` page shows links: `[routerLink]="['/user-details', user.id]"`.
- Route: `{ path: "user-details/:id", component: UserDetails }`.
- `UserDetails` reads `id` from route params and finds the user in the list.

### 💻 Code: Users list and user details

_Source: [branch `dynamic-routes`](https://github.com/anil-sidhu/angular-21/tree/dynamic-routes) of the course repo._

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { Home } from './pages/home/home';
import { About } from './pages/about/about';
import { Login } from './pages/login/login';
import { Profile } from './pages/profile/profile';
import { Users } from './pages/users/users';
import { UserDetails } from './pages/user-details/user-details';

export const routes: Routes = [
    {path:"",component:Home},
    {path:"about/:name/:age",component:About},
    {path:"about/:name",component:About},
    {path:"about",component:About},
    {path:"login",component:Login},
    {path:"profile",component:Profile},
    {path:"users",component:Users},
    {path:"user-details/:id",component:UserDetails},

];
```

**`src/app/components/header/header.html`**

```html
<div class="header">
<h3>
    App
</h3>
<ul >
    <li><a routerLinkActive="active" [routerLinkActiveOptions]="{exact:true}" routerLink="/">Home</a></li>
    <li><a routerLinkActive="active" routerLink="/login">Login</a></li>
    <li><a routerLinkActive="active" routerLink="/about">About</a></li>
    <li><a routerLinkActive="active" routerLink="/profile">Profile</a></li>
    <li><a routerLinkActive="active" routerLink="/users">Users</a></li>


</ul>


</div>
```

**`src/app/pages/user-details/user-details.html`**

```html
<h1>User Details</h1>

<ul>
    <li>Name : {{userData().name}}</li>
    <li>City : {{userData().city}}</li>
    <li>Email : {{userData().email}}</li>
    <li>Id : {{userData().id}}</li>


</ul>
```

**`src/app/pages/user-details/user-details.ts`**

```ts
import { Component, signal } from '@angular/core';
import { UserService } from '../../services/user-service';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-user-details',
  imports: [],
  templateUrl: './user-details.html',
  styleUrl: './user-details.css',
})
export class UserDetails {
  userData:any=signal("");
constructor(public userService:UserService,public route:ActivatedRoute){}
ngOnInit(){
  const data =this.userService.userList();
  this.route.params.subscribe((params)=>{
    const filteredData= data.filter((item)=>item.id==params['id'])
     this.userData.set(filteredData[0])
  })
 
}
}
 
```

**`src/app/pages/users/users.html`**

```html
<h1>User List</h1>
<ul>
    @for(user of userData(); track user.id )
    {
        <li><a [routerLink]="['/user-details',user.id]">{{user.name}}</a></li>
    }
</ul>
```

**`src/app/pages/users/users.ts`**

```ts
import { Component, signal } from '@angular/core';
import { UserService } from '../../services/user-service';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-users',
  imports: [RouterLink],
  templateUrl: './users.html',
  styleUrl: './users.css',
})
export class Users {
  userData:any=signal("");
constructor(public userService:UserService){}
ngOnInit(){
  const data =this.userService.userList();
  this.userData.set(data)
  
}
}
```

**`src/app/services/user-service.ts`**

```ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class UserService {
  userList(){
    return [
      {
        id:1,name:'Anil',email:"anil@test.com",city:'delhi',
      },
      {
        id:2,name:'Sam',email:"sam@test.com",city:'noida',
      },
      {
        id:3,name:'Peter',email:"peter@test.com",city:'gurgaon',
      },
      {
        id:4,name:'Bruce',email:"bruce@test.com",city:'banglore',
      },
      {
        id:5,name:'Tony',email:"tony@test.com",city:'delhi',
      }
    ]
  }
}
```

## 🧑‍🏫 Senior engineer notes


- `userData: any = signal("")` hides the real type. Write `users = signal<User[]>([])` and `user = signal<User | undefined>(undefined)`.
- Use `find` to get one item: `data.find(item => item.id === Number(params['id']))` instead of `filter(...)[0]`. Note the `==` in the example compares a number with a string; with `===` you must convert first.
- Handle the "not found" case (invalid id in the URL) with a message or a redirect.

---
[⬅️ Previous](41-route-params-in-angular-routing.md) · [🏠 Index](README.md) · [Next ➡️](43-nested-or-child-routing-in-angular-22.md)
