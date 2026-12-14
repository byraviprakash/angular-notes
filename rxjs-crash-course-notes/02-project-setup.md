# 02. Project Setup

> ⏱️ Video timestamp: [3:36](https://www.youtube.com/watch?v=yJdh1_FbtjU&t=216s)

## Steps

1. Install **Node.js LTS** from nodejs.org (LTS is more stable than "Current"). Check with `node --version`.
2. Generate a project **without a global CLI install**, using `npx -p` to pin the CLI version:

```bash
npx -p @angular/cli@21 ng new rxjs-course
```

- `-p @angular/cli@21` tells npx which package (and version) to download; `ng new rxjs-course` is the command to run with it.
- The benefit: you can create projects with different CLI versions side by side. A single global `ng` can't do that.
- If you already have `ng` installed globally, `ng new rxjs-course` is the same thing.

3. Answer the prompts: stylesheet format **CSS**, Server-Side Rendering **No** (the video calls it "service engine", but the prompt is about SSR / prerendering).
4. Start the dev server:

```bash
cd rxjs-course
npm start          # same as: ng serve
# open http://localhost:4200
```

## Clean up the starter app

Remove the welcome page so you have a blank playground.

### 💻 Code: cleaned-up root component (Angular 21 file names)

**`src/app/app.html`**

```html
<h1>RxJS course</h1>
<router-outlet />
```

**`src/app/app.ts`**

```ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
})
export class App {}
```

Then delete `app.css` and `app.spec.ts` (and remove `styleUrl` from the decorator, as the video does).

## 🧑‍🏫 Senior engineer notes

- ❗ **Correction (file names):** the video edits `app.component.html` / `app.component.ts`. In an Angular 21 project the CLI generates `app.html`, `app.ts`, `app.css`, `app.spec.ts`, and the class is `App` (not `AppComponent`). Same idea, different names.
- ❗ **Important for everything that follows:** new Angular 21 apps are **zoneless** by default (no `zone.js`). That means if you assign a plain class field inside an async `subscribe` callback, the view may **not** refresh. Store values the template reads in a **signal** (`data = signal(0)` → `this.data.set(x)`) or convert the stream with `toSignal()`. These notes do that everywhere and point it out where the video's approach breaks.
- Don't delete `app.spec.ts` in a real project; in a scratch playground it's fine.

---
[⬅️ Previous](01-introduction-and-tooling.md) · [🏠 Index](README.md) · [Next ➡️](03-observable-and-observer.md)
