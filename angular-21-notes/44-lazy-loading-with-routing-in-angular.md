# 44. Lazy Loading with Routing in Angular

> ⏱️ Video timestamp: [7:10:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=25800s)

## Lazy-loaded routes

```ts
{ path: 'admin', loadComponent: () => import('./pages/admin/admin').then(c => c.Admin) }
```

- `loadComponent` downloads the component's code **only when the user visits the route**, so the first page loads faster.
- In the build output you'll see separate **lazy chunk** files.
- For a group of routes use `loadChildren: () => import('./admin/admin.routes').then(m => m.routes)`.

### 💻 Code: Lazy-loaded routes

_Source: [branch `lazy-loading`](https://github.com/anil-sidhu/angular-21/tree/lazy-loading) of the course repo._

**`src/app/app.html`**

```html
<nav>
    <a routerLink="">Home</a>
    <a routerLink="user">User</a>
    <a routerLink="admin">Admin</a>


</nav>
<hr>

<router-outlet></router-outlet>
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { Home } from './pages/home/home';
import { Profile } from './pages/profile/profile';
import { Setting } from './pages/setting/setting';
import { Admin } from './pages/admin/admin';


export const routes: Routes = [
{path:'',component:Home},
{path:'admin', loadComponent:()=>import('./pages/admin/admin').then((c)=>c.Admin),},
{path:'user',
    // component:User,
    loadComponent:()=>import('./pages/user/user').then((c)=>c.User),

    children:[
        {path:'',redirectTo:"profile",pathMatch:"full"},
        {path:'profile', loadComponent:()=>import('./pages/profile/profile').then((c)=>c.Profile)},
        {path:'setting',loadComponent:()=>import('./pages/setting/setting').then((c)=>c.Setting)},

    ]},

];
```

**`src/app/pages/admin/admin.html`**

```html
<p>admin works!</p>
```

**`src/app/pages/admin/admin.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-admin',
  imports: [],
  templateUrl: './admin.html',
  styleUrl: './admin.css',
})
export class Admin {

}
```

### Extra in the repo: lazy-loading a component without routing
Branch `dynamic-component-load`: load a component on a button click with a dynamic `import()` and render it into an `<ng-container #container>` using `ViewContainerRef.createComponent()`.

### 💻 Code: Dynamically loaded component

_Source: [branch `dynamic-component-load, reactive-froms`](https://github.com/anil-sidhu/angular-21/tree/dynamic-component-load) of the course repo._

**`src/app/app.html`**

```html
<button (click)="loadUserDetails()" >Load user details</button>
<ng-container #container ></ng-container>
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
import { Component, ViewChild, ViewContainerRef} from '@angular/core';
import { UserDetails } from './user-details/user-details';

@Component({
  selector: 'app-root',
  imports: [CommonModule,UserDetails],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  @ViewChild("container",{read: ViewContainerRef})
  container: ViewContainerRef | undefined

  async loadUserDetails(){
    this.container?.clear()

    const {UserDetails}= await import('./user-details/user-details')
    this.container?.createComponent(UserDetails)
    
  }
}
```

**`src/app/user-details/user-details.html`**

```html
<h1>User all details</h1>
```

**`src/app/user-details/user-details.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-user-details',
  imports: [],
  templateUrl: './user-details.html',
  styleUrl: './user-details.css',
})
export class UserDetails {

}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Bug in the example**: `app.routes.ts` still has **static imports at the top** (`import { Profile } ...`, `import { Setting } ...`, `import { Admin } ...`). A static import pulls the component into the main bundle, which **defeats lazy loading** for those components. Remove those top-level imports when you use `loadComponent`.
- Simplify with a default export: if the component file has `export default class Admin {}`, the route becomes `loadComponent: () => import('./pages/admin/admin')`.
- `@defer` blocks in templates are the modern way to lazy-load parts of a page: `@defer (on viewport) { <app-heavy-chart /> } @placeholder { Loading… }`. It's usually simpler than `ViewContainerRef.createComponent()`.
- In the dynamic-load example, `UserDetails` is also listed in `imports` of `App`. That makes it part of the main bundle, so the dynamic `import()` gains nothing. Remove it from `imports`.

---
[⬅️ Previous](43-nested-or-child-routing-in-angular-22.md) · [🏠 Index](README.md) · [Next ➡️](45-forms-in-angular.md)
