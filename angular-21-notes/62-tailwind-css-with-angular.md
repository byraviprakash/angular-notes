# 62. Tailwind CSS with Angular

> ⏱️ Video timestamp: [10:14:01](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=36841s)

## Setup (Tailwind v4)

```bash
npm install tailwindcss @tailwindcss/postcss postcss --force
```

1. Create **`.postcssrc.json`** in the project root with the `@tailwindcss/postcss` plugin.
2. In **`src/styles.css`** add `@import "tailwindcss";`.
3. Restart `ng serve` and use utility classes: `text-4xl`, `text-orange-500`, `p-2`, `flex`, `bg-green-500`, `rounded-xs`, `shadow-md`, `max-w-lg`…

> Tailwind v4 needs **no `tailwind.config.js`** and no `@tailwind base/components/utilities` lines (that was v3). This follows the official Tailwind "Angular" guide.

### Setup

### 💻 Code: Tailwind setup

_Source: [branch `tailwind-css-setup`](https://github.com/anil-sidhu/angular-21/tree/tailwind-css-setup) of the course repo._

**`.postcssrc.json`**

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

**`package.json`**

```jsonc
// package.json (excerpt)
"dependencies": {
    "@angular/common": "^21.0.0",
    "@angular/compiler": "^21.0.0",
    "@angular/core": "^21.0.0",
    "@angular/forms": "^21.0.0",
    "@angular/platform-browser": "^21.0.0",
    "@angular/router": "^21.0.0",
    "@tailwindcss/postcss": "^4.1.18",
    "postcss": "^8.5.6",
    "rxjs": "~7.8.0",
    "tailwindcss": "^4.1.18",
    "tslib": "^2.3.0"
  }
```

**`src/app/app.html`**

```html
<h1 class=" text-4xl text-orange-500 p-2">
    User Management
</h1>
<ul class="flex">
    <li><a class="bg-green-500 p-1 rounded-xs text-white m-1" routerLink="">User List</a></li>
   <li><a class="bg-green-500 p-1 rounded-xs text-white m-1" routerLink="/add">Add User</a></li>

</ul>
<router-outlet></router-outlet>
```

**`src/app/components/user-list/user-list.html`**

```html
<h1>User List</h1>

<ul>
    @for(user of usersData(); track user.id){
      <div class="user-ul">
          <ul >
            <li> Name :{{user.name}}</li>
            <li> Age :{{user.age}}</li>
            <li> Email :{{user.email}}</li>
            <li> id :{{user.id}}</li>
        </ul>
       <div>
         <button class="bg-red-500 p-1 rounded-xs text-white m-1 cursor-pointer" (click)="deleteUser(user.id)" >Delete</button>
         <button class="bg-orange-500 p-1 rounded-xs text-white m-1 cursor-pointer " (click)="editUser(user.id)" >Edit</button>
       </div>
      </div>
    }
</ul>
```

**`src/styles.css`**

```css
@import "tailwindcss";

.error{
    color: red;
    padding-left: 10px;
}
```

### Styling the CRUD app with Tailwind

### 💻 Code: User CRUD styled with Tailwind

_Source: [branch `style-with-tailwind`](https://github.com/anil-sidhu/angular-21/tree/style-with-tailwind) of the course repo._

**`src/app/components/add-user/add-user.html`**

```html


   <div class="user-ul max-w-lg shadow-md m-4 p-4 rounded-lg">
    <h1 class="text-2xl text-orange-600">Add New User</h1>
    <input 
    class="w-full border border-gray-300 rounded px-3 py-2 mb-4"
    type="text" placeholder="enter name" name="name" [formControl]="name">
    <br><br>

     <input 
      class="w-full border border-gray-300 rounded px-3 py-2 mb-4"
     type="text" placeholder="enter email" name="email" [formControl]="email">
    <br><br>

     <input  class="w-full border border-gray-300 rounded px-3 py-2 mb-4"
     type="text" placeholder="enter age" name="age" [formControl]="age">
    <br><br>

    <button 
     class="bg-orange-500 p-1 rounded-xs text-white m-1 cursor-pointer " 
     (click)="addUser()" >Add User</button>
</div>
```

**`src/app/components/edit-user/edit-user.html`**

```html
<h1>Edit User</h1>

<div class="user-ul max-w-lg shadow-md m-4 p-4 rounded-lg">
    <h1 class="text-2xl text-orange-600">Edit User</h1>
    <input  class="w-full border border-gray-300 rounded px-3 py-2 mb-4"
    type="text" placeholder="enter name" name="name" [formControl]="name">
    <br><br>

     <input  class="w-full border border-gray-300 rounded px-3 py-2 mb-4"
     type="text" placeholder="enter email" name="email" [formControl]="email">
    <br><br>

     <input  class="w-full border border-gray-300 rounded px-3 py-2 mb-4"
     type="text" placeholder="enter age" name="age" [formControl]="age">
    <br><br>

    <button class="bg-orange-500 p-1 rounded-xs text-white m-1 cursor-pointer " 
    (click)="editUser()" >Update User</button>
</div>
```

**`src/app/components/user-list/user-list.html`**

```html
<h1 class="text-2xl text-orange-700 text-center">User List</h1>

<ul>
    @for(user of usersData(); track user.id){
      <div class="user-ul max-w-lg shadow-md m-4 p-4 rounded-lg">
          <ul class="space-y-2 text-gray-800" >
            <li class="flex justify-between">
              <span> Name :</span>
              <span> {{user.name}}</span>
            </li>
            <li class="flex justify-between">
              <span> Age :</span>
              <span> {{user.age}}</span>
            </li>
            <li class="flex justify-between">
              <span> Email :</span>
              <span> {{user.email}}</span>
            </li>
            <li class="flex justify-between">
              <span> Id :</span>
              <span> {{user.id}}</span>
            </li>
        </ul>
       <div>
         <button class="bg-red-500 p-1 rounded-xs text-white m-1 cursor-pointer" (click)="deleteUser(user.id)" >Delete</button>
         <button class="bg-orange-500 p-1 rounded-xs text-white m-1 cursor-pointer " (click)="editUser(user.id)" >Edit</button>
       </div>
      </div>
    }
</ul>
```

## 🧑‍🏫 Senior engineer notes


- `npm install ... --force` is not needed normally. Only use `--force`/`--legacy-peer-deps` when you understand the peer-dependency conflict; it can install incompatible versions.
- `tailwindcss`, `@tailwindcss/postcss` and `postcss` are build tools, so they belong in **`devDependencies`** (`npm i -D`). The repo put them in `dependencies`; it works, but it's not clean.
- Don't mix three styling systems (Tailwind + Material + custom CSS) without a plan. Pick one primary system.
- With Tailwind, `<br><br>` for spacing is unnecessary; use margin utilities (`mb-4`).

---
[⬅️ Previous](61-call-put-api-to-update-data.md) · [🏠 Index](README.md) · [Next ➡️](63-material-ui-with-angular.md)
