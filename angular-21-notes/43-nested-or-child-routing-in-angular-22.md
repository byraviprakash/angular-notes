# 43. Nested or Child Routing in Angular 22

> ⏱️ Video timestamp: [6:59:19](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=25159s)

## Child routes

```ts
{ path: 'user', component: User,
  children: [
    { path: '', redirectTo: 'profile', pathMatch: 'full' },
    { path: 'profile', component: Profile },
    { path: 'setting', component: Setting },
  ] }
```

- The parent (`User`) needs its **own `<router-outlet>`**; children render there.
- Child links can be **relative**: `routerLink="profile"` inside the User page → `/user/profile`.
- `redirectTo` + `pathMatch: 'full'` opens `profile` by default when you visit `/user`.

### 💻 Code: Nested routes

_Source: [branch `nested-routing`](https://github.com/anil-sidhu/angular-21/tree/nested-routing) of the course repo._

**`src/app/app.html`**

```html
<nav>
    <a routerLink="">Home</a>
    <a routerLink="user">User</a>

</nav>
<hr>

<router-outlet></router-outlet>
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { Home } from './pages/home/home';
import { User } from './pages/user/user';
import { Profile } from './pages/profile/profile';
import { Setting } from './pages/setting/setting';


export const routes: Routes = [
{path:'',component:Home},
{path:'user',component:User,
    children:[
        {path:'',redirectTo:"profile",pathMatch:"full"},
        {path:'profile', component:Profile},
        {path:'setting',component:Setting},

    ]},

];
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component } from '@angular/core';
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

**`src/app/pages/home/home.html`**

```html
<p>home works!</p>
```

**`src/app/pages/home/home.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-home',
  imports: [],
  templateUrl: './home.html',
  styleUrl: './home.css',
})
export class Home {

}
```

**`src/app/pages/profile/profile.html`**

```html
<p>profile works!</p>
```

**`src/app/pages/profile/profile.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-profile',
  imports: [],
  templateUrl: './profile.html',
  styleUrl: './profile.css',
})
export class Profile {

}
```

**`src/app/pages/setting/setting.html`**

```html
<p>setting works!</p>
```

**`src/app/pages/setting/setting.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-setting',
  imports: [],
  templateUrl: './setting.html',
  styleUrl: './setting.css',
})
export class Setting {

}
```

**`src/app/pages/user/user.css`**

```css
.user-page-area{
    margin-left: 50px;
}
```

**`src/app/pages/user/user.html`**

```html
<h2>User Page</h2>
<div class="user-page-area">
    <nav class="child-nav">
    <a routerLink="profile"> Profile</a>
    <a routerLink="setting"> Setting</a>

</nav>
<router-outlet></router-outlet>
</div>
```

**`src/app/pages/user/user.ts`**

```ts
import { Component } from '@angular/core';
import { RouterLink, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-user',
  imports: [RouterOutlet,RouterLink],
  templateUrl: './user.html',
  styleUrl: './user.css',
})
export class User {

}
```

**`src/styles.css`**

```css
a{
    color: orange;
    padding: 8px;
}
.child-nav a{
    color: brown;
}
```

## 🧑‍🏫 Senior engineer notes


- A child route reads the **parent's** params via `route.parent?.params`, or set `provideRouter(routes, withRouterConfig({ paramsInheritanceStrategy: 'always' }))` so children inherit them directly.
- Child routes are a natural boundary for **lazy loading** (`loadChildren`) and for **guards** (`canActivate` on the parent protects all children).

---
[⬅️ Previous](42-dynamic-routing-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](44-lazy-loading-with-routing-in-angular.md)
