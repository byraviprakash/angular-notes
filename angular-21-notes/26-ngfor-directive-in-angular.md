# 26. ngFor Directive in Angular

> ⏱️ Video timestamp: [4:18:15](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=15495s)

## *ngFor

```html
<li *ngFor="let user of users(); let i = index; let first = first; trackBy: trackById">
  {{i + 1}}. {{user}}
</li>
```

- Repeats the element it is placed on for each item.
- Local variables: `index`, `first`, `last`, `even`, `odd`, `count`.
- `trackBy` is optional here (in `@for`, `track` is required).
- Needs `NgFor` / `CommonModule` in `imports`.

The lesson's code is the `*ngFor` part of the **Directives** example (previous section, `app.html`):

```html
<div>
    <ul *ngFor="let user of users()">
        <li>{{user}}</li>
    </ul>
</div>
```

## 🧑‍🏫 Senior engineer notes


- Deprecated since v20 (use `@for`). Migration command: `ng generate @angular/core:control-flow`.
- Without `trackBy`, `*ngFor` tracks by object identity: replacing the array with new objects (e.g. after an HTTP refresh) re-creates every DOM node.

---
[⬅️ Previous](25-directives-in-angular-22.md) · [🏠 Index](README.md) · [Next ➡️](27-ngif-directive-in-angular.md)
