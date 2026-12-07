# 63. Material UI with Angular

> ⏱️ Video timestamp: [10:30:58](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=37858s)

## Angular Material

```bash
ng add @angular/material
```

`ng add` installs `@angular/material` + `@angular/cdk`, asks for a theme, and adds the theme file, Roboto font and Material Icons.

- Import only the modules you use: `MatButtonModule`, `MatIconModule`, `MatBadgeModule`, `MatCardModule`…
- Button variants (Material 3): `matButton`, `matButton="elevated" | "outlined" | "filled" | "tonal"`, `matIconButton`, `matFab`, `matMiniFab`.
- Copy examples from <https://material.angular.dev/components>.

### Buttons and icons (repo branch is named `bootstrap`, but the content is Angular Material)

### 💻 Code: Material buttons and icons

_Source: [branch `bootstrap`](https://github.com/anil-sidhu/angular-21/tree/bootstrap) of the course repo._

**`package.json`**

```jsonc
// package.json (excerpt)
"dependencies": {
    "@angular/cdk": "^21.1.0",
    "@angular/common": "^21.0.0",
    "@angular/compiler": "^21.0.0",
    "@angular/core": "^21.0.0",
    "@angular/forms": "^21.0.0",
    "@angular/material": "^21.1.0",
    "@angular/platform-browser": "^21.0.0",
    "@angular/router": "^21.0.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  }
```

**`src/app/app.html`**

```html
<section>
  <div class="example-label">Text</div>
  <div class="example-button-row">
    <button matButton>Basic</button>
    <button matButton disabled>Disabled</button>
    <a matButton href="https://www.google.com/" target="_blank">Link</a>
  </div>
</section>
<section>
  <div class="example-label">Elevated</div>
  <div class="example-button-row">
    <button matButton="elevated">Basic</button>
    <button matButton="elevated" disabled>Disabled</button>
    <a matButton="elevated" href="https://www.google.com/" target="_blank">Link</a>
  </div>
</section>
<section>
  <div class="example-label">Outlined</div>
  <div class="example-button-row">
    <button matButton="outlined">Basic</button>
    <button matButton="outlined" disabled>Disabled</button>
    <a matButton="outlined" href="https://www.google.com/" target="_blank">Link</a>
  </div>
</section>

<section>
  <div class="example-label">Filled</div>
  <div class="example-button-row">
    <button matButton="filled">Basic</button>
    <button matButton="filled" disabled>Disabled</button>
    <a matButton="filled" href="https://www.google.com/" target="_blank">Link</a>
  </div>
</section>

<section>
  <div class="example-label">Tonal</div>
  <div class="example-button-row">
    <button matButton="tonal" >Basic</button>
    <button matButton="tonal"  disabled>Disabled</button>
    <a matButton="tonal" href="https://www.google.com/" target="_blank">Link</a>
  </div>
</section>

<section>
  <div class="example-label">Icon</div>
  <div class="example-button-row">
    <div class="example-flex-container">
      <button matIconButton aria-label="Example icon button with a vertical three dot icon">
        <mat-icon>more_vert</mat-icon>
      </button>
      <button matIconButton disabled aria-label="Example icon button with a open in new tab icon">
        <mat-icon>open_in_new</mat-icon>
      </button>
    </div>
  </div>
</section>

<section>
  <div class="example-label">Floating Action Button (FAB)</div>
  <div class="example-button-row">
    <div class="example-flex-container">
      <button matFab aria-label="Example icon button with a delete icon">
        <mat-icon>delete</mat-icon>
      </button>
      <button matFab disabled aria-label="Example icon button with a heart icon">
        <mat-icon>favorite</mat-icon>
      </button>
    </div>
  </div>
</section>

<section>
  <div class="example-label">Mini FAB</div>
  <div class="example-button-row">
    <div class="example-flex-container">
      <button matMiniFab aria-label="Example icon button with a menu icon">
        <mat-icon>menu</mat-icon>
      </button>
      <button matMiniFab disabled aria-label="Example icon button with a home icon">
        <mat-icon>home</mat-icon>
      </button>
    </div>
  </div>
</section>
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
export const routes: Routes = [

];
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';

@Component({
  selector: 'app-root',
  imports: [CommonModule,MatSlideToggleModule,MatButtonModule,MatIconModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 
 
}
```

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
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

**`src/material-theme.scss`**

```scss

// Include theming for Angular Material with `mat.theme()`.
// This Sass mixin will define CSS variables that are used for styling Angular Material
// components according to the Material 3 design spec.
// Learn more about theming and how to use it for your application's
// custom components at https://material.angular.dev/guide/theming
@use '@angular/material' as mat;

html {
  height: 100%;
  @include mat.theme((
    color: (
      primary: mat.$azure-palette,
      tertiary: mat.$blue-palette,
    ),
    typography: Roboto,
    density: 0,
  ));
}

body {
  // Default the application to a light color theme. This can be changed to
  // `dark` to enable the dark color theme, or to `light dark` to defer to the
  // user's system settings.
  color-scheme: light;

  // Set a default background, font and text colors for the application using
  // Angular Material's system-level CSS variables. Learn more about these
  // variables at https://material.angular.dev/guide/system-variables
  background-color: var(--mat-sys-surface);
  color: var(--mat-sys-on-surface);
  font: var(--mat-sys-body-medium);

  // Reset the user agent margin.
  margin: 0;
  height: 100%;
}
```

### Buttons, badges and card

### 💻 Code: Material badge and card

_Source: [branch `material-ui, production-build`](https://github.com/anil-sidhu/angular-21/tree/material-ui) of the course repo._

**`angular.json`**

```jsonc
// angular.json (excerpt: projects > angular-21-tut > architect > build > options)
"styles": [
              "src/material-theme.scss",
              "src/styles.css"
            ]
```

**`package.json`**

```jsonc
// package.json (excerpt)
"dependencies": {
    "@angular/cdk": "~21.1.0",
    "@angular/common": "^21.0.0",
    "@angular/compiler": "^21.0.0",
    "@angular/core": "^21.0.0",
    "@angular/forms": "^21.0.0",
    "@angular/material": "~21.1.0",
    "@angular/platform-browser": "^21.0.0",
    "@angular/router": "^21.0.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  }
```

**`src/app/app.html`**

```html
<h1>Material UI</h1>
<button matButton>Basic</button>
 <button matButton="elevated">Basic</button>
  <button matButton="filled">Basic</button>
   <a matButton="filled" href="https://www.google.com/" target="_blank">Link</a>
    <button matButton="elevated" matBadge="8" matBadgePosition="after">
    Action
  </button>
    <div style="width: 150px;" matBadge="1" matBadgeSize="large" class="demo-section">Text with large badge</div>

 <div style="width: 500px; margin: 40px;">
       <mat-card class="example-card" appearance="outlined">
  <mat-card-header>
    <div mat-card-avatar class="example-header-image"></div>
    <mat-card-title>Shiba Inu</mat-card-title>
    <mat-card-subtitle>Dog Breed</mat-card-subtitle>
  </mat-card-header>
  <img mat-card-image src="https://material.angular.dev/assets/img/examples/shiba2.jpg" alt="Photo of a Shiba Inu">
  <mat-card-content>
    <p>
      The Shiba Inu is the smallest of the six original and distinct spitz breeds of dog from Japan.
      A small, agile dog that copes very well with mountainous terrain, the Shiba Inu was originally
      bred for hunting.
    </p>
  </mat-card-content>
  <mat-card-actions>
    <button matButton>LIKE</button>
    <button matButton>SHARE</button>
  </mat-card-actions>
</mat-card>
 </div>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { MatBadgeModule } from '@angular/material/badge';
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';

@Component({
  selector: 'app-root',
  imports: [MatButtonModule, MatBadgeModule, MatCardModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 
 
}
```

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
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

**`src/material-theme.scss`**

```scss

// Include theming for Angular Material with `mat.theme()`.
// This Sass mixin will define CSS variables that are used for styling Angular Material
// components according to the Material 3 design spec.
// Learn more about theming and how to use it for your application's
// custom components at https://material.angular.dev/guide/theming
@use '@angular/material' as mat;

html {
  height: 100%;
  @include mat.theme((
    color: (
      primary: mat.$azure-palette,
      tertiary: mat.$blue-palette,
    ),
    typography: Roboto,
    density: 0,
  ));
}

body {
  // Default the application to a light color theme. This can be changed to
  // `dark` to enable the dark color theme, or to `light dark` to defer to the
  // user's system settings.
  color-scheme: light;

  // Set a default background, font and text colors for the application using
  // Angular Material's system-level CSS variables. Learn more about these
  // variables at https://material.angular.dev/guide/system-variables
  background-color: var(--mat-sys-surface);
  color: var(--mat-sys-on-surface);
  font: var(--mat-sys-body-medium);

  // Reset the user agent margin.
  margin: 0;
  height: 100%;
}
```

## 🧑‍🏫 Senior engineer notes


- ❗ Naming: the video calls it "Material UI", but **Material UI (MUI) is a React library**. For Angular it's **Angular Material** (`@angular/material`).
- `ng add @angular/material` is the recommended setup; it configures the theme file (`material-theme.scss`), fonts and icons for you, as seen in the repo.
- Angular Material v19+ uses **Material 3** theming with `mat.theme(...)` and CSS variables (`--mat-sys-*`), which you can see in `material-theme.scss`.
- `MatSlideToggleModule` is imported in the first example but not used. Remove unused imports.

---
[⬅️ Previous](62-tailwind-css-with-angular.md) · [🏠 Index](README.md) · [Next ➡️](64-make-angular-production-build.md)
