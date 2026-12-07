# 20. @for and For Loop in Angular

> ⏱️ Video timestamp: [3:16:47](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=11807s)

## @for

```html
@for (item of items(); track item.id) {
  <li>{{item.name}}</li>
} @empty {
  <li>No items</li>
}
```

- **`track` is required**. It tells Angular how to identify each item (use a unique `id`; for a simple string list you can track the value itself).
- Built-in context variables: `$index`, `$first`, `$last`, `$even`, `$odd`, `$count`.
- Example uses `$even` for zebra rows, `$first` → "Admin", `$last` → "Guest", and `$count` for the total.
- `@empty` block shows when the list is empty (used in the To-Do lesson).

### 💻 Code: @for loop

_Source: [branch `for-control-flow`](https://github.com/anil-sidhu/angular-21/tree/for-control-flow) of the course repo._

**`src/app/app.html`**

```html
<h1>for | Control Flow Statement</h1>

<div>
    <ul>
    @for(user of users(); track user){
    <li>{{user}}</li>
    }      
    </ul>

    <hr />

    <ul  >
        @for(user of usersDetail();track user.id){
            <li [style.backgroundColor]="$even?'#ccc':'#fff'" > 
                <span>{{$index+1}} {{user.name + " "+ user.surname}}
                     @if($first){<span style="color: red;">Admin</span>}
                     @if($last){<span style="color: orange;">Guest</span>}

            </span>
            
            <span>@if($count==$index+1){ <span><b>Total Users</b> {{$count}}</span> }</span>
        </li>
        }
    </ul>
</div> 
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
  users=signal(["Anil","Sam","Peter","Bruce"])
  usersDetail=signal([
    { id:1, name:"Anil", surname:"sidhu", email:"anil@test.com"},
    { id:2, name:"sam", surname:"singh", email:"sam@test.com"},
    { id:3, name:"Peter", surname:"parker", email:"peter@test.com"},
    { id:4, name:"bruce", surname:"wayen", email:"bruce@test.com"},

  ])
}
```

## 🧑‍🏫 Senior engineer notes


- **Choose `track` carefully**: track a stable unique id (`track user.id`). `track $index` is acceptable only for static lists; with insertions/deletions it causes DOM re-creation and lost input state.
- Tracking by the value itself (`track user` for strings) breaks if the list can contain **duplicates**.
- Use CSS (`li:nth-child(even)`) for zebra stripes when possible; `$even` is useful when the logic is not purely visual.

---
[⬅️ Previous](19-angular-22-control-flow-statements.md) · [🏠 Index](README.md) · [Next ➡️](21-switch-and-switch-statement-in-angular.md)
