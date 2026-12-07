# 17. Get and Set Values with Input Fields

> ⏱️ Video timestamp: [2:43:52](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=9832s)

## Read input values into a signal

- `[value]="name()"` shows the signal value in the input.
- `(input)="setValue($event.target.value)"` updates the signal on every key press.
- A **Reset** button sets a fixed value with `this.name.set("Anil Sidhu")` and the input updates too.

> If TypeScript complains that `target` may be null / has no `value`, use `$any($event.target).value` or cast in the class: `(event.target as HTMLInputElement).value`.

### 💻 Code: Get & set an input value

_Source: [commit `ac45aee`](https://github.com/anil-sidhu/angular-21/commit/ac45aee) of the course repo._

**`src/app/app.css`**

```css
p {
  margin-bottom: 8px;
  font-size: 15px;
  font-weight: 500;
  color: #111827;
}

input {
  width: 280px;
  padding: 8px 10px;
  font-size: 14px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  outline: none;
  margin-bottom: 12px;
}

input:focus {
  border-color: #2563eb;
}

button {
  padding: 8px 14px;
  font-size: 14px;
  font-weight: 500;
  background-color: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  background-color: #1d4ed8;
}
```

**`src/app/app.html`**

```html
<p>Value: {{name()}}</p>
<input type="text" [value]="name()" (input)="setValue($event.target.value)" >
<button (click)="resetValue()" >Reset Value</button>
```

**`src/app/app.ts`**

```ts
import { Component, signal, WritableSignal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 name:WritableSignal<string> = signal('')

 resetValue(){
  this.name.set("Anil Sidhu")
 }
 setValue(val:string){
  this.name.set(val)
 }

}
```

### Final commit of this lesson: setting string and array signals

### 💻 Code: set() and update() on signals

_Source: [branch `get-set-values`](https://github.com/anil-sidhu/angular-21/tree/get-set-values) of the course repo._

**`src/app/app.ts`**

```ts
import { Component, signal, WritableSignal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 user = signal("anil")
 users= signal(['anil','sam','peter'])


 updateSignal(){
  this.user.set("peter")
  this.users.update((preVal)=>[...preVal,'bruce'])
 }
}
```

## 🧑‍🏫 Senior engineer notes


- `$event.target.value` only compiles if strict template checks are off. With strict template type checking (`strictTemplates`, on in strict projects) you'll get *"Object is possibly null / Property 'value' does not exist on EventTarget"*. Fix with a typed handler:

```ts
setValue(event: Event) {
  this.name.set((event.target as HTMLInputElement).value);
}
```

```html
<input [value]="name()" (input)="setValue($event)">
```

- Or use a template reference variable: `<input #box (input)="name.set(box.value)">`, which is typed and clean.

---
[⬅️ Previous](16-angular-signals-data-types.md) · [🏠 Index](README.md) · [Next ➡️](18-style-options-and-rules-in-angular-22.md)
