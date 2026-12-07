# 29. Inline Component

> ⏱️ Video timestamp: [4:39:55](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=16795s)

## Inline template and inline styles

Generate with flags:

```bash
ng g c search-box --inline-template --inline-style   # or: -t -s
ng g c name-box --inline-template                     # only template inline
ng g c button-box --inline-style                      # only styles inline
```

- `template:` holds the HTML in a template literal (backticks), `styles:` holds the CSS.
- Good for **small** components (a search box, a badge). For bigger ones keep separate files.
- A component can be used **inside a loop**: `@for (n of nums(); track n) { <app-search-box /> }` renders it 6 times.

### 💻 Code: Inline components (search-box, name-box, button-box)

_Source: [branch `inline-component`](https://github.com/anil-sidhu/angular-21/tree/inline-component) of the course repo._

**`src/app/app.html`**

```html
<h1>Inline Component </h1>
@for(n of nums(); track n){
    <app-search-box></app-search-box>
}
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { SearchBox } from './search-box/search-box';


@Component({
  selector: 'app-root',
  imports: [CommonModule,SearchBox],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  nums=signal([0,1,2,3,4,5])
}
```

**`src/app/button-box/button-box.html`**

```html
<p>button-box works!</p>
```

**`src/app/button-box/button-box.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-button-box',
  imports: [],
  templateUrl: './button-box.html',
  styles: ``,
})
export class ButtonBox {

}
```

**`src/app/name-box/name-box.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-name-box',
  imports: [],
  template: `
    <p>
      name-box works!
    </p>
  `,
  styleUrl: './name-box.css',
})
export class NameBox {

}
```

**`src/app/search-box/search-box.ts`**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-search-box',
  imports: [],
  template: `
    <p>
     <input class='search-box' type='text' placeholder='start type'>
    </p>
  `,
  styles: `.search-box{width:300px}`,
})
export class SearchBox {

}
```

## 🧑‍🏫 Senior engineer notes


- Inline templates have full IDE support with the Angular Language Service extension; without it you lose HTML autocomplete.
- Team convention matters more than the choice: many teams use inline for components under ~15 lines of HTML and separate files otherwise.

---
[⬅️ Previous](28-ngswitch-directive-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](30-pass-data-from-parent-to-child-in-angular.md)
