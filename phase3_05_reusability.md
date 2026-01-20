# 1) What you’re learning
**Topic**: Reusability (Generic Components)

**Why it matters in React**:
*   Don't copy-paste code.
*   If you have a primary button in 10 places, and the color usually changes from Blue to Green, you want to update it in **one** place, not ten.
*   We create "Generic" components that accept **Props** to change their flavor (Color, Size, Icon).

# 2) JavaScript fundamentals behind it
It's just **Functions with Parameters**.
Instead of `printHello()` and `printGoodbye()`, you write `print(message)`.

# 3) React usage
**Pattern**: Base Component + Variants.

```jsx
// src/components/Button.jsx
function Button({ variant = "primary", onClick, children }) {
  // Dynamic Class based on variant prop
  const className = `btn btn-${variant}`; // "btn btn-primary" or "btn btn-danger"

  return (
    <button className={className} onClick={onClick}>
      {children}
    </button>
  );
}

// Usage
<Button variant="primary">Save</Button>
<Button variant="danger">Delete</Button>
```

# 4) Common pitfalls (minimum 5)
1.  **Hardcoding Styles**:
    *   *Bad*: `<button style={{ background: 'blue' }} ... >` inside the component.
    *   *Why*: Hard to override if you need a specific 'red' version later.
    *   *Fix*: Use CSS classes or Props for variants.

2.  **Too Many Props (The God Component)**:
    *   *Bad*: `<Button isRed isBig hasIcon shadow rounded ... />`
    *   *Why*: Hard to maintain.
    *   *Fix*: Use `variant="primary"` or `size="lg"` enum-style props.

3.  **Not passing standard attributes**:
    *   *Bad*: You forgot `onClick` in the props.
    *   *Result*: `<Button onClick={...}>` does nothing because the internal HTML button didn't receive the click handler.
    *   *Fix*: Spread `...rest` props.

4.  **Coupling logic with UI**:
    *   *Bad*: Putting the "Delete User" API call INSIDE the generic Button component.
    *   *Why*: Now you can't use that button for "Add User".
    *   *Fix*: Pass the logic in via `onClick`. Keep the Button "dumb".

5.  **Inflexible Structure**:
    *   *Bad*: Hardcoding the icon inside.
    *   *Fix*: Use `props.children` so the parent can decide if there's an icon, text, or both.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  **Spread Rest Props**: `function Button({ variant, ...rest }) { return <button {...rest} /> }`. This lets the user pass `className`, `id`, `disabled` without you manually typing them all.
    2.  **Composition**: Use `children` to let the parent insert content.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Copy paste)
function SaveButton() {
  return <button className="blue">Save</button>
}
function DeleteButton() {
  return <button className="red">Delete</button>
}
```

```jsx
// ✅ Clean (Reusable)
function Button({ color, children, ...props }) {
  return <button className={color} {...props}>{children}</button>
}
// <Button color="blue">Save</Button>
// <Button color="red">Delete</Button>
```

# 6) Practice section
### Easy
1.  Create a `Card` component. It wraps its children in a div with a border and shadow.
2.  Use it to show a User Profile AND a Product Detail (showing it works for different content).

### Medium
1.  **Avatar Component**:
    *   Props: `src`, `size` ("sm", "md", "lg").
    *   Render an `img` with different width/height based on size prop.

### Hard
1.  **Generic Input**:
    *   Create `TextInput` that takes `label`, `error`, and standard input props (`...rest`).
    *   If `error` exists, render it in red text below the input and add a red border.
    *   Usage: `<TextInput label="Email" error="Invalid email" onChange={...} />`

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
function Card({ children }) {
  return <div className="card-styles">{children}</div>;
}

// Medium
function Avatar({ src, size = "md" }) {
  const sizes = { sm: 30, md: 50, lg: 100 };
  return <img src={src} width={sizes[size]} />;
}

// Hard
function TextInput({ label, error, ...props }) {
  return (
    <div className="input-group">
       <label>{label}</label>
       <input 
         style={{ borderColor: error ? "red" : "gray" }} 
         {...props} 
       />
       {error && <span style={{ color: "red" }}>{error}</span>}
    </div>
  );
}
```
</details>

# 7) Quick review checklist
- [ ] I use `...rest` spread to pass through standard HTML attributes.
- [ ] I use `children` to allow flexible content.
- [ ] My component handles visual variants via props (`variant`, `size`).
- [ ] My component contains NO specific business logic (API calls).
