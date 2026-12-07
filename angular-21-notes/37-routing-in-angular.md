# 37. Routing in Angular

> ⏱️ Video timestamp: [5:55:10](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=21310s)

## Basic routing

1. Create page components: `ng g c pages/home`, `pages/about`, `pages/login`, `pages/profile`.
2. Define routes in **`app.routes.ts`**: `{ path: "about", component: About }`. `""` is the home page.
3. `provideRouter(routes)` is already in `app.config.ts`.
4. Put **`<router-outlet>`** where the page should render, and import `RouterOutlet`.
5. Use **`routerLink="/about"`** (not `href`) for links, and import `RouterLink`. `routerLink` changes the page without reloading the app.

### 💻 Code: Routes and links

_Source: [branch `routing`](https://github.com/anil-sidhu/angular-21/tree/routing) of the course repo._

**`src/app/app.html`**

```html


<ul >
    <li><a routerLink="/">Home</a></li>
    <li><a routerLink="/login">Login</a></li>
    <li><a routerLink="/about">About</a></li>
    <li><a routerLink="/profile">Profile</a></li>

</ul>
<hr />

<router-outlet></router-outlet>
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { Home } from './pages/home/home';
import { About } from './pages/about/about';
import { Login } from './pages/login/login';
import { Profile } from './pages/profile/profile';

export const routes: Routes = [
    {path:"",component:Home},
    {path:"about",component:About},
    {path:"login",component:Login},
    {path:"profile",component:Profile},
];
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component } from '@angular/core';
import { RouterLink, RouterOutlet } from '@angular/router';
@Component({
  selector: 'app-root',
  imports: [CommonModule, RouterOutlet,RouterLink],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {

}
```

**`src/app/pages/about/about.html`**

```html
<h1>About Page</h1>
```

**`src/app/pages/about/about.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-about',
  imports: [],
  templateUrl: './about.html',
  styleUrl: './about.css',
})
export class About {

}
```

**`src/app/pages/home/home.html`**

```html
<h1>Home Page</h1>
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

**`src/app/pages/login/login.html`**

```html
<h1>Login Page</h1>
```

**`src/app/pages/login/login.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-login',
  imports: [],
  templateUrl: './login.html',
  styleUrl: './login.css',
})
export class Login {

}
```

**`src/app/pages/profile/profile.html`**

```html
<h1>Profile Page</h1>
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

## 🧑‍🏫 Senior engineer notes


- Lazy-load page components from the start (`loadComponent`, see section 44). Eagerly importing every page into `app.routes.ts` puts all pages in the main bundle.
- `routerLink="/about"` is absolute; `routerLink="about"` is relative to the current route. Be explicit.
- Use `withComponentInputBinding()` in `provideRouter(routes, withComponentInputBinding())` to receive route params and query params directly as component **inputs**. It's much cleaner than subscribing to `ActivatedRoute` (see section 40/41 notes).

---
[⬅️ Previous](36-custom-pipes-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](38-header-component-for-angular-routing.md)
