# 45. Forms in Angular

> ⏱️ Video timestamp: [7:19:08](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=26348s)

## Types of forms in Angular

| | Template-driven | Reactive | Signal Forms (new) |
|---|---|---|---|
| Module | `FormsModule` | `ReactiveFormsModule` | `@angular/forms/signals` |
| Model lives in | the template (`ngModel`) | the class (`FormControl`, `FormGroup`) | a `signal` model + `form()` |
| Validation | HTML attributes (`required`, `minlength`) | `Validators.*` in code | schema functions (`required()`, `email()`) |
| Best for | small, simple forms | large, dynamic, testable forms | new apps on Angular 21+ |

The next sections cover each type with code.

### 💻 Code: Starting point for forms

_Source: [commit `3513cfd`](https://github.com/anil-sidhu/angular-21/commit/3513cfd) of the course repo._

**`src/app/app.html`**

```html
<h1>Reactive Form</h1>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component} from '@angular/core';
@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {


}
```

## 🧑‍🏫 Senior engineer notes


- Signal Forms are the future direction but are **experimental** in Angular 21. For production apps today, **Reactive Forms** are the safe choice, and they're everywhere in existing codebases and interviews. Learn both.
- Template-driven forms are fine for tiny forms but get hard to test and validate as they grow.

---
[⬅️ Previous](44-lazy-loading-with-routing-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](46-reactive-forms-in-angular.md)
