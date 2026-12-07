# 41. Route Params in Angular Routing

> ⏱️ Video timestamp: [6:31:58](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=23518s)

## Route (path) parameters (`/about/anil/40`)

- Define with `:name`: `{ path: "about/:name/:age", component: About }`.
- You can add several routes for optional parts (`about/:name`, `about`).
- Link: `routerLink="/about/anil"` or `[routerLink]="['/about', userData().name, 40]"`.
- Code: `this.route.navigate(['about', 'peter', '22'])`.
- Read: `this.route.params.subscribe(params => params['name'])`.

Route params are part of the path and are used to identify a resource (user id, product id).

### 💻 Code: Route params

_Source: [branch `route-params`](https://github.com/anil-sidhu/angular-21/tree/route-params) of the course repo._

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { Home } from './pages/home/home';
import { About } from './pages/about/about';
import { Login } from './pages/login/login';
import { Profile } from './pages/profile/profile';

export const routes: Routes = [
    {path:"",component:Home},
    {path:"about/:name/:age",component:About},
    {path:"about/:name",component:About},
    {path:"about",component:About},
    {path:"login",component:Login},
    {path:"profile",component:Profile},
];
```

**`src/app/pages/about/about.html`**

```html
<h1>This is about {{userName()}}</h1>
<h2>User age is :{{age()}}</h2>
```

**`src/app/pages/about/about.ts`**

```ts
import { Component, signal } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-about',
  imports: [],
  templateUrl: './about.html',
  styleUrl: './about.css',
})
export class About {
  userName=signal('');
  age=signal('');

constructor(public route:ActivatedRoute){}

ngOnInit(){
this.route.params.subscribe((params)=>{
console.log(params);
this.userName.set(params['name'])
this.age.set(params['age'])


})
}
}
```

**`src/app/pages/home/home.html`**

```html
<h1>Home Page</h1>
<a routerLink="/profile"
[queryParams]="{id:userData().id,name:userData().name,age:userData().age}"
>Go To Anil's Profile</a>
<br>
<a routerLink="/profile"
[queryParams]="{id:2,name:'sam',age:25}"
>Go To Sam's Profile</a>
<br>
<button (click)="goToProfile()" >Go To Profile</button>

<hr>

<a routerLink="/about/anil">Go to About page</a>
<br>
<a [routerLink]="['/about',userData().name,40]">Go to About page</a>
<button (click)="goToAbout()" >Go To About</button>
```

**`src/app/pages/home/home.ts`**

```ts
import { Component, signal } from '@angular/core';
import { Router, RouterLink } from '@angular/router';

@Component({
  selector: 'app-home',
  imports: [RouterLink],
  templateUrl: './home.html',
  styleUrl: './home.css',
})
export class Home {
  constructor(public route:Router){}
userData=signal({name:'sidhu',age:29,id:1})

goToProfile(){
  this.route.navigate(['profile'],{
    queryParams:{
      id:10,
      name:'peter',
      age:40
    }
  })

}

goToAbout(){
  this.route.navigate(['about','peter','22'])
}
}
```

## 🧑‍🏫 Senior engineer notes


- Three near-duplicate routes (`about`, `about/:name`, `about/:name/:age`) work, but for optional values query params are usually a better fit. Keep path params for **required identifiers**.
- `this.route.params.subscribe(...)` should be cleaned up when the component can live longer than the route; `takeUntilDestroyed()` or `toSignal()` do this automatically. (ActivatedRoute observables are completed by the router, so it's not a leak here, but it's a good habit.)

---
[⬅️ Previous](40-query-params-in-angular-routing.md) · [🏠 Index](README.md) · [Next ➡️](42-dynamic-routing-in-angular.md)
