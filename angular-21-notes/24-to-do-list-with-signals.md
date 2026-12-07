# 24. To-Do List with Signals

> ⏱️ Video timestamp: [3:58:38](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=14318s)

## Mini project: To-Do list

- `tasks` = signal array of `{id, title, completed}`.
- `title` = signal bound to the input.
- **Add**: `tasks.update(item => [...item, {...}])`, then clear the input with `title.set('')`.
- **Delete**: `tasks.update(tasks => tasks.filter(task => task.id != id))`.
- `@for ... track task.id` with `@empty` for "No Task found".

### 💻 Code: To-Do list

_Source: [branch `to-do-with-signals`](https://github.com/anil-sidhu/angular-21/tree/to-do-with-signals) of the course repo._

**`src/app/app.css`**

```css
.task-list {
    display: flex;
    justify-content: space-between;
    width: 400px;
    padding: 5px;
    border-bottom: 1px solid #ccc;
}
ul{
    margin: 0;
    padding: 0;
}
```

**`src/app/app.html`**

```html
<h1>To-Do List</h1>
<input type="text" [value]="title()" (input)="title.set($event.target.value)" placeholder="enter task">
<button (click)="addTask()" >Add Task</button>
<ul>
@for(task of tasks(); track task.id){
    <li class="task-list "> <span>{{$index+1}}</span>
        <span>{{task.title}}</span>
        <span><button (click)="deleteTask(task.id)" >delete</button></span></li>
}
@empty{
    <span>No Task found</span>
}
</ul>
```

**`src/app/app.ts`**

```ts

import { Component, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-root',
  imports: [FormsModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  tasks = signal([
    { id: 0, title: "Team lunch", completed: false }
  ])
  title = signal('')

  addTask() {
    if (this.title()) {
      this.tasks.update((item) => (
        [...item, { id: this.tasks().length, title: this.title(), completed: false }]
      ))
      this.title.set('');
    }

  }
  deleteTask(id: number) {
    this.tasks.update((tasks) => tasks.filter((task) => task.id != id))
  }

}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Bug in the example**: the new id is `this.tasks().length`. After deleting a task, the next added task can get an **id that already exists**, and duplicate ids break `track task.id`. Use a unique id instead:

```ts
{ id: Date.now(), title: this.title(), completed: false }
// or: id: crypto.randomUUID()  (then type id as string)
```

- Trim the input before checking: `if (this.title().trim())`, so tasks with only spaces aren't added.
- Next steps to practise: toggle `completed`, a `computed` "remaining tasks" counter, and saving to `localStorage` with an `effect`.

---
[⬅️ Previous](23-angular-signals-getter-and-setter.md) · [🏠 Index](README.md) · [Next ➡️](25-directives-in-angular-22.md)
