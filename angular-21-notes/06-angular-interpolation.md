# 06. Angular Interpolation

> ⏱️ Video timestamp: [52:25](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=3145s)

## What is interpolation?

`{{ expression }}` puts the value of a TypeScript expression into the HTML as **text**.

You can interpolate:
- **properties**: `{{email}}`
- **expressions**: `{{10+20+30}}` → `60`
- **method calls**: `{{getName(100,200)}}` → `300`
- **signals** (call them): `{{title()}}`

You **can't** use statements like assignments (`=`), `new`, `++`, or multiple statements with `;` inside `{{ }}`.

### Inline template
Instead of `templateUrl`, you can write the HTML directly in the component with `template:` (see the commented line in the code below).

### 💻 Code: Interpolation examples

_Source: [branch `Interpolation`](https://github.com/anil-sidhu/angular-21/tree/Interpolation) of the course repo._

**`src/app/app.html`**

```html

<h1>{{email}}</h1>
<h1>{{10+20+30}}</h1>
<h1>{{getName(100,200)}}</h1>
```

**`src/app/app.ts`**

```ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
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

## 🧑‍🏫 Senior engineer notes


- ⚠️ **Avoid calling regular methods in templates** like `{{getName(100,200)}}`. The method runs on *every* change-detection pass. For derived values use a **`computed()`** signal (cached) or a **pure pipe**. Calling a *signal* (`{{count()}}`) is fine because it's just a cheap getter.
- Interpolation is automatically **HTML-escaped**, which protects you from XSS. Don't bypass it with `[innerHTML]` + `bypassSecurityTrust...` unless you really understand the risk.
- Modern templates also support template literals and the `in`/`typeof` operators, but keep template logic simple; move logic into the class.

---
[⬅️ Previous](05-file-and-folder-structure-in-angular-app.md) · [🏠 Index](README.md) · [Next ➡️](07-angular-command-line-interface.md)
