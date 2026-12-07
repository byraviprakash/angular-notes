# 39. 404 Page and Redirection in Angular Routing

> ⏱️ Video timestamp: [6:12:17](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=22337s)

## Wildcard route

- `{ path: "**", component: PageNotFound }` matches **any URL that no other route matched**.
- It **must be the last route**, because routes are matched in order.
- Or redirect unknown URLs to home: `{ path: "**", redirectTo: '' }`.

> The `404-page` branch also contains the first version of the query-params code (Home and Profile). That code is explained in the next section.

### 💻 Code: 404 page

_Source: [branch `404-page`](https://github.com/anil-sidhu/angular-21/tree/404-page) of the course repo._

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { Home } from './pages/home/home';
import { About } from './pages/about/about';
import { Login } from './pages/login/login';
import { Profile } from './pages/profile/profile';
import { PageNotFound } from './pages/page-not-found/page-not-found';

export const routes: Routes = [
    {path:"",component:Home},
    {path:"about",component:About},
    {path:"login",component:Login},
    {path:"profile",component:Profile},
     {path:"**", component:PageNotFound},
    //  {path:"**", redirectTo:''},
   
];
```

**`src/app/pages/home/home.html`**

```html
<h1>Home Page</h1>
<a 
[routerLink]="['/profile']"
[queryParams]="{name:'anil',age:'29',id:20}"

>Anil's Profile</a>

<button (click)="goToProfile()" >Go to Anil's Profile</button>
```

**`src/app/pages/home/home.ts`**

```ts
import { Component } from '@angular/core';
import { Router, RouterLink } from '@angular/router';


@Component({
  selector: 'app-home',
  imports: [RouterLink],
  templateUrl: './home.html',
  styleUrl: './home.css',
})
export class Home {

  constructor(public router:Router){}

  goToProfile(){
    this.router.navigate(['profile'],{
      queryParams:{
        name:"sam",
        age:20,
        id:10
      }
    })
  }
}
```

**`src/app/pages/page-not-found/page-not-found.css`**

```css
h1{
    background-color: brown;
    color: wheat;
    text-align: center;
}
p{
    text-align: center;
}
a{
    color: orange;
    text-decoration: none;
}
```

**`src/app/pages/page-not-found/page-not-found.html`**

```html
<h1>Page Not Found</h1>
<p><a routerLink="">Go To Home Page</a></p>
```

**`src/app/pages/page-not-found/page-not-found.ts`**

```ts
import { Component } from '@angular/core';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-page-not-found',
  imports: [RouterLink],
  templateUrl: './page-not-found.html',
  styleUrl: './page-not-found.css',
})
export class PageNotFound {

}
```

**`src/app/pages/profile/profile.ts`**

```ts
import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-profile',
  imports: [],
  templateUrl: './profile.html',
  styleUrl: './profile.css',
})
export class Profile {

  constructor(private route: ActivatedRoute) { }
  name=signal("");
  age=signal(0);
  id=signal(0);


  ngOnInit() {
    this.route.queryParams.subscribe(params => {
      console.log(params);
      this.name.set(params['name'])
      this.age.set(params['age'])
      this.id.set(params['id'])

    });
  }
} 
```

## 🧑‍🏫 Senior engineer notes


- Showing a 404 component is better UX than silently redirecting to home: the user understands the link was wrong.
- On a real server/host, unknown URLs must still serve `index.html` (SPA fallback) or users get the **host's** 404 instead of yours (see the Deploy section).

---
[⬅️ Previous](38-header-component-for-angular-routing.md) · [🏠 Index](README.md) · [Next ➡️](40-query-params-in-angular-routing.md)
