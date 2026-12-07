# 38. Header Component for Angular Routing

> ⏱️ Video timestamp: [6:04:30](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=21870s)

## A reusable header with active links

- Move the links into a `Header` component (`ng g c components/header`), and use `<app-header>` above `<router-outlet>`.
- **`routerLinkActive="active"`** adds the `active` CSS class to the link of the current page. Import `RouterLinkActive`.
- For the Home link (`/`), use **`[routerLinkActiveOptions]="{exact:true}"`**, otherwise Home is "active" on every page because every URL starts with `/`.

### 💻 Code: Header with active links

_Source: [branch `header-with-routing`](https://github.com/anil-sidhu/angular-21/tree/header-with-routing) of the course repo._

**`src/app/app.html`**

```html

<app-header></app-header>

<router-outlet></router-outlet>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component } from '@angular/core';
import { RouterLink, RouterOutlet } from '@angular/router';
import { Header } from './components/header/header';
@Component({
  selector: 'app-root',
  imports: [CommonModule, RouterOutlet, Header],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {

}
```

**`src/app/components/header/header.css`**

```css
.header{
    display: flex;
    justify-content: space-between;
    color: orange;
}

.header ul{
    display: flex;
    list-style-type: none;
}
.header ul li{
    padding: 5px 10px;
}
.header ul li a{
    text-decoration: none;
    color: orange;
}

.active{
    color: red !important;
    text-decoration: underline !important;
}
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

</ul>


</div>
```

**`src/app/components/header/header.ts`**

```ts
import { Component } from '@angular/core';
import { RouterLink, RouterLinkActive } from '@angular/router';

@Component({
  selector: 'app-header',
  imports: [RouterLink,RouterLinkActive],
  templateUrl: './header.html',
  styleUrl: './header.css',
})
export class Header {

}
```

## 🧑‍🏫 Senior engineer notes


- `!important` in `.active` is a smell; it's needed here only because `.header ul li a` is more specific. Lower the specificity of the base rule or use `.header a.active` instead.
- For accessibility, `routerLinkActive` can also set `aria-current="page"`: `ariaCurrentWhenActive="page"`.

---
[⬅️ Previous](37-routing-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](39-404-page-and-redirection-in-angular-routing.md)
