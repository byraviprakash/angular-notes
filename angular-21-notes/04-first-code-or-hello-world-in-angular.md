# 04. First Code or Hello World in Angular

## Key points

- The root component is **`App`** in `src/app/app.ts`. Its HTML is `src/app/app.html` and styles are `src/app/app.css`.
- Delete the large default content of `app.html` and write your own HTML. The browser reloads automatically (hot reload).
- Class properties (e.g. `name`, `age`) are shown in the template with **`{{ }}`** (interpolation).
- `title` in the default app is a **signal**, so it is read by *calling* it: `{{title()}}`.
- Styles in `app.css` apply **only to this component** (component-scoped CSS).

### Step 1: replace the default page

### 💻 Code: First change: replace default template

**`src/app/app.html`**

```html
<h1>John doe</h1>  
```

### Step 2: show class data in the template

### 💻 Code: Hello Angular with component data

**`src/app/app.css`**

```css
h1{
    color: orange;
}
```

**`src/app/app.html`**

```html
<h1>{{title()}}</h1>
<h1>{{name}}</h1>
<h2>{{age}}</h2>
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
  protected readonly title = signal('Hello Angular');
  name="John doe"
  age=20

  updateName(){
    this.name="Doe"
  }
}
```

> `updateName()` is defined here and is used later with a click event.

## 🧑‍🏫 Senior engineer notes


- Notice two styles of state already: `title` is a **signal**, `name`/`age` are plain fields. In modern Angular (OnPush/zoneless), prefer **signals for anything that changes**. Plain fields only update the view when something else triggers change detection.
- `protected readonly title = signal(...)`: `protected` means "usable by the template but not part of the public API"; `readonly` prevents re-assigning the signal itself (you still `set()` its value). Good habit for all template-only members.

---
[⬅️ Previous](03-angular-setup-in-windows-os.md) · [🏠 Index](README.md) · [Next ➡️](05-file-and-folder-structure-in-angular-app.md)
