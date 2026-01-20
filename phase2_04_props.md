# 1) What you’re learning
**Topic**: Props (Properties)

**Why it matters in React**:
*   Components are reuseable. But a button that always says "Click Me" isn't very useful.
*   **Props** let you pass data *down* to customize components.
*   It's like passing arguments to a function: `Button("Submit")`, `Button("Cancel")`.

# 2) JavaScript fundamentals behind it
Props are just **One Object Argument** passed to your function.
React takes all the attributes you write in JSX (`name="Bob" age={20}`) and bundles them into a single object `props`.

```javascript
// JSX
<User name="Bob" age={20} />

// React calls your function like this:
User({ name: "Bob", age: 20 });
```

# 3) React usage
We use **Destructuring** immediately to make props clean.

```jsx
// ❌ Old Way (Props Object)
function User(props) {
  return <h1>{props.name} is {props.age}</h1>;
}

// ✅ Modern Way (Destructuring)
function User({ name, age, role = "Guest" }) { // "Guest" is a default value!
  return (
    <div className="card">
      <h1>{name}</h1>
      <p>Age: {age}</p>
      <small>Role: {role}</small>
    </div>
  );
}

// Usage
<User name="Alice" age={25} />
<User name="Bob" age={30} role="Admin" />
```

# 4) Common pitfalls (minimum 5)
1.  **Modifying Props (The Cardinal Sin)**:
    *   *Bad Code*: `props.name = "Steve";`
    *   *why*: **Props are Read-Only (Immutable)**. The parent owns the data, not you.
    *   *Fix*: If you need to change it, use State (local) or ask the parent to change it.

2.  **Passing Numbers as Strings**:
    *   *Code*: `<Product price="100" />`
    *   *Result*: `price + 1` becomes `"1001"` (String concatenation).
    *   *Fix*: Use curly braces for numbers: `<Product price={100} />`.

3.  **Prop Drilling**:
    *   *Scenario*: Grandparent -> Parent -> Child -> Grandchild. Passing `user` down 4 layers.
    *   *Why*: Messy code.
    *   *Fix*: Use "Context API" (Advanced) or "Component Composition" (passing components as props).

4.  **Boolean Props**:
    *   *Code*: `<Modal open={true} />` is valid, but..
    *   *Better*: `<Modal open />`. If you just write the name, it defaults to `true`.

5.  **Missing Key Prop**:
    *   *Scenario*: Rendering a list using `.map()`.
    *   *Error*: "Each child in a list should have a unique 'key' prop."
    *   *Fix*: `<Li key={item.id} />`. (We'll cover lists more later).

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Always destructure props.
    2.  Use default values in the destructuring `({ color = "blue" })`.
    3.  Group related props into objects if there are too many (`config={{ mode: 'dark', lang: 'en' }}`).

### Refactor demo: messy → clean
```jsx
// ❌ Messy
function Button(props) {
  const label = props.label;
  const type = props.type || "button";
  return <button type={type}>{label}</button>;
}
```

```jsx
// ✅ Clean
function Button({ label, type = "button" }) {
  return <button type={type}>{label}</button>;
}
```

# 6) Practice section
### Easy
1.  Create a `Badge` component that takes `text` and `color`. Render it.
2.  Pass a number prop `count` to the Badge.

### Medium
1.  Create a `ProductCard` component. It accepts `title`, `price`, `isSale`.
2.  If `isSale` is true, show the price in red. Use a default value for `price` ($0).

### Hard
1.  **Children Prop**: Create a component `Alert`.
    Usage: `<Alert><strong>Warning!</strong> System Check.</Alert>`.
    Inside Alert, render whatever is inside the tags using `{children}`.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
function Badge({ text, color }) {
    return <span style={{ backgroundColor: color }}>{text}</span>;
}
<Badge text="New" color="red" count={5} />

// Medium
function ProductCard({ title, price = 0, isSale }) {
    return (
        <div>
            <h2>{title}</h2>
            <p style={{ color: isSale ? "red" : "black" }}>${price}</p>
        </div>
    );
}

// Hard
function Alert({ children }) {
    return <div className="alert-box">{children}</div>;
}
```
</details>

# 7) Quick review checklist
- [ ] I use `{}` to pass standard JS types (numbers, booleans).
- [ ] I never modify props directly (`props.x = 2`).
- [ ] I use destructuring `({ name })` to keep code clean.
- [ ] I use `children` to let components hold content.
