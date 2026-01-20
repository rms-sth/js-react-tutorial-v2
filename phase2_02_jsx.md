# 1) What you’re learning
**Topic**: JSX (JavaScript XML)

**Why it matters in React**:
*   It lets you write HTML *inside* JavaScript.
*   It's not actually HTML! It gets converted into JavaScript function calls (`React.createElement`).
*   It's strict: Tags must close, One parent only, camelCase naming.

# 2) JavaScript fundamentals behind it
Browsers DON'T understand JSX.
A tool (Babel/Vite) takes this:
`const el = <h1>Hello</h1>;`
And turns it into this:
`const el = React.createElement('h1', null, 'Hello');`

1.  **CamelCase**: In HTML you write `onclick`. In JS properties are camelCase, so in JSX it is `onClick`.
2.  **Expressions**: Variables must be wrapped in `{ curlyBraces }`.

# 3) React usage
Almost 100% of your React component logic is "returning JSX".

```jsx
function Welcome({ user }) {
  // 1. You can use JavaScript logic before the return
  const isLoggedIn = user !== null;

  // 2. You return JSX
  return (
    <div className="card"> {/* Note: className, not class */}
      <h1>Hello, {isLoggedIn ? user.name : "Guest"}</h1>
      <img src={user.avatar} alt="User" /> {/* Self-closing tag mandatory */}
    </div>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Multiple Parents**:
    *   *Bad Code*: `return <h1>Hi</h1> <p>Text</p>`
    *   *Error*: "Adjacent JSX elements must be wrapped in an enclosing tag."
    *   *Fix*: Wrap in a `<div>...</div>` or a Fragment `<>...</>`.

2.  **Unclosed Tags**:
    *   *HTML*: `<input type="text">` (Valid)
    *   *JSX*: `<input type="text" />` (Must have the slash!)

3.  **Using `class` instead of `className`**:
    *   *Code*: `<div class="box">`
    *   *Why*: `class` is a reserved JavaScript keyword (for classes).
    *   *Fix*: `<div className="box">`

4.  **Objects as Children**:
    *   *Code*: `<div>{user}</div>` (where user is an object)
    *   *Error*: "Objects are not valid as a React child".
    *   *Fix*: Render a string: `<div>{user.name}</div>` or JSON: `<div>{JSON.stringify(user)}</div>`.

5.  **Comments inside JSX**:
    *   *Bad Code*: `<div> // This is a specific comment </div>` (Prints as text!)
    *   *Fix*: `{/* This is a comment */}`

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use **Fragments** `<></>` to grouping elements without adding an extra `<div>` to the DOM.
    2.  Use parens `()` with `return` to avoid auto-semicolon bugs.
    3.  Keep logic (ifs/loops) *outside* the return statement, or use simple ternarys *inside*.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Complex logic inside JSX)
return (
  <div>
    {user.isAdmin && user.hasPaid && !user.isBanned ? <AdminPanel/> : null}
  </div>
)
```

```jsx
// ✅ Clean (Logic extracted)
const showAdmin = user.isAdmin && user.hasPaid && !user.isBanned;

return (
  <div>
    {showAdmin && <AdminPanel />}
  </div>
)
```

# 6) Practice section
### Easy
1.  Create a variable `name = "React"`. Return an `<h1>` that says "Hello React" using the variable.
2.  Fix this code: `return <img src="dog.jpg">`.

### Medium
1.  Create a component that renders a list of 3 items (red, green, blue) as `<li>` elements inside a `<ul>`.
2.  Use a Ternary operator inside JSX to show "Logged In" or "Logged Out" based on a boolean `isAuth`.

### Hard
1.  Refactor this HTML into valid JSX:
    ```html
    <div class="container" style="background-color: red;">
      <label for="name">Name</label>
      <input id="name" onchange="handleChange()">
    </div>
    ```

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy 1
<h1>Hello {name}</h1>

// Easy 2
<img src="dog.jpg" /> // Add slash

// Medium 2
<span>{isAuth ? "Logged In" : "Logged Out"}</span>

// Hard
<div className="container" style={{ backgroundColor: "red" }}>
  <label htmlFor="name">Name</label> {/* for -> htmlFor */}
  <input id="name" onChange={handleChange} /> {/* camelCase, closing tag */}
</div>
```
</details>

# 7) Quick review checklist
- [ ] I closed all my tags (`<br />` not `<br>`).
- [ ] I used `className`, not `class`.
- [ ] I wrapped adjacent elements in `<> ... </>`.
- [ ] I used `{}` for any JavaScript variables.
- [ ] I converted CSS-style attributes to camelCase (`tabIndex`, `onClick`).
