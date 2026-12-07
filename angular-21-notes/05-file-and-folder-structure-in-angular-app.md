# 05. File and Folder Structure in Angular App

> ⏱️ Video timestamp: [34:15](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=2055s)

## Project structure (Angular 21, standalone)

```text
angular-21-tut/
├── .vscode/              # VS Code recommended extensions, debug & task config
├── node_modules/         # installed packages (never edit, never commit)
├── public/               # static assets copied as-is (favicon.ico, images…)
├── src/
│   ├── app/
│   │   ├── app.ts        # root component class (App)
│   │   ├── app.html      # root component template
│   │   ├── app.css       # root component styles (scoped)
│   │   ├── app.spec.ts   # unit test for App
│   │   ├── app.config.ts # application-wide providers (router, http, …)
│   │   └── app.routes.ts # route definitions
│   ├── index.html        # the single HTML page; contains <app-root>
│   ├── main.ts           # entry point: bootstraps App
│   └── styles.css        # global styles
├── angular.json          # CLI workspace/build configuration
├── package.json          # dependencies and npm scripts
├── tsconfig*.json        # TypeScript configuration
├── .editorconfig / .gitignore
└── README.md
```

## How the app starts
1. The browser loads **`index.html`**, which has the `<app-root></app-root>` tag.
2. **`main.ts`** calls `bootstrapApplication(App, appConfig)`.
3. Angular finds the component whose `selector` is `app-root` (our `App`) and renders `app.html` inside that tag.
4. **`app.config.ts`** registers global providers like the router.

> Note: Since Angular 20 the CLI uses shorter file names: `app.ts` instead of `app.component.ts`, class `App` instead of `AppComponent`.

### 💻 Code: default generated files

_Source: initial commit of the course repo (`angular-21-tut`)._

**`src/index.html`**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Angular21Tut</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

**`src/main.ts`**

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

**`src/app/app.config.ts`**

```ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';

import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes)
  ]
};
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
  protected readonly title = signal('angular-21-tut');
}
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';

export const routes: Routes = [];
```

**`package.json`** (scripts & dependencies)

```json
{
  "name": "angular-21-tut",
  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  },
  "dependencies": {
    "@angular/common": "^21.0.0",
    "@angular/compiler": "^21.0.0",
    "@angular/core": "^21.0.0",
    "@angular/forms": "^21.0.0",
    "@angular/platform-browser": "^21.0.0",
    "@angular/router": "^21.0.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  },
  "devDependencies": {
    "@angular/build": "^21.0.2",
    "@angular/cli": "^21.0.2",
    "@angular/compiler-cli": "^21.0.0",
    "jsdom": "^27.1.0",
    "typescript": "~5.9.2",
    "vitest": "^4.0.8"
  }
}
```

> Notice there is **no `zone.js`** dependency: Angular 21 apps are zoneless by default.

## 🧑‍🏫 Senior engineer notes


- Commit `package-lock.json` (the course repo does). It guarantees everyone installs the same versions. Never commit `node_modules/` or `dist/`.
- Suggested structure as the app grows: `src/app/core/` (singletons: services, interceptors, guards), `src/app/shared/` (reusable UI, pipes, directives), `src/app/features/<feature>/` (pages + their components + routes). Organise by **feature**, not by file type.
- `app.config.ts` is the place for app-wide providers (`provideRouter`, `provideHttpClient(withInterceptors(...))`, animations, etc.).

---
[⬅️ Previous](04-first-code-or-hello-world-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](06-angular-interpolation.md)
