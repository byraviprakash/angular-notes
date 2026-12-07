# 52. API in Angular 22

> ⏱️ Video timestamp: [8:26:34](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=30394s)

## What is an API?

- An **API** (here: a REST API over HTTP) lets the front end get and change data on a server.
- **HTTP methods**: `GET` (read), `POST` (create), `PUT`/`PATCH` (update), `DELETE` (delete).
- Data is sent as **JSON**. Responses have a **status code** (200 OK, 201 Created, 404 Not Found, 500 Server Error).
- Angular's tool for this is **`HttpClient`** (`@angular/common/http`). Its methods return an **Observable**, and the request runs only when you **`subscribe()`**.
- In Angular 21+, `HttpClient` is **available by default**; no `provideHttpClient()` is needed in `app.config.ts` (add it only to configure interceptors, etc.).
- Test API used in the course: <https://dummyjson.com/products>.

_No code in this section; the code starts in the next one._

## 🧑‍🏫 Senior engineer notes


- Never put secrets (API keys) in Angular code. Everything in the bundle is public.
- For signal-based data loading, look at `httpResource()`: `products = httpResource<ProductsResponse>(() => 'https://dummyjson.com/products');` gives `products.value()`, `products.isLoading()`, `products.error()`.

---
[⬅️ Previous](51-services-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](53-call-api-in-angular.md)
