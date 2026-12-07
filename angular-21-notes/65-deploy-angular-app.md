# 65. Deploy Angular App

> ⏱️ Video timestamp: [10:44:39](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=38679s)

## Deploy to Vercel (as in the repo commits "test vercel")

1. Push the project to **GitHub**.
2. On <https://vercel.com> → **Add New → Project** → import the repo.
3. Vercel detects Angular. Check the settings:
   - Build command: `ng build` (or `npm run build`)
   - Output directory: `dist/angular-21-tut/browser`
4. Click **Deploy**. Every push to the main branch redeploys automatically.

Or with the CLI:

```bash
npm i -g vercel
vercel          # preview deploy
vercel --prod   # production deploy
```

The repo first replaced `app.html` with a dummy static page to test hosting (shown below for completeness), then with a single heading, and finally reverted it.

### 💻 Code: Dummy test page used for the deploy test

_Source: [commit `85e6f07`](https://github.com/anil-sidhu/angular-21/commit/85e6f07) of the course repo._

**`src/app/app.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Angular Dummy Page</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <style>
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: #f4f6f8;
    }

    header {
      background: #1976d2;
      color: #fff;
      padding: 16px;
      text-align: center;
    }

    .container {
      max-width: 900px;
      margin: 20px auto;
      background: #fff;
      padding: 20px;
      border-radius: 6px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }

    h2 {
      margin-top: 0;
    }

    .card {
      border: 1px solid #ddd;
      padding: 16px;
      border-radius: 4px;
      margin-bottom: 16px;
    }

    button {
      background: #1976d2;
      color: #fff;
      border: none;
      padding: 10px 16px;
      border-radius: 4px;
      cursor: pointer;
    }

    button:hover {
      background: #125ea5;
    }

    footer {
      text-align: center;
      padding: 12px;
      color: #666;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Angular Dummy Static Page</h1>
    <p>Static HTML Template for Testing</p>
  </header>

  <div class="container">
    <h2>Welcome 👋</h2>
    <p>
      This is a dummy static HTML page. You can use it for layout testing,
      routing demo, or converting into Angular components.
    </p>

    <div class="card">
      <h3>User Information</h3>
      <p><strong>Name:</strong> John Doe</p>
      <p><strong>Email:</strong> john@example.com</p>
      <button>View Profile</button>
    </div>

    <div class="card">
      <h3>Project Status</h3>
      <p>Status: <strong>In Progress</strong></p>
      <button>View Details</button>
    </div>
  </div>

  <footer>
    © 2026 Dummy Angular App
  </footer>

</body>
</html>
```

The second deploy test commit (`469a2ec`) replaced `app.html` with:

```html
<h1>Code step by step</h1>
```

### SPA routing on static hosts
If you use the router, refreshing `/about` on the server must return `index.html`. Vercel handles Angular presets automatically; if not, add a `vercel.json` rewrite:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

Other hosts: Netlify, Firebase Hosting (`ng add @angular/fire`), GitHub Pages (`ng add angular-cli-ghpages`).

## 🧑‍🏫 Senior engineer notes


- ❗ The repo's "test vercel" commit replaced the whole app template with a single heading and then reverted it ("undo"). Don't test deploys by editing production code; use **preview deployments** (every branch/PR gets its own URL on Vercel/Netlify).
- Set up **CI** (e.g. GitHub Actions) to run `ng build` and `ng test` on every pull request before deploying.
- Configure caching: hashed files (`main-XXXX.js`) can be cached forever, but `index.html` must **not** be cached long, or users keep loading old versions.

---
[⬅️ Previous](64-make-angular-production-build.md) · [🏠 Index](README.md)
