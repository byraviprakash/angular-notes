# 28. ngSwitch Directive in Angular

## [ngSwitch]

`ngSwitch` is an attribute directive on the container, and `*ngSwitchCase` / `*ngSwitchDefault` are structural directives on the children.

The code below follows the same "status" example used in the `@switch` section, written with `ngSwitch`.

```ts
// app.ts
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
<!-- app.html -->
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
