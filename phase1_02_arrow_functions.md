# 1) What you’re learning
**Topic**: Arrow Functions (`=>`)

**Why it matters in React**:
*   React Components are just functions! Modern React uses Arrow Functions heavily.
*   They are shorter and cleaner, especially for inline callbacks (like `onClick`).
*   They handle `this` binding automatically (crucial for older class-based mental models, but still safer in general).

# 2) JavaScript fundamentals behind it
Arrow functions are a shorter syntax for writing function expressions.

1.  **Implicit Return**: If you have **one expression**, you can skip the `{}` and `return` keyword.
2.  **Parentheses**: If you have **one argument**, you can skip the `()`.

```javascript
// Old Way
function add(a, b) {
  return a + b;
}

// ARROW Way (Explicit Check block)
const add = (a, b) => {
  return a + b;
};

// ARROW Way (Implicit Return - The "One-Liner")
const add = (a, b) => a + b; 
```

# 3) React usage
Arrow functions are the standard for defining components and event handlers.

```jsx
// ✅ Functional Component with Arrow syntax
const Welcome = ({ name }) => (
  <div className="card">
    <h1>Hello, {name}</h1>
  </div>
);

// ✅ Inline Event Handler
const Button = () => {
  return (
    <button onClick={() => console.log("Clicked!")}>
      Click Me
    </button>
  );
};
```

# 4) Common pitfalls (minimum 5)
1.  **Object Literal Return**:
    *   *Bad Code*: `const getUser = () => { name: "Bob" }` (JS thinks `{}` is a code block!)
    *   *Fix*: Wrap object in parens: `const getUser = () => ({ name: "Bob" })`

2.  **Too Complex One-Liners**:
    *   *Bad Code*: `const calc = x => x > 10 ? x * 2 : x / 5 + 3 - 1;` (Hard to read)
    *   *Fix*: If logic is complex, just use `{ return ... }`.

3.  **This Binding (Rare now but important)**:
    *   Arrow functions don't have their own `this`. They borrow it from outside. (Good for React, bad for Object methods).
    *   *Bad*: `const obj = { val: 1, inc: () => this.val++ }` (Undefined!)

4.  **Anonymous Arrows in Render**:
    *   *Code*: `<button onClick={() => handle(id)} />`
    *   *Issue*: Creates a new function *every* render. Usually fine, but be careful in huge lists.
    *   *Fix*: Extract handler if performance suffers.

5.  **Missing Parens on Multiple Args**:
    *   *Bad Code*: `const add = a, b => a + b;` (Syntax Error)
    *   *Fix*: `const add = (a, b) => a + b;`

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use `const` for named functions.
    2.  Use implicit return `() => val` only if it fits on one line.
    3.  Always use parens around args `(a) =>` for consistency (Prettier enforces this).

### Refactor demo: messy → clean
```javascript
// ❌ Messy
function filterActive(users) {
  return users.filter(function(u) {
    return u.isActive;
  });
}
```

```javascript
// ✅ Clean
const filterActive = (users) => users.filter((u) => u.isActive);
```

# 6) Practice section
### Easy
1.  Convert the `square` function to an arrow function: `function square(n) { return n * n; }`.
2.  Write an arrow function that returns the string "Hello World" (implicit return).

### Medium
1.  Write an arrow function `multiply` that takes two numbers `x` and `y` and returns the product.
2.  Write an arrow function that takes a `user` object and returns a NEW object with `isActive: true` (Remember the paren trap!).

### Hard
1.  Use `.map()` with an inline arrow function to double every number in an array `[1, 2, 3]`.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy 1
const square = (n) => n * n;

// Easy 2
const sayHello = () => "Hello World";

// Medium 1
const multiply = (x, y) => x * y;

// Medium 2
const activateUser = (user) => ({ ...user, isActive: true });

// Hard
const numbers = [1, 2, 3];
const doubled = numbers.map((n) => n * 2);
```
</details>

# 7) Quick review checklist
- [ ] I use `const name = () => ...` for components.
- [ ] I use implicit returns for simple one-liners.
- [ ] I remember to wrap object returns in `({ })`.
- [ ] I avoid using arrow functions for object methods (`this` issues).
