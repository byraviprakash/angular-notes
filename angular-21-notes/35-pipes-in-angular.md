# 35. Pipes in Angular

> ⏱️ Video timestamp: [5:31:19](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=19879s)

## Built-in pipes

Pipes **transform a value for display** in the template: `{{ value | pipeName:arg1:arg2 }}`. Import `CommonModule` (or the single pipe like `UpperCasePipe`, `DatePipe`).

| Pipe | Example | Output |
|---|---|---|
| `uppercase` / `lowercase` | `{{'abc' \| uppercase}}` | `ABC` |
| `titlecase` | `{{'code step by step' \| titlecase}}` | `Code Step By Step` |
| `currency` | `{{10000 \| currency:'USD'}}` / `'INR'` / `'EUR'` | `$10,000.00` / `₹10,000.00` |
| `date` | `{{today \| date:'short'}}`, `'full'`, `'dd'`, `'MM'`, `'yy'` | formatted date |
| `json` | `{{user() \| json}}` | object as JSON text (debugging) |
| others | `number`, `percent`, `slice`, `async`, `keyvalue` | |

Pipes can be **chained**: `{{ title() | trimText | uppercase }}`.

### First draft of the lesson

### 💻 Code: Pipes, first draft

_Source: [commit `fb044c3`](https://github.com/anil-sidhu/angular-21/commit/fb044c3) of the course repo._

**`src/app/app.html`**

```html
<h1>{{title() | uppercase}}</h1>
<h1>{{title() | titlecase}}</h1>

<input type="text" (input)="title.set($event.target.value)" >

<hr>
{{ price | currency:'INR' }}
{{ price | currency:'USD' }}
{{ price | currency }}
{{ price | currency:'EUR' }}
 

<hr>
<h1>{{date | date:'dd'}}</h1>
<h1>{{date | date:'MM'}}</h1>
<h1>{{date | date:'YY'}}</h1>
<h1>{{date | date:'short'}}</h1>
<h1>{{date | date:'full'}}</h1>

<h1>{{date | date:'dd/mm/yy'}}</h1>
<h1>{{object | json}}</h1>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {

}
 
```

### Final code of the lesson

### 💻 Code: Built-in pipes

_Source: [branch `piples`](https://github.com/anil-sidhu/angular-21/tree/piples) of the course repo._

**`src/app/app.html`**

```html
<h1>{{title() | uppercase}}</h1>
<h1>{{title() | titlecase}}</h1>
<hr />
<h1>{{name() | titlecase }}</h1>
<input type="text" (input)="name.set($event.target.value)">
<hr />
<!-- <h3>I bought a {{mobile | titlecase}} mobile on  {{date | date}} in  {{amount | currency:'USD'}}</h3> -->

<h1>{{amount | currency:'USD'}}</h1>
<hr>
<h1>{{today | date}}</h1>
<h1>{{today | date:'mm'}}</h1>
<h1>{{today | date:'dd'}}</h1>
<h1>{{today | date:'yy'}}</h1>
<h1>{{today | date:'short'}}</h1>
<h1>{{today | date:'full'}}</h1>

<hr>
<h2>{{user() | json}}</h2>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
@Component({
  selector: 'app-root',
  imports:[CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  title=signal("code step by step")
  name=signal("");

  amount=10000;
  date="8-24-2025";
  mobile="samsung"
  today= new Date()
  user=signal({name:'anil',age:29,email:"code@test.com"})
}
 
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Correction (date formats)**: in Angular's `date` pipe **`mm` means minutes and `MM` means month**. The lesson's `date:'mm'` / `date:'dd/mm/yy'` shows **minutes** where a month was intended. Use `date:'dd/MM/yy'`. Also `YY`/`YYYY` is the **week-based year**; for the normal calendar year use `yy`/`yyyy`.
- ❗ `date = "8-24-2025"` is not a standard date string, and browsers may parse it differently. Use ISO format `"2025-08-24"` or a `Date` object.
- `currency` without a code defaults to **USD** (configurable with the `DEFAULT_CURRENCY_CODE` token). For Indian formatting with `₹` and lakh grouping, register the `en-IN` locale.
- Pipes are **pure** by default, so they recalculate only when the input reference changes. That's why pipes are a good replacement for method calls in templates.

---
[⬅️ Previous](34-make-angular-component-without-cli.md) · [🏠 Index](README.md) · [Next ➡️](36-custom-pipes-in-angular.md)
