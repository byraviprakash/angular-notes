# 25. Directives in Angular 22

## What are directives?

Directives are classes that **add behaviour to elements** in the template.

| Kind | Example | What it does |
|---|---|---|
| **Component** | `<app-profile>` | A directive with its own template |
| **Structural** (`*`) | `*ngIf`, `*ngFor`, `*ngSwitchCase` | Add/remove elements from the DOM |
| **Attribute** | `[ngStyle]`, `[ngClass]`, `[(ngModel)]` | Change look/behaviour of an existing element |

- Built-in directives come from `@angular/common`. Import `CommonModule` (everything) or individual ones (`NgIf`, `NgFor`, `NgStyle`, `NgClass`) in the component's `imports`.
- You can also create **custom directives** with `ng g directive name`.

### 💻 Code: ngIf, ngFor and ngStyle

**`src/app/app.html`**

```html
<h1 *ngIf="isLogin()">Welcome User</h1>

<div>
    <ul *ngFor="let user of users()">
        <li>{{user}}</li>
    </ul>
</div>

<p [ngStyle]="{color:pColor}" >Hello visitors </p>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';


@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
isLogin= signal(true)
users=signal(["john","same","peter","bruce"])
pColor="red"

}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Deprecated**: `*ngIf`, `*ngFor` and `*ngSwitch` are **deprecated since Angular v20** in favour of `@if`, `@for` and `@switch`. Learn them because you'll meet them in existing projects and interviews, but don't use them in new code.
- ❗ **Bug in the example**: `*ngFor` is placed on the `<ul>`, so it creates **one `<ul>` per user**. Put it on the repeated element:

```html
<ul>
  <li *ngFor="let user of users()">{{user}}</li>
</ul>
```

- Import only what you use (`NgStyle`, `NgFor`) instead of the whole `CommonModule`; it documents dependencies and helps tree-shaking.

---
[⬅️ Previous](24-to-do-list-with-signals.md) · [🏠 Index](README.md) · [Next ➡️](26-ngfor-directive-in-angular.md)
