# 28. ngSwitch Directive in Angular

> ⏱️ Video timestamp: [4:32:15](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=16335s)

## [ngSwitch]

`ngSwitch` is an attribute directive on the container, and `*ngSwitchCase` / `*ngSwitchDefault` are structural directives on the children.

> ⚠️ **Reconstructed example**: this lesson's code is not in the course repo (no branch for it). The code below follows the same "status" example used in the `@switch` lesson, written with `ngSwitch`.

```ts
// app.ts (reconstructed)
import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  status = signal('notStarted');
  handleSwitch(event: Event) {
    const target = event.target as HTMLSelectElement;
    this.status.set(target.value);
  }
}
```

```html
<!-- app.html (reconstructed) -->
<select (change)="handleSwitch($event)">
  <option value="notStarted">Not Started</option>
  <option value="loading">loading in progress</option>
  <option value="success">success</option>
  <option value="error">Error Or Other</option>
</select>

<div [ngSwitch]="status()">
  <span *ngSwitchCase="'notStarted'">No update Yet</span>
  <span *ngSwitchCase="'loading'" style="color: orange;">loading in progress</span>
  <span *ngSwitchCase="'success'" style="color: green;">Success</span>
  <span *ngSwitchDefault style="color: red;">Error</span>
</div>
```

Note the **quotes inside quotes** in `*ngSwitchCase="'loading'"`: the value is an expression, so a string literal needs its own quotes.

## 🧑‍🏫 Senior engineer notes


- Deprecated since v20 (use `@switch`).
- A common bug is forgetting the inner quotes: `*ngSwitchCase="loading"` compares with a **property** named `loading` (undefined), not the string `'loading'`.

---
[⬅️ Previous](27-ngif-directive-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](29-inline-component.md)
