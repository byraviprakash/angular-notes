# 31. Pass Data from Child to Parent Component

> ⏱️ Video timestamp: [4:59:11](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=17951s)

## @Output() + EventEmitter

1. In the child: `@Output() selectedUser = new EventEmitter()`.
2. The child sends data up: `this.selectedUser.emit(name)`.
3. The parent listens like a DOM event: `(selectedUser)="selectedUser($event)"`. `$event` is the emitted value.

The example has **Select** (show the selected name in the parent) and **Delete** (parent removes the user from its signal array).

### 💻 Code: Child to parent with @Output

_Source: [branch `pass-data-from-child-to-parent`](https://github.com/anil-sidhu/angular-21/tree/pass-data-from-child-to-parent) of the course repo._

**`src/app/app.html`**

```html
<h3>Selected User {{selectUserName()}}</h3>
<br>
<input type="text" 
(input)="newUser.set($event.target.value)"
 placeholder="enter new user name">
<button (click)="addNewUser()" >Add new User</button>

@for(user of users();track user){
<app-child  
[userName]="user"
(selectedUser)="selectedUser($event)"
(deleteUser)="deleteUser($event)"
></app-child>
}   
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { Child } from './child/child';

@Component({
  selector: 'app-root',
  imports: [CommonModule, Child],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  users = signal(['anil', 'peter', 'sam', 'bruce'])
  newUser = signal('')
  selectUserName = signal('')

  addNewUser() {
    this.users.update((data) => ([...data, this.newUser()]))
  }

  selectedUser(name: string) {

    this.selectUserName.set(name)

  }
  deleteUser(name: string) {
    console.log(name);
    this.users.update((data)=>data.filter((item)=>item!=name))
  }


}
```

**`src/app/child/child.html`**

```html
<li class="list">{{userName}} 
    <button (click)="whichUser(userName)" >Select</button>
    <button (click)="delete(userName)" >Delete</button>

</li>
```

**`src/app/child/child.ts`**

```ts
import { Component, EventEmitter, Input, Output,  } from '@angular/core';

@Component({
  selector: 'app-child',
  imports: [],
  templateUrl: './child.html',
  styleUrl: './child.css',
})
export class Child {
@Input() userName:string|undefined
@Output() selectedUser= new EventEmitter()
@Output() deleteUser= new EventEmitter()

whichUser(name:string | undefined){
  this.selectedUser.emit(name)
}
delete(name:string | undefined){
  this.deleteUser.emit(name)
}
} 
    
```

## 🧑‍🏫 Senior engineer notes


- **Modern API**: use **`output()`** instead of `@Output() + EventEmitter`:

```ts
import { output } from '@angular/core';
selectedUser = output<string>();
deleteUser = output<string>();
// ...
this.selectedUser.emit(name);
```

- Type your outputs (`output<string>()` or `new EventEmitter<string>()`). The example's untyped `EventEmitter` makes `$event` `any` in the parent.
- Pass the input to the methods as `string`, not `string | undefined`. With `input.required<string>()` the `undefined` disappears.
- Naming tip: outputs are events, so name them like events: `userSelected`, `userDeleted`.

---
[⬅️ Previous](30-pass-data-from-parent-to-child-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](32-global-state-with-signals.md)
