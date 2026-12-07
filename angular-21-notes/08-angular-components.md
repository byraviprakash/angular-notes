# 08. Angular Components

> ⏱️ Video timestamp: [1:11:34](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=4294s)

## What is a component?

A component is a **reusable piece of UI**. It has:
- a **class** (`profile.ts`) decorated with `@Component`
- a **template** (`profile.html`)
- **styles** (`profile.css`), scoped to that component
- a **selector** (`app-profile`), which is the custom HTML tag used to show it

### Steps
1. Generate: `ng g c profile`
2. **Import** the component class in the parent (`App`) and add it to `imports: [...]`.
3. Use its selector in the parent template: `<app-profile></app-profile>`. You can use it as many times as you want.

> The `h1 { color: orange }` style in `profile.css` only affects the Profile component, not the parent.

### 💻 Code: Profile component used 5 times

_Source: [branch `components`](https://github.com/anil-sidhu/angular-21/tree/components) of the course repo._

**`src/app/app.html`**

```html
<h1>Components</h1>
<app-profile></app-profile>
<app-profile></app-profile>
<app-profile></app-profile>
<app-profile></app-profile>
<app-profile></app-profile>
```

**`src/app/app.ts`**

```ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { Profile } from './profile/profile';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet,Profile],
  templateUrl: './app.html',
  // template:`<h1>inline Template {{name}}<h1>`,
  styleUrl: './app.css'
})
export class App {
 name="Anil sidhu"
 email="anil@test.com"
 getName(a:number,b:number){
  return a+b;
 }
}
 
```

**`src/app/profile/profile.css`**

```css
h1{
    color: orange;
}
```

**`src/app/profile/profile.html`**

```html
<h1>Profile Component</h1>
```

**`src/app/profile/profile.ts`**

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


- Keep components **small and focused** (one responsibility). If a template grows over ~100–150 lines, split it.
- **Smart vs presentational**: pages ("smart") fetch data and hold state; small UI components ("presentational") only receive inputs and emit outputs. This makes them reusable and easy to test.
- Self-closing tags are allowed for components in modern Angular: `<app-profile />`.

---
[⬅️ Previous](07-angular-command-line-interface.md) · [🏠 Index](README.md) · [Next ➡️](09-events-and-click-event-in-angular.md)
