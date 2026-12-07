# 33. To-Do App in Angular with Signals

> ⏱️ Video timestamp: [5:19:22](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=19162s)

## To-Do app

This section builds the To-Do app again with signals (add a task, list with `@for` / `@empty`, delete with `filter`).

> ℹ️ The course repo has only one To-Do branch (`to-do-with-signals`, "part 1 completed"). Its full code is in section **24. To-Do List with Signals**. Code written in this later part of the video that is not in the repo can't be copied here.

### Suggested improvement (not from the video): use the global store pattern

```ts
// store/todo-store.ts  (suggested, not from the repo)
import { Injectable, computed, signal } from '@angular/core';

export interface Task { id: number; title: string; completed: boolean; }

@Injectable({ providedIn: 'root' })
export class TodoStore {
  tasks = signal<Task[]>([]);
  pending = computed(() => this.tasks().filter(t => !t.completed).length);

  add(title: string) {
    if (!title.trim()) return;
    this.tasks.update(list => [...list, { id: Date.now(), title, completed: false }]);
  }
  toggle(id: number) {
    this.tasks.update(list => list.map(t => t.id === id ? { ...t, completed: !t.completed } : t));
  }
  remove(id: number) {
    this.tasks.update(list => list.filter(t => t.id !== id));
  }
}
```

## 🧑‍🏫 Senior engineer notes


- The same id bug from section 24 applies: never derive ids from `array.length`.
- Moving the To-Do logic into a store service (as suggested above) makes components thin and lets you unit-test the logic without the DOM.

---
[⬅️ Previous](32-global-state-with-signals.md) · [🏠 Index](README.md) · [Next ➡️](34-make-angular-component-without-cli.md)
