# 19. Angular 22 Control Flow Statements

> ⏱️ Video timestamp: [3:04:24](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=11064s)

## @if / @else if / @else

The built-in control flow (no import needed):

```html
@if (condition) {
  ...
} @else if (otherCondition) {
  ...
} @else {
  ...
}
```

- Examples: login/logout, show/hide toggle, status from a `<select>`.
- `show.set(false)` can be called directly in the template.
- Reading the selected value: `(event.target as HTMLSelectElement).value`.

### 💻 Code: @if / @else examples

_Source: [branch `if-else`](https://github.com/anil-sidhu/angular-21/tree/if-else) of the course repo._

**`src/app/app.html`**

```html
<h1>Control Flow Statement</h1>
<div>
    @if (isLogin()){
        <span> Welcome, User</span>
        <button (click)="handleLogin(false)" >Logout</button>
    } @else{
        <span>Please Login</span>
        <button (click)="handleLogin(true)">Login</button>

    }
</div>
<hr />
<h1>Toggle</h1>
@if (show()){
<button (click)="show.set(false)" >Hide</button>
} @else{
<button (click)="show.set(true)">Show</button>

}

<hr />
<h1>Check Status</h1>
<select (change)="handleStatus($event)" name="" id="">
    <option value="notStarted">Not Started</option>
    <option value="progress">In Progress</option>
    <option value="success">Success</option>
    <option value="error">Error</option>

</select>
<br>
@if (status()=="notStarted"){
    <span>No status</span>
} @else if (status()=="progress"){
    <span style="color: orange;">In Progress</span>
}@else if (status()=="success"){
    <span style="color: green;">Success</span>
}@else if (status()=="error"){
    <span style="color: red;">Error</span>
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
  isLogin= signal(false)
  show=signal(true)
  status=signal('error')

  handleLogin(status:boolean){
    this.isLogin.set(status)
  }
  handleStatus(event:Event){
    let target = event.target as HTMLSelectElement;
    this.status.set(target.value)
  }
}
```

### More @if examples (vote eligibility, grades, toggle, login)

### 💻 Code: More control flow examples

_Source: [branch `control-flow`](https://github.com/anil-sidhu/angular-21/tree/control-flow) of the course repo._

**`src/app/app.html`**

```html
@if(age >= 18){
  <h2>You are eligible for vote</h2>
}

@if(age >= 18){
  <h2>You are eligible for vote</h2>
}
@else {
  <h2>You are not eligible for vote</h2>
}


@if(marks >= 90){
  <h2>Grade A+</h2>
}
@else if(marks >= 75){
  <h2>Grade A</h2>
}
@else if(marks >= 50){
  <h2>Grade B</h2>
}
@else {
  <h2>Fail</h2>
}

<button (click)="toggle()">Toggle</button>

@if(show){
  <h2>This text is visible</h2>
}
@else {
  <h2>This text is hidden</h2>
}


@if(isLoggedIn){
  <button (click)="logout()">Logout</button>
  <h2>Welcome User</h2>
}
@else {
  <button (click)="login()">Login</button>
}
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 age = 20;
marks = 75;

 show = true;

  toggle() {
    this.show = !this.show;
  }

   isLoggedIn = false;

  login() {
    this.isLoggedIn = true;
  }

  logout() {
    this.isLoggedIn = false;
  }
}
```

## 🧑‍🏫 Senior engineer notes


- `@if` can store the result: `@if (user(); as u) { Hello {{u.name}} }`. This is handy with signals that can be `undefined`.
- Prefer `@if` over `*ngIf` in all new code: no import needed, better type narrowing, faster. Run `ng generate @angular/core:control-flow` to migrate old templates automatically.
- The second example uses plain fields (`show`, `isLoggedIn`) toggled by click events. That works, but for consistency with OnPush, make them signals.

---
[⬅️ Previous](18-style-options-and-rules-in-angular-22.md) · [🏠 Index](README.md) · [Next ➡️](20-for-and-for-loop-in-angular.md)
