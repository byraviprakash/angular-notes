# 02. Angular Setup in macOS

> ⏱️ Video timestamp: [4:00](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=240s)

## Steps

1. **Install Node.js (LTS)** from <https://nodejs.org>. Angular 21 needs a recent Node LTS (v20.19+, v22.12+ or v24+).
2. Check the install in the Terminal:

```bash
node -v
npm -v
```

3. **Install the Angular CLI globally**:

```bash
sudo npm install -g @angular/cli
```

> `sudo` is needed on macOS only if global npm installs require admin rights.

4. Check the CLI version:

```bash
ng version
```

5. **Create a new project** (the course project is called `angular-21-tut`):

```bash
ng new angular-21-tut
```

The CLI asks a few questions:
- **Which stylesheet format?** → `CSS`
- **Do you want to enable Server-Side Rendering (SSR) and Static Site Generation?** → `No` (for learning)
- **AI tools config** → choose `None` (or the one you use)

6. **Run the app**:

```bash
cd angular-21-tut
ng serve        # or: npm start
```

Open <http://localhost:4200> in the browser. Use `ng serve --open` (or `-o`) to open the browser automatically.

7. Open the project in **VS Code** (`code .`) and install the official **Angular Language Service** extension.

## 🧑‍🏫 Senior engineer notes


- Prefer a **Node version manager** (`nvm`, `fnm`) instead of the system installer. Then you never need `sudo npm install -g`, and you can switch Node versions per project.
- You don't need the CLI globally at all: `npx @angular/cli@latest new my-app` works too, and inside a project use `npx ng ...` or `npm run ng -- ...` so you always use the **project's** CLI version.
- Check the official version compatibility table (angular.dev → Reference → Versions) before choosing a Node version; each Angular major supports specific Node/TypeScript ranges.

---
[⬅️ Previous](01-introduction-to-angular.md) · [🏠 Index](README.md) · [Next ➡️](03-angular-setup-in-windows-os.md)
