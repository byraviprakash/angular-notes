# 11. Angular Property Binding

> ⏱️ Video timestamp: [1:55:04](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=6904s)

## Property binding

Syntax: `[property]="expression"`. It sets a **DOM property** of an element from component data.

- `[disabled]="btnDisable"` → the button is disabled when `btnDisable` is `true`.
- `[readonly]="inputReadonly"`
- `[src]="url"` → image source from a variable.

### Why not interpolation for attributes?
`disabled="{{btnDisable}}"` always gives a **string** (`"false"` is still truthy in HTML). Property binding passes the real **boolean** value. For `src`, both `src="{{url}}"` and `[src]="url"` work, but property binding is the recommended way.

Toggle a value with a method: `this.btnDisable = !this.btnDisable`.

### 💻 Code: Property binding

_Source: [branch `property-binding`](https://github.com/anil-sidhu/angular-21/tree/property-binding) of the course repo._

**`src/app/app.html`**

```html
<h1>Property Binding</h1>
<!-- <button disabled="{{btnDisable}}" >Click Me</button>
<button [disabled]="btnDisable" >Click Me</button> -->
<!-- <input type="text" readonly="{{inputReadonly}}">
<input type="text" [readonly]="inputReadonly"> -->
<!-- <img src="{{url}}" alt=""> -->
<img [src]="url" alt="">


<!-- <button (click)="toggle()">Toggle</button> -->
```

**`src/app/app.ts`**

```ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  btnDisable=true;
  inputReadonly=false;
  url="https://angular.io/assets/images/logos/angular/angular.png"

  toggle(){
    this.btnDisable=!this.btnDisable;
  }
}
```

## 🧑‍🏫 Senior engineer notes


- **Property vs attribute**: `[disabled]` binds to the DOM *property*. For things that only exist as HTML *attributes* (e.g. `aria-*`, `colspan`, `data-*`), use attribute binding: `[attr.aria-label]="label"`.
- Never put user-controlled URLs into `[href]`/`[src]` without thinking; Angular sanitizes them, but validate on the server too.
- The Angular logo URL in the example (`angular.io/assets/...`) is from the old site and may no longer resolve; use any image URL or put a file in `public/` and use `src="logo.png"`.

---
[⬅️ Previous](10-data-types-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](12-angular-signals.md)
