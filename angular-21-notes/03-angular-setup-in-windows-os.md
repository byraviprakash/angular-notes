# 03. Angular Setup in Windows OS

> ⏱️ Video timestamp: [15:50](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=950s)

## Steps

1. Download and install **Node.js LTS** (`.msi`) from <https://nodejs.org>. Keep the default options (it adds Node and npm to `PATH`).
2. Open **Command Prompt / PowerShell** and check:

```bash
node -v
npm -v
```

3. Install the Angular CLI globally (no `sudo` on Windows):

```bash
npm install -g @angular/cli
ng version
```

4. **PowerShell script error?** If you see *"ng.ps1 cannot be loaded because running scripts is disabled on this system"*, run PowerShell **as Administrator** and allow local scripts:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

(Or simply use **Command Prompt** / the VS Code terminal set to `cmd`.)

5. Create and run the project:

```bash
ng new angular-21-tut
cd angular-21-tut
ng serve -o
```

The app runs at <http://localhost:4200>.

## 🧑‍🏫 Senior engineer notes


- The PowerShell execution-policy fix is the most common Windows issue. `RemoteSigned` for `CurrentUser` is the safe, minimal change; don't use `Unrestricted`.
- If `ng` is "not recognized", close and reopen the terminal (PATH is refreshed only for new terminals), or use `npx ng`.
- Avoid project paths with spaces or inside OneDrive-synced folders; file watchers and `node_modules` there are slow and flaky.

---
[⬅️ Previous](02-angular-setup-in-macos.md) · [🏠 Index](README.md) · [Next ➡️](04-first-code-or-hello-world-in-angular.md)
