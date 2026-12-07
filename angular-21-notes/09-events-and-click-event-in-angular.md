# 09. Events and Click Event in Angular

> ⏱️ Video timestamp: [1:22:45](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=4965s)

## Event binding

Syntax: `(eventName)="handler()"`. It runs a component method when a DOM event happens.

- `(click)` – button click
- `(input)` – on every key typed in an input
- `(change)` – when an input/select value is committed (blur or select change)
- `(blur)` / `(focus)` – leaving / entering a field
- `(mouseenter)` / `(mouseleave)` – mouse over / out of an element
- `$event` is the native DOM event object; `$event.type` gives the event's name (e.g. `"click"`).

### Example 1: Counter with click event
- Call the method with an argument: `(click)="counter('minus')"`.
- `this.count>0 && this.count--` decrements only when count is above 0.
- Note: `(click)="showUserName"` (without `()`) does **nothing**; you must call the function.

### 💻 Code: Click event: counter

_Source: [branch `click-event-event-binding`](https://github.com/anil-sidhu/angular-21/tree/click-event-event-binding) of the course repo._

**`src/app/app.html`**

```html
<h1>Event Binding</h1>
<button (click)="counter('minus')" >-</button>
<span> {{count}} </span>
<button (click)="counter('plus')" >+</button>
<!-- <button (click)="showUserName" >Show</button> -->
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

  count = 0;
  counter(action: string) {
    if (action == 'minus') {
      this.count>0 && this.count--
    } else {
      this.count++
    }
// this.showUserName();
  }

  showUserName(){
    alert("Hello")
  }
}
```

### Example 2: Common events

### 💻 Code: Different event types

_Source: [branch `events`](https://github.com/anil-sidhu/angular-21/tree/events) of the course repo._

**`src/app/app.css`**

```css
.div1 {
    background-color: red;
    height: 100px;
    width: 100px;
}

.div2 {
    background-color: green;
    height: 100px;
    width: 100px;
}
```

**`src/app/app.html`**

```html
<h1>Events</h1>
<input type="text" (input)="handleEvent($event.type)">
<input type="text" (change)="handleEvent($event.type)">
<button (click)="handleEvent($event.type)">Click</button>
<select name="" (change)="handleEvent($event.type)" id="">
    <option value="">car</option>
    <option value="">bike</option>
    <option value="">mobile</option>
</select>

<input type="text" (blur)="handleEvent($event.type)">
<input type="text" (focus)="handleEvent($event.type)">
<div (mouseleave)="handleEvent($event.type)" class="div1">

</div>

<div (mouseenter)="handleEvent($event.type)"  class="div2">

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

handleEvent(eventName:string){
console.log(eventName);

}

}
```

## 🧑‍🏫 Senior engineer notes


- `this.count>0 && this.count--` works, but in a code review I'd ask for a plain `if (this.count > 0) this.count--;`. Using `&&` as a statement hurts readability.
- `(input)` fires on every keystroke; `(change)` fires when the value is committed (blur/enter for inputs, selection for `<select>`). Pick the one that fits; don't do heavy work on `(input)` without debouncing.
- Key events have filters: `(keyup.enter)="save()"`, `(keydown.escape)="close()"`.
- Since the counter uses a **plain field**, it still updates because Angular marks the component dirty on a template event. If the same value were changed from a `setTimeout` or a subscription, an OnPush/zoneless app would **not** re-render. That's why the course moves to signals.

---
[⬅️ Previous](08-angular-components.md) · [🏠 Index](README.md) · [Next ➡️](10-data-types-in-angular.md)
