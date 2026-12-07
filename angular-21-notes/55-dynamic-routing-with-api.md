# 55. Dynamic Routing with API

> ⏱️ Video timestamp: [8:53:07](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=31987s)

## Product list → product details from the API

- Routes: `''` → `ProductList`, `'details/:id'` → `ProductDetails`.
- List: `<a [routerLink]="'details/'+product.id">`.
- Details: read the id with `this.route.snapshot.paramMap.get('id')`, call the API, and find the matching product.
- `snapshot` reads the value **once**; use `paramMap.subscribe` if the same component can be reused for another id.

### 💻 Code: Product list and details

_Source: [branch `data-type-of-api-call, dynamoc-routing-withapi`](https://github.com/anil-sidhu/angular-21/tree/data-type-of-api-call) of the course repo._

**`src/app/app.html`**

```html


<router-outlet></router-outlet>
```

**`src/app/app.routes.ts`**

```ts
import { Routes } from '@angular/router';
import { ProductList } from './components/product-list/product-list';
import { ProductDetails } from './components/product-details/product-details';

export const routes: Routes = [
{
    path:'', component:ProductList
},
{
    path:'details/:id', component:ProductDetails
},
];
```

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';

import { RouterOutlet } from '@angular/router';
import { ProductList } from './components/product-list/product-list';
@Component({
  selector: 'app-root',
  imports: [CommonModule, RouterOutlet,ProductList],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
 
 
}
```

**`src/app/components/product-details/product-details.html`**

```html
<h2>Product Details</h2>
<img [src]="productData()?.thumbnail" />
<ul>
    <li>Name {{productData()?.title}}</li>
    <li>Description {{productData()?.description}}</li>
    <li>Price {{productData()?.price}}</li>
    <li>Rating {{productData()?.rating}}</li>
    <li>Stock {{productData()?.stock}}</li>

</ul>
```

**`src/app/components/product-details/product-details.ts`**

```ts
import { Component, signal } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { Products } from '../../services/products';
import { Product } from '../../services/productDatType';

@Component({
  selector: 'app-product-details',
  imports: [],
  templateUrl: './product-details.html',
  styleUrl: './product-details.css',
})
export class ProductDetails {
   productData=signal<Product| undefined>(undefined)
constructor(private route:ActivatedRoute, private products:Products){

}
ngOnInit(){
  let productId =this.route.snapshot.paramMap.get('id');
  this.products.getProducts().subscribe((data)=>{
    console.log(data.products);
    data.products.filter((item)=>{
      if(item.id.toString()==productId){
        console.log(item);
        this.productData.set(item)
      }
    })
    
  })
  
}
}
```

**`src/app/components/product-list/product-list.html`**

```html
<h1>Product List</h1>
<ul>
    @for(product of productData(); track product.id){
        <ul class="product-ul">
            <a [routerLink]="'details/'+product.id" >{{product.title}}</a>

        </ul>
    }
</ul>
```

**`src/app/components/product-list/product-list.ts`**

```ts
import { Component, signal } from '@angular/core';
import { Product } from '../../services/productDatType';
import { Products } from '../../services/products';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-product-list',
  imports: [RouterLink],
  templateUrl: './product-list.html',
  styleUrl: './product-list.css',
})
export class ProductList {
 productData=signal<Product[]| undefined>(undefined)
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

## 🧑‍🏫 Senior engineer notes


- ❗ **Inefficient pattern**: the details page downloads **all products** and uses `filter` for side effects to find one. The API supports a single item, so call `https://dummyjson.com/products/${id}` directly:

```ts
getProduct(id: string) {
  return this.http.get<Product>(`${this.apiURL}/${id}`);
}
```

- If you do search a list, use `find()`, which returns one item and stops early. Don't use `filter()` just to loop.
- Prefer `[routerLink]="['/details', product.id]"` over string concatenation; it's safer and absolute.

---
[⬅️ Previous](54-interface-for-api-data-in-angular-22.md) · [🏠 Index](README.md) · [Next ➡️](56-json-server-for-api-in-angular.md)
