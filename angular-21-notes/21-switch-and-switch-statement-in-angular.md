# 21. @switch and Switch Statement in Angular

> ⏱️ Video timestamp: [3:29:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=12578s)

## @switch

```html
@switch (value) {
  @case ('a') { ... }
  @case ('b') { ... }
  @default { ... }
}
```

- No `break` needed; only the matching case is rendered.
- `@default` renders when no case matches.

### 💻 Code: @switch status example

_Source: [branch `switch-control-flow`](https://github.com/anil-sidhu/angular-21/tree/switch-control-flow) of the course repo._

**`src/app/app.html`**

```html
<h1>Switch | Control Flow Statement</h1>
<select (change)="handleSwitch($event)" name="" id="">
    <option value="notStarted">Not Started</option>
    <option value="loading">loading in progress</option>
    <option value="success">success</option>
    <option value="error">Error Or Other</option>

</select>
<br>
<br>

@switch(status()){
    @case('notStarted'){
        <span>No update Yet</span>
    }
    @case('loading'){
        <span style="color: orange;">loading in progress</span>
    }
    @case('success'){
        <span style="color: green;">Success</span>
    }
    @default{
        <span style="color: red;">Error</span>
    }
}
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
 status=signal("notStarted")
 handleSwitch(event:Event){
  const target = event.target as HTMLSelectElement
  this.status.set(target.value)
 }
}
```

## 🧑‍🏫 Senior engineer notes


- `@switch` compares with `===` (strict equality), so `'1'` and `1` don't match.
- When the switch value is a union type (e.g. `'notStarted' | 'loading' | 'success' | 'error'`), type the signal: `signal<Status>('notStarted')`. Then typos in `@case` values are caught by the compiler.

---
[⬅️ Previous](20-for-and-for-loop-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](22-two-way-data-binding.md)
