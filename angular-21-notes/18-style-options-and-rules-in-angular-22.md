# 18. Style Options and Rules in Angular 22

> ⏱️ Video timestamp: [2:48:31](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=10111s)

## Ways to add CSS in Angular

1. **Component CSS file** – `styleUrl: './app.css'` (scoped to this component).
2. **Multiple CSS files** – `styleUrls: ["./app.css", "./common.css"]`.
3. **Inline styles in the component** – ``styles: `h1{color:red}` ``, together with an inline `template:`.
4. **Global styles** – `src/styles.css` applies to the whole app.
5. **Extra global files** – add them to the `styles` array in `angular.json` (e.g. `src/btns.css`). Restart `ng serve` after editing `angular.json`.
6. **Inline style attribute** – `<div style="border: 1px solid green;">`.

### Rules / priority
- Component styles are **encapsulated**: `.heading` in `app.css` doesn't leak into child components.
- Global styles apply everywhere unless a component style overrides them.
- Inline `style=""` has the highest priority (normal CSS specificity rules).

### Part 1: style rules and types

### 💻 Code: Style options

_Source: [branch `style-rules-and-type`](https://github.com/anil-sidhu/angular-21/tree/style-rules-and-type) of the course repo._

**`angular.json`**

```jsonc
// angular.json (excerpt: projects > angular-21-tut > architect > build > options)
"styles": [
              "src/styles.css","src/btns.css"
            ]
```

**`src/app/admin-data/admin-data.html`**

```html
<h1 class="heading"> <button class="btn btn-success" >Login</button> Admin Data</h1>
```

**`src/app/admin-data/admin-data.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-admin-data',
  imports: [],
  templateUrl: './admin-data.html',
  styleUrl: './admin-data.css',
})
export class AdminData {

}
```

**`src/app/app.css`**

```css
.heading{
    border: 10px solid #ccc;
}
```

**`src/app/app.html`**

```html
<h1 class="heading"> <button class="btn btn-primary" >Login</button> Style in Angular</h1>
<app-user-data></app-user-data>
<app-admin-data></app-admin-data>


<div style="border: 1px solid green;" >
    Mid Area
</div>
<h2 class="heading2">Heading 2</h2>
```

**`src/app/app.ts`**

```ts
import { Component, signal, WritableSignal } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { UserData } from './user-data/user-data';
import { AdminData } from './admin-data/admin-data';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet,UserData,AdminData],
  templateUrl: './app.html',
  // styleUrl: './app.css'
  styleUrls:["./app.css","./common.css"]
})
export class App {

}
```

**`src/app/common.css`**

```css
.heading2{
background-color: blueviolet;
}
```

**`src/app/user-data/user-data.html`**

```html
<h1 class="heading"> <button class="btn btn-warning" >Login</button> User Data</h1>
```

**`src/app/user-data/user-data.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-user-data',
  imports: [],
  // templateUrl: './user-data.html',
  template:`<h1>User Data heading</h1>`,
  styles:`h1{color:red}`
  // styleUrl: './user-data.css',
})
export class UserData {

}
```

**`src/btns.css`**

```css
.btn{
    background-color: gray;
    padding: 8px 12px;
    border: 0;
    cursor: pointer;
    border-radius: 4px;
    color: #fff;
}
.btn-primary{
    background-color: rgb(0, 140, 255);
}
.btn-primary:hover{
    background-color: rgb(44, 153, 243);
}
.btn-warning{
    background-color: red
}
.btn-warning:hover{
    background-color: rgb(237, 46, 46)
}

.btn-success{
    background-color: green
}
.btn-success:hover{
    background-color: rgb(94, 235, 94)
}
```

**`src/styles.css`**

```css
/* You can add global styles to this file, and also import other style files */
.heading{
    background-color: orange;
    border-radius: 10px;
    color: white;
    padding: 10px;
}
```

### Part 2: Dynamic styles and classes

- **Style binding**: `[style.color]="headingColor()"`, with units: `[style.fontSize.px]="headingSize()"`.
- **Class binding**: `[class.active]="homeActive"` adds the class when the value is true.
- **Conditional style**: `[style.color]="error ? 'red' : 'green'"`.
- **`[ngStyle]`** (needs `CommonModule` or `NgStyle` import): `[ngStyle]="{color: error ? 'red' : 'green'}"`.

### 💻 Code: Dynamic style

_Source: [branch `conditional-rending, dynamic-style`](https://github.com/anil-sidhu/angular-21/tree/conditional-rending) of the course repo._

**`angular.json`**

```jsonc
// angular.json (excerpt: projects > angular-21-tut > architect > build > options)
"styles": [
              "src/styles.css"
            ]
```

**`src/app/app.css`**

```css
.active{
    color: red;
    background-color: black;
}
.big{
    font-size: 80px;
    color: orange;
}
```

**`src/app/app.html`**

```html
<h1 [style.color]="headingColor()" [style.fontSize.px]="headingSize()" >Dynamic Style</h1>
<button (click)="updateColor()" >Update Color</button>

<br>
    <a [class.active]="homeActive" href="">Home</a>
    <a [class.active]="aboutActive" href="">About</a>
    <a [class.active]="contactActive" href="">Contact</a>

    <h2 [class.big]="bigText()" >
        Heading 2
    </h2>

<h4 [style.color]="error?'red':'green'" >Message Status</h4>

<h4 [ngStyle]="{color:error?'red':'green'}" >Message Status with Ng Style</h4>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
headingColor= signal("green");
headingSize=signal(40);
homeActive=false;
contactActive=false;
aboutActive=true;
bigText=signal(false)
error =true

updateColor(){
  this.headingColor.set("orange")
  this.headingSize.set(20);
  this.error=!this.error
  

}
}
```

## 🧑‍🏫 Senior engineer notes


- How scoping works: Angular adds generated attributes (like `_ngcontent-xyz`) to elements and rewrites your CSS selectors, so component CSS can't leak out. This is **ViewEncapsulation.Emulated** (default). `ViewEncapsulation.None` makes styles global; `ShadowDom` uses real shadow DOM.
- To style the component's own host element use `:host { display: block; }`.
- Prefer **`[class.x]`** / **`[style.x]`** bindings (or plain `[class]="{...}"` / `[style]="{...}"`) over `[ngClass]` / `[ngStyle]`. The Angular docs recommend native bindings, and they need no import.
- The default component style budget is 4kB warning / 8kB error per component (see `angular.json`). Big component CSS files fail the production build.

---
[⬅️ Previous](17-get-and-set-values-with-input-fields.md) · [🏠 Index](README.md) · [Next ➡️](19-angular-22-control-flow-statements.md)
