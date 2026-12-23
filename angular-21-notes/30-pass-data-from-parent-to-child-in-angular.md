# 30. Pass Data from Parent to Child in Angular

## @Input()

1. In the child class: `@Input() userName: string | undefined`.
2. In the parent template: `<app-child [userName]="user"></app-child>`.
3. Data flows **one way, down**: parent → child.

The example adds new users in the parent; each user is rendered by a `Child` component inside `@for`.

### 💻 Code: Parent to child with @Input

**`src/app/app.html`**

```html
<input type="text" 
(input)="newUser.set($event.target.value)"
 placeholder="enter new user name">
<button (click)="addNewUser()" >Add new User</button>

@for(user of users();track user){
<app-child [userName]="user"></app-child>
}
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { Child } from './child/child';

@Component({
  selector: 'app-root',
  imports: [CommonModule,Child],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
users=signal(['john','peter','sam','bruce'])
newUser=signal('')

addNewUser(){
  this.users.update((data)=>([...data, this.newUser()]))
}
}
```

**`src/app/child/child.css`**

```css
.list{
    border-bottom: 1px solid #ccc;
    padding: 4px;
    width: 300px;
}
```

**`src/app/child/child.html`**

```html
<li class="list">{{userName}}</li>
```

**`src/app/child/child.ts`**

```ts
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-child',
  imports: [],
  templateUrl: './child.html',
  styleUrl: './child.css',
})
export class Child {
@Input() userName:string|undefined
}
```

## 🧑‍🏫 Senior engineer notes


- **Modern API**: since Angular 17.1 prefer **signal inputs**:

```ts
import { input } from '@angular/core';
userName = input<string>();              // optional
userName = input.required<string>();     // required, compile error if the parent forgets it
```

Read it as a signal in the template: `{{userName()}}`. Signal inputs work with `computed`/`effect` and replace `ngOnChanges` in most cases.
- Run `ng generate @angular/core:signal-input-migration` to convert decorator inputs.
- Child components should treat inputs as **read-only**. Never modify input data inside the child; emit an event instead.

---
[⬅️ Previous](29-inline-component.md) · [🏠 Index](README.md) · [Next ➡️](31-pass-data-from-child-to-parent-component.md)
