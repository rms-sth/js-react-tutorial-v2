# 1) What you’re learning
**Topic**: Environment Setup (Vite vs CRA)

**Why it matters in React**:
*   React is not just a file you import like jQuery. It needs a "Build Step" to turn your modern code (JSX, ES6) into something browsers understand.
*   **Vite** is the modern standard: It's fast, light, and instant.
*   **Create React App (CRA)** is the old standard: It's slow and deprecated. Don't use it for new apps.

# 2) JavaScript fundamentals behind it
React apps are "Single Page Applications" (SPAs).
*   **Entry Point**: An `index.html` file with a `<div id="root"></div>`.
*   **Bundle**: A tool (Vite/Webpack) stitches all your thousands of `.js` files into one `bundle.js` and injects it into that HTML.

```html
<!-- The only HTML file in your entire app -->
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
```

# 3) React usage
We use the terminal to create a new project.

**Step 1: Run the creation command**
```bash
# npm 7+, extra double-dashes needed:
npm create vite@latest my-react-app -- --template react

# or simply:
npm create vite@latest
# ...then follow prompts (Select React > JavaScript)
```

**Step 2: Start the Dev Server**
```bash
cd my-react-app
npm install  # Install dependencies (react, react-dom)
npm run dev  # Start the local server (usually http://localhost:5173)
```

**Step 3: Cleanup**
*   Delete `App.css`, `index.css` (optional), and clear out `App.jsx` to start fresh.

# 4) Common pitfalls (minimum 5)
1.  **Using CRA in 2025**:
    *   *Command*: `npx create-react-app my-app`
    *   *Why*: It's unmaintained, slow, and hides config.
    *   *Fix*: Always use Vite.

2.  **Node.js Missing**:
    *   *Error*: `npm: command not found`.
    *   *Fix*: You must install Node.js from nodejs.org (LTS version) first.

3.  **Not running `npm install`**:
    *   *Error*: "vite: command not found" or "missing modules".
    *   *Why*: The template doesn't download the heavy libraries automatically. You must run `npm install` (or `npm i`).

4.  **Wrong Folder**:
    *   *Error*: `npm run dev` says "missing script: dev".
    *   *Why*: You forgot to `cd my-react-app`. You are still in the parent folder.

5.  **JSX Extension**:
    *   *Pitfall*: Creating a new file `Header.js`.
    *   *Vite Rule*: Files with JSX *must* use `.jsx` extension. If you use `.js`, Vite might complain or not reload correctly.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Keep your project name lowercase-with-hyphens (`my-dashboard`).
    2.  Use `npm run dev` for coding, `npm run build` for production.
    3.  Don't touch `package-lock.json` manually.

### Refactor demo: messy → clean
*(Not applicable for setup, but here is a file structure cleanup)*

```text
❌ Messy Default Structure
src/
  App.css
  App.jsx
  assets/
    react.svg
  index.css
  main.jsx
```

```text
✅ Clean Start
src/
  App.jsx       (Cleaned)
  main.jsx      (Entry)
  components/   (Created this folder)
  styles/       (Moved css here)
```

# 6) Practice section
### Easy
1.  Check if you have Node installed (`node -v`).
2.  Create a new Vite project named `practice-app`.

### Medium
1.  Navigate into the folder, install dependencies, and start the server.
2.  Open `http://localhost:5173`. Change the text "Vite + React" in `App.jsx` to "Hello World". Save and watch it update instantly (HMR).

### Hard
1.  Intentionally delete `node_modules`. Try to run `npm run dev` (It fails). Fix it by running `npm install` again. (This teaches you that `node_modules` is disposable).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```bash
# Easy 2
npm create vite@latest practice-app -- --template react

# Medium 1
cd practice-app
npm install
npm run dev

# Hard
rm -rf node_modules
npm run dev # Error!
npm install # Restores everything
npm run dev # Works!
```
</details>

# 7) Quick review checklist
- [ ] I have Node.js installed.
- [ ] I used Vite, not Create-React-App.
- [ ] I remembered to `cd` into the project folder.
- [ ] I ran `npm install` before starting.
- [ ] I use `.jsx` extension for React files.
