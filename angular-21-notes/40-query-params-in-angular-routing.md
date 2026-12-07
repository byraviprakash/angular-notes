# 40. Query Params in Angular Routing

> ⏱️ Video timestamp: [6:21:42](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=22902s)

## Query parameters (`/profile?id=1&name=anil&age=29`)

**Send:**
- In HTML: `<a routerLink="/profile" [queryParams]="{id: 2, name: 'sam', age: 25}">`.
- In code: `this.route.navigate(['profile'], { queryParams: { id: 10, name: 'peter', age: 40 } })` with `Router` injected.

**Read** in the target component with `ActivatedRoute`:

```ts
this.route.queryParams.subscribe(params => this.name.set(params['name']));
```

Query params are optional and good for filters, search, sort, pagination.

### 💻 Code: Query params

_Source: [branch `query-params`](https://github.com/anil-sidhu/angular-21/tree/query-params) of the course repo._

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

<button (click)="goToProfile()" >Go To Profile</button>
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
userData=signal({name:'anil',age:29,id:1})

goToProfile(){
  this.route.navigate(['profile'],{
    queryParams:{
      id:10,
      name:'peter',
      age:40
    }
  })

}
}
```

**`src/app/pages/profile/profile.html`**

```html
<h1>Profile Page</h1>
<ul>
    <li>Name : {{name()}}</li>
    <li>Name : {{age()}}</li>
    <li>Name : {{id()}}</li>

</ul>
```

**`src/app/pages/profile/profile.ts`**

```ts
import { Component, signal } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-profile',
  imports: [],
  templateUrl: './profile.html',
  styleUrl: './profile.css',
})
export class Profile {
name= signal('');
id= signal(0)
age= signal(0)

  constructor(public route:ActivatedRoute){}
  ngOnInit(){
    this.route.queryParams.subscribe((params)=>{
      console.log(params);
      this.name.set(params['name'])
      this.age.set(params['age'])
      this.id.set(params['id'])

      
    })
  }
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Typo in the example**: the profile page labels all three values as "Name". They should be Name, Age and Id.
- ❗ Query params are always **strings**. `this.age.set(params['age'])` puts a string into a `signal(0)` (number). Convert: `Number(params['age'])`.
- Modern way without subscriptions: enable `withComponentInputBinding()` and declare `name = input<string>()`, `age = input<string>()` in the routed component. Or `toSignal(this.route.queryParamMap)`.
- Use `inject(ActivatedRoute)` / `inject(Router)` instead of constructor parameters.

---
[⬅️ Previous](39-404-page-and-redirection-in-angular-routing.md) · [🏠 Index](README.md) · [Next ➡️](41-route-params-in-angular-routing.md)
