# 34. Make Angular Component Without CLI

> ⏱️ Video timestamp: [5:25:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=19500s)

## Create a component by hand

1. Create a folder `src/app/footer/` with `footer.ts`, `footer.html`, `footer.css`.
2. In `footer.ts` import `Component` and write the `@Component` decorator with `selector`, `templateUrl`, `styleUrl`.
3. **Export** the class (`export class Footer`).
4. Import it in the parent and add it to `imports`, then use `<app-footer></app-footer>`.

This is exactly what `ng g c footer` does for you (plus a `.spec.ts` test file).

### 💻 Code: Footer component created manually

_Source: [branch `component-Insideloop, footer-component-without-cli`](https://github.com/anil-sidhu/angular-21/tree/component-Insideloop) of the course repo._

**`src/app/app.html`**

```html
<app-footer></app-footer>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component } from '@angular/core';
import { Footer } from './footer/footer';


@Component({
  selector: 'app-root',
  imports: [CommonModule,Footer],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
}
```

**`src/app/footer/footer.css`**

```css
h1{
    color: green;
}
```

**`src/app/footer/footer.html`**

```html
<h1>Name :{{name()}}</h1>
```

**`src/app/footer/footer.ts`**

```ts
import { Component, signal } from "@angular/core";


@Component({
    selector:"app-footer",
    templateUrl:"./footer.html",
    styleUrl:"./footer.css"
})

export class Footer{
name=signal("Anil sidhu")
}
```

## 🧑‍🏫 Senior engineer notes


- The manual component doesn't declare `imports: []`. That's fine when the template uses nothing, but as soon as you use another component, pipe or directive, add it to `imports` or you'll get *"is not a known element"*.
- Using the CLI is still recommended: it follows naming conventions and creates the test file.

---
[⬅️ Previous](33-to-do-app-in-angular-with-signals.md) · [🏠 Index](README.md) · [Next ➡️](35-pipes-in-angular.md)
