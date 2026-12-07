# 27. ngIf Directive in Angular

> ⏱️ Video timestamp: [4:25:22](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=15922s)

## *ngIf

```html
<h1 *ngIf="isLogin()">Welcome User</h1>

<!-- with else -->
<h1 *ngIf="isLogin(); else loginBlock">Welcome User</h1>
<ng-template #loginBlock>
  <h1>Please login</h1>
</ng-template>
```

- Adds the element to the DOM only when the condition is truthy (it is **removed**, not hidden).
- The `else` branch needs an `<ng-template>` with a template reference variable (`#loginBlock`).
- Needs `NgIf` / `CommonModule` in `imports`.

The lesson's code is in the **Directives** section: `<h1 *ngIf="isLogin()">Welcome User</h1>` with `isLogin = signal(true)`.

## 🧑‍🏫 Senior engineer notes


- Deprecated since v20 (use `@if`). `*ngIf="user$ | async as user"` was the classic pattern; with signals it becomes `@if (user(); as user)`.
- `*ngIf` **removes** the element (its component is destroyed). To only hide it, use `[hidden]="!visible"` or a class. That matters for components with expensive setup or form state.

---
[⬅️ Previous](26-ngfor-directive-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](28-ngswitch-directive-in-angular.md)
