# 54. Interface for API Data in Angular 22

> ⏱️ Video timestamp: [8:42:52](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=31372s)

## Typing the API response

- Create an **interface** that matches the JSON (`Product`) and one for the wrapper (`productsAPIResponse { products: Product[] }`).
- Use the generic: `this.http.get<productsAPIResponse>(url)`, so `data.products` is typed.
- The signal is typed too: `signal<Product[] | undefined>(undefined)`.
- Benefit: autocomplete and compile errors for typos like `product.titel`.

> Tip: paste a sample JSON response into a "JSON to TypeScript" tool to generate interfaces quickly.

### 💻 Code: Product interfaces

_Source: [commit `2733bab`](https://github.com/anil-sidhu/angular-21/commit/2733bab) of the course repo._

**`src/app/app.ts`**

```ts

import { CommonModule } from '@angular/common';
import { Component, signal } from '@angular/core';
import { Products } from './services/products';
import { Product } from './services/productDatType';
@Component({
  selector: 'app-root',
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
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

**`src/app/services/productDatType.ts`**

```ts
export interface productsAPIResponse{
    products:Product[]
}

export interface Product {
  id: number;
  title: string;
  description: string;
  category: string;
  price: number;
  discountPercentage: number;
  rating: number;
  stock: number;
  tags: string[];
  brand: string;
  sku: string;
  weight: number;
  dimensions: object;
  warrantyInformation: string;
  shippingInformation: string;
  availabilityStatus: string;
  reviews: [];
  returnPolicy: string;
  minimumOrderQuantity: number;
  meta: object;
  images: string[];
  thumbnail: string;
}
```

**`src/app/services/products.ts`**

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { productsAPIResponse } from './productDatType';

@Injectable({
  providedIn: 'root',
})
export class Products {
  name:string="anil"
  num:number=10
  apiURL="https://dummyjson.com/products"
  constructor(private http:HttpClient){

  }
  getProducts(){
    return this.http.get<productsAPIResponse>(this.apiURL)
  }
  
}
```

## 🧑‍🏫 Senior engineer notes


- `HttpClient` generics are a **promise, not a check**: TypeScript trusts you that the server returns that shape. For untrusted APIs, validate at runtime (e.g. with `zod`).
- Use `object` / `[]` types carefully: `dimensions: object` and `reviews: []` (an empty-tuple type!) are too loose/wrong. Define `Dimensions` and `Review` interfaces, and use `Review[]`.
- Naming: interfaces/types in PascalCase (`ProductsApiResponse`, `User`). The repo's `productsAPIResponse` and `users` are lowercase.

---
[⬅️ Previous](53-call-api-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](55-dynamic-routing-with-api.md)
