# 1) What you’re learning
**Topic**: Functional Components

**Why it matters in React**:
*   Components are the **LEGO bricks** of your app.
*   You build small, isolated parts (Header, Button, UserCard) and combine them into a full page.
*   "Functional Components" are just JavaScript functions that return JSX.

# 2) JavaScript fundamentals behind it
A Functional Component is literally just a function:
1.  **Input**: Props (arguments)
2.  **Output**: JSX (UI)

```javascript
// A simple JS function
function sayHello(name) {
  return "Hello " + name;
}

// A React Component (Same idea!)
function Welcome(props) {
  return <h1>Hello {props.name}</h1>;
}
```

# 3) React usage
You separate your app into files. One component = One file (usually).

```jsx
// src/components/Header.jsx
export default function Header() {
  return (
    <header>
      <h1>My App</h1>
    </header>
  );
}

// src/App.jsx
import Header from './components/Header';

function App() {
  return (
    <div>
      <Header /> {/* Reusing the component */}
      <main>Content here...</main>
    </div>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Lowercase Component Name**:
    *   *Bad Code*: `function button() { ... }` then `<button />`
    *   *Why*: React thinks lowercase tags are HTML (like `<div>`). Uppercase tags are Components.
    *   *Fix*: **Always** start component names with a Capital Letter (`Button`).

2.  **Returning Multiple Elements**:
    *   *Bad Code*: `return <h1>A</h1> <h2>B</h2>`
    *   *Fix*: Wrap in `<> ... </>` (Fragment).

3.  **Defining Components Inside Components**:
    *   *Code*:
        ```jsx
        function App() {
           function Child() { return <div>Child</div> } 
           return <Child />;
        }
        ```
    *   *Why*: React creates a *new* component type on every render. Input focus will be lost, performance dies.
    *   *Fix*: Move `Child` OUTSIDE of `App`.

4.  **Forgetting to Export**:
    *   *Error*: "Attempted to import ... which is not exported".
    *   *Fix*: Add `export default` before the function.

5.  **Directly calling the function**:
    *   *Bad Code*: `{ Header() }`
    *   *Why*: It works... but it breaks Hooks and React internals.
    *   *Fix*: Use JSX syntax: `<Header />`.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  One Component = One File.
    2.  Name the file exactly the same as the component (`Header.jsx` -> `function Header`).
    3.  Keep components small. If it checks 100 things, split it up.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Giant Monolith)
function Page() {
  return (
    <div>
      <header>Logo</header>
      <nav>Links...</nav>
      <main>
        <div>Sidebar...</div>
        <div>Feed...</div>
      </main>
      <footer>Copyright</footer>
    </div>
  );
}
```

```jsx
// ✅ Clean (Composed)
function Page() {
  return (
    <div>
      <Header />
      <MainLayout>
        <Sidebar />
        <Feed />
      </MainLayout>
      <Footer />
    </div>
  );
}
```

# 6) Practice section
### Easy
1.  Create a component `Greeting` that returns `<h1>Hello World</h1>`. Use it in your App.
2.  Rename `Greeting` to `greeting` (lowercase). See it fail/disappear. Rename it back.

### Medium
1.  Create 3 components: `Header`, `Footer`, `Content`. Arrange them in `App.jsx`.
2.  Create a `Profile` component that returns a Name and an Image. Use it 3 times on the page.

### Hard
1.  Create a `Layout` component that takes `children` (advanced prop) and wraps them in a heavy border. (Hint: props.children).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy 1
function Greeting() { return <h1>Hello World</h1>; }

// Medium 1
// App.jsx
return (
  <>
    <Header />
    <Content />
    <Footer />
  </>
);

// Hard (Layout Wrapper)
function Layout({ children }) {
  return (
     <div style={{ border: "5px solid black", padding: "20px" }}>
       {children}
     </div>
  );
}
// Usage: <Layout> <Header /> </Layout>
```
</details>

# 7) Quick review checklist
- [ ] My component name starts with a **Capital Letter**.
- [ ] I exported my component (`export default`).
- [ ] I am using it with JSX syntax `<Comp />`, not calling it as a function.
- [ ] I did NOT define a component inside another component.
