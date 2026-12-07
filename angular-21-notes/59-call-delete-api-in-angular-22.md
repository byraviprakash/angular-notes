# 59. Call Delete API in Angular 22

> ⏱️ Video timestamp: [9:43:20](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=35000s)

## Delete a user (DELETE)

- Service: ``deleteUser(id: number) { return this.http.delete(`${this.url}/${id}`) }``.
- In the list, a **Delete** button calls `deleteUser(user.id)`; after success, reload the list with `getUser()`.

### 💻 Code: Delete user

_Source: [branch `delete-api`](https://github.com/anil-sidhu/angular-21/tree/delete-api) of the course repo._

**`src/app/components/user-list/user-list.css`**

```css
.user-ul{
    border-bottom: 1px solid #ddd;
    padding: 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
}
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
        <button (click)="deleteUser(user.id)" >Delete</button>
      </div>
    }
</ul>
```

**`src/app/components/user-list/user-list.ts`**

```ts
import { Component, signal } from '@angular/core';
import { UserService } from '../../services/user-service';
import { users } from '../../services/user-data-type';

@Component({
  selector: 'app-user-list',
  imports: [],
  templateUrl: './user-list.html',
  styleUrl: './user-list.css',
})
export class UserList {
  usersData = signal<users[] | undefined>(undefined)
  constructor(private userService: UserService) { }
  ngOnInit() {
    this.getUser()
  }

  getUser() {
    this.userService.getUsers().subscribe((data) => {
      console.log(data);
      this.usersData.set(data)

    })
  }

  deleteUser(id: number | undefined) {

    if (id) {
      this.userService.deleteUser(id).subscribe((resp) => {
        if (resp) {
          this.getUser()
        }
      })
    }

  }
}
```

**`src/app/services/user-service.ts`**

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { users } from './user-data-type';

@Injectable({
  providedIn: 'root',
})
export class UserService {
  url="http://localhost:3000/users"
  constructor(private http:HttpClient){

  }
  getUsers(){
    return this.http.get<users[]>(this.url)
  }
  saveUser(data:users){
  return this.http.post<users>(this.url,data)
  }
  deleteUser(id:number){
    return this.http.delete(`${this.url}/${id}`)
  }
}
```

## 🧑‍🏫 Senior engineer notes


- Ask for confirmation before destructive actions (a dialog), and consider **optimistic updates**: remove the item from the signal immediately and restore it if the request fails, instead of re-fetching the whole list.
- json-server returns the deleted object, so `if (resp)` works. Many real APIs return **204 No Content** (`resp` is `null`), so the `if (resp)` check would wrongly skip the refresh. Use the `next` callback without checking the body.

---
[⬅️ Previous](58-integrate-post-api-in-angular.md) · [🏠 Index](README.md) · [Next ➡️](60-populate-data-in-angular-form.md)
