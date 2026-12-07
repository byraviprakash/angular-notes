# 51. Services in Angular

> ⏱️ Video timestamp: [8:16:18](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=29778s)

## Services and dependency injection

- A **service** is a class for logic/data that is shared across components (API calls, state, helpers). Generate: `ng g s services/product-service`.
- `@Injectable({ providedIn: 'root' })` → Angular creates **one instance** for the whole app and gives it to whoever asks (dependency injection).
- Inject in a component: `constructor(private productService: ProductService) {}`.
- The service's constructor runs only **once** ("service called" is logged one time).

### 💻 Code: Product service with local data

_Source: [commit `8203aaa`](https://github.com/anil-sidhu/angular-21/commit/8203aaa) of the course repo._

**`src/app/app.html`**

```html
<h1>Products</h1>
<button (click)="loadData()" >Load Data</button>
<ul>
    @for(product of productData(); track product.id){
        <li>{{product.name}}, {{product.price}}</li>
    }
</ul>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import {  Component, signal} from '@angular/core';
import { ProductService } from './services/product-service';
@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  productData:any=signal("");
 constructor(private productService:ProductService){}


loadData(){
let data = this.productService.getProducts();
  console.log(data);
  this.productData.set(data)
  
}
}
```

**`src/app/services/product-service.ts`**

```ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class ProductService {
  constructor(){
    console.log("service called");

  }

  getProducts(){
    return [
      {id:1,name:'Mobile',price:1000},
      {id:2,name:'Laptop',price:5000},
      {id:3,name:'machine',price:3000},
      {id:4,name:'watch',price:500},

    ]
  }
}
```

### Extra in the repo: component lifecycle (branch `life-cycle-methods`)
This lesson is in the repo just before services. Lifecycle hooks: `constructor` → `ngOnChanges` (when an `@Input` changes) → `ngOnInit` (once, after inputs are set) → `ngDoCheck` → … → `ngOnDestroy` (when removed, e.g. hidden by `@if`). Newer render hooks: `afterNextRender()` (once after the next render) and `afterEveryRender()` (after every render).

### 💻 Code: Lifecycle methods

_Source: [branch `life-cycle-methods`](https://github.com/anil-sidhu/angular-21/tree/life-cycle-methods) of the course repo._

**`src/app/app.html`**

```html
<h1>{{name}}</h1>

<button (click)="updateName()" >Update Name</button>
<button (click)="updateCounter()" >Update Counter</button>
<button (click)="toggle()" >Toggle Child</button>


@if(showChild){
<app-child [count]="count" ></app-child>
}
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { afterEveryRender, afterNextRender, Component} from '@angular/core';
import { Child } from './child/child';
@Component({
  selector: 'app-root',
  imports: [CommonModule,Child],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 
  name="anil"
  count=0;
  showChild=true
constructor(){
  // console.warn("constructor");
  // this.name="sid"

  afterNextRender(()=>{
    console.warn("first re-render");
    
  })

  afterEveryRender(()=>{
    console.warn("every re-render");

  })
  
}
// ngOnInit(){
//   console.warn("ngOnInit");
//   this.name="sidhu"
  
// }

// ngDoCheck(){
//   console.warn("ngDoCheck");
  
// }

updateName(){
  this.name="Peter"
}

updateCounter(){
  this.count++
}
toggle(){
  this.showChild=!this.showChild
}
}
```

**`src/app/child/child.html`**

```html
<h1 style="color: orange;" >{{count}}</h1>
```

**`src/app/child/child.ts`**

```ts
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-child',
  imports: [],
  templateUrl: './child.html',
  styleUrl: './child.css',
})
export class Child {
@Input() count=0;

// ngOnChanges(){
//   console.warn("ngOnChanges");
  
// }

// ngOnDestroy(){
//   console.warn("ngOnDestroy");
  
// }


}
```

## 🧑‍🏫 Senior engineer notes


- Use `inject()`: `private productService = inject(ProductService);`.
- Lifecycle notes for the repo extra: use **`ngOnInit`** for initial data loading (inputs are available), not the constructor; avoid `ngDoCheck` (it runs very often). With signal inputs, `computed`/`effect` replace most `ngOnChanges` use cases.
- `afterNextRender` / `afterEveryRender` are for direct DOM work (measuring, third-party widgets). They don't run during server-side rendering.

---
[⬅️ Previous](50-template-driven-forms.md) · [🏠 Index](README.md) · [Next ➡️](52-api-in-angular-22.md)
