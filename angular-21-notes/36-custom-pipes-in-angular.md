# 36. Custom Pipes in Angular

> ⏱️ Video timestamp: [5:41:34](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=20494s)

## Create your own pipe

```bash
ng g pipe custom-pipe/trim-text
ng g pipe custom-pipe/currency-convertor
```

- A pipe is a class with `@Pipe({ name: 'trimText' })` that implements `PipeTransform`.
- `transform(value, ...args)` receives the value before `|` and the arguments after `:`.
- Import the pipe class into the component's `imports`.
- Usage: `{{ name() | trimText:5 }}`, `{{ amount() | currencyConvertor:120 | currency:'INR' }}`.

### 💻 Code: trimText and currencyConvertor pipes

_Source: [commit `a9fd746`](https://github.com/anil-sidhu/angular-21/commit/a9fd746) of the course repo._

**`src/app/app.html`**

```html
<h1>{{title() | trimText | uppercase}}</h1>
<h1>{{name() | trimText:5}}</h1>
<h1>{{name() | trimText:10}}</h1>

<hr>

<h3>{{amount() | currencyConvertor | currency:'INR'}}</h3>
<h3>{{amount() | currencyConvertor:30 | currency:'INR'}}</h3>
<h3>{{amount() | currencyConvertor:120 | currency:'INR'}}</h3>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { TrimTextPipe } from './custom-pipe/trim-text-pipe';
import { CurrencyConvertorPipe } from './custom-pipe/currency-convertor-pipe';
@Component({
  selector: 'app-root',
  imports: [CommonModule,TrimTextPipe,CurrencyConvertorPipe],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  title=signal("Code step by step")
  name=signal("My name is anil sidhu")
  amount=signal(20)

}
```

**`src/app/custom-pipe/currency-convertor-pipe.ts`**

```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'currencyConvertor',
})
export class CurrencyConvertorPipe implements PipeTransform {

  transform(value: number, ...args: number[]): number {

    if (args.length) {
      return value * args[0]
    } else {
      return value * 90;
    }

  }

}
```

**`src/app/custom-pipe/trim-text-pipe.ts`**

```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'trimText',
})
export class TrimTextPipe implements PipeTransform {

  transform(value: string, ...args: number[]): string {
   
    if (args.length) {
      return value.substring(0, args[0])+"...";
    }else{
      return value.substring(0, 10)+"...";
    }

  }

}
```

### Improved version: trimText with default parameters
Later the repo got a cleaner version (`custom-pipes` branch): named parameters with default values and it only adds dots when the text is longer than the limit.

### 💻 Code: TrimPipe with defaults

_Source: [branch `custom-pipes`](https://github.com/anil-sidhu/angular-21/tree/custom-pipes) of the course repo._

**`src/app/app.html`**

```html
<p>{{ text | trimText }}</p>
<p>{{ text | trimText:5 }}</p>
<p>{{ text | trimText:10:'***' }}</p>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, effect, signal } from '@angular/core';
import { TrimPipe } from './pipes/trim-pipe';
@Component({
  selector: 'app-root',
  imports: [CommonModule,TrimPipe],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  text = 'Angular Custom Pipe Example Code Step By Step';
}
```

**`src/app/pipes/trim-pipe.ts`**

```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'trimText'
})
export class TrimPipe implements PipeTransform {

  transform(value: string, limit: number = 10, dots: string = '...'): string {
    if (!value) return '';

    if (value.length > limit) {
      return value.substring(0, limit) + dots;
    }

    return value;
  }

}
```

## 🧑‍🏫 Senior engineer notes


- ❗ **Bug in the first version** (`TrimTextPipe`): it always adds `"..."`, even when the text is shorter than the limit (`"Code"` becomes `"Code..."`). The improved `TrimPipe` fixes this by checking `value.length > limit`. Use the second version.
- Prefer **named parameters with defaults** (`limit = 10, dots = '...'`) over `...args: number[]`; it's typed and self-documenting.
- Pure pipes must not have side effects or depend on mutable external state. Avoid `pure: false` unless you know the performance cost.

---
[⬅️ Previous](35-pipes-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](37-routing-in-angular.md)
