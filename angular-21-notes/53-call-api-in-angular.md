# 53. Call API in Angular

> ⏱️ Video timestamp: [8:32:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=30720s)

## GET request in a service

1. Inject `HttpClient` in the service: `constructor(private http: HttpClient){}`.
2. Return the Observable: `getProducts() { return this.http.get<any>(this.apiURL) }`.
3. In the component, call it in `ngOnInit` and **subscribe**: `this.productService.getProducts().subscribe(data => this.productData.set(data.products))`.
4. Render with `@for`.

### 💻 Code: Call the products API

_Source: [branch `services`](https://github.com/anil-sidhu/angular-21/tree/services) of the course repo._

**`src/app/app.css`**

```css
.product-ul{
    border-bottom: 1px solid #ccc;
    padding: 5px;
}
```

**`src/app/app.html`**

```html
<h1>Product List</h1>

<ul>
    @for(product of productData(); track product.id){
        <ul class="product-ul">
            <li>Name : {{product.title}}</li>
            <li>Price : {{product.price}}</li>
            <li>Category : {{product.category}}</li>

        </ul>
    }
</ul>
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { Products } from './services/products';
@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  productData:any=signal("")
  constructor(private productService:Products){

  }
  ngOnInit(){
    this.productService.getProducts().subscribe((data)=>{
      console.log(data.products);
      this.productData.set(data.products)
      
    })
  }
 
}
```

**`src/app/services/products.ts`**

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class Products {
  apiURL="https://dummyjson.com/products"
  constructor(private http:HttpClient){

  }
  getProducts(){
    return this.http.get<any>(this.apiURL)
  }
  
}
```

## 🧑‍🏫 Senior engineer notes


- Always handle errors: `.subscribe({ next: data => ..., error: err => this.error.set('Could not load products') })`. Show loading and error states in the UI.
- HTTP observables complete after one response, so you don't need to unsubscribe from them. Long-lived streams (route params, `valueChanges`) do need cleanup (`takeUntilDestroyed()`).
- `http.get<any>` throws away type safety, which the next lesson fixes with interfaces.

---
[⬅️ Previous](52-api-in-angular-22.md) · [🏠 Index](README.md) · [Next ➡️](54-interface-for-api-data-in-angular-22.md)
