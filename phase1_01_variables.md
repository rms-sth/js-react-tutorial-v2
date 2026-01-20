# 1) What you’re learning
**Topic**: Variable Declarations (`let` & `const`)

**Why it matters in React**:
*   React relies heavily on **immutability** (not changing data directly). `const` helps enforce this mindset.
*   `let` is used for local state in loops or logic before you render.
*   `var` causes weird bugs because of "hoisting" (moving to the top) which breaks complex React component logic.

# 2) JavaScript fundamentals behind it
In modern JS, we ditched `var`. We now use two specific tools:

1.  **`const` (Constant)**: The default. You cannot point the label to a new box.
    *   *Usage*: 95% of your code. Data components, functions, props, API responses.
    *   *Note*: You CAN change the *insides* of a `const` object/array, just not the variable reference itself.
2.  **`let`**: The variable can be reassigned.
    *   *Usage*: Counters, toggles, accumulating values in a loop.

```javascript
// Example 1: const (The Default)
const appName = "MyReactApp";
// appName = "NewName"; // ❌ Error! Assignment to constant variable.

// Example 2: let (The Exception)
let counter = 0;
counter = 1; // ✅ Allowed
```

# 3) React usage
In React, you rarely see simpler variable reassignment (`x = x + 1`) affecting the UI. If you want the screen to update, you use State (which we'll see later). But `const` is everywhere for **derived data**.

```jsx
function UserProfile({ user }) {
  // ✅ Derived Data: We calculate this from props.
  // We use const because 'fullName' won't change *during this render*.
  const fullName = `${user.firstName} ${user.lastName}`;
  
  // ✅ Conditional Logic: We might use let if we build it up
  let statusColor = "gray";
  if (user.isActive) {
    statusColor = "green";
  }

  return (
    <div style={{ color: statusColor }}>
      Welcome, {fullName}
    </div>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Using `var`**:
    *   *Bad Code*: `var x = 10;`
    *   *Why*: It leaks out of `if` blocks and loops, causing "ghost" variables.
    *   *Fix*: Always use `const` or `let`.

2.  **Reassigning `const`**:
    *   *Bad Code*: `const count = 0; count = 1;`
    *   *Why*: Crashes the app.
    *   *Fix*: Use `let count = 0;`

3.  **Thinking `const` is 100% Frozen**:
    *   *Bad Code*: `const user = { name: "Bob" }; user.name = "Alice";` (This Works!)
    *   *Why*: Beginners think this will error. It doesn't.
    *   *Fix*: Use `Object.freeze()` if you truly want 100% frozen, or just be aware that `const` only locks the *binding*, not the *value*.

4.  **Shadowing**:
    *   *Bad Code*:
        ```javascript
        const name = "App";
        function Page() {
            const name = "Home"; // Confusing! Which 'name' is it?
        }
        ```
    *   *Why*: Hard to debug.
    *   *Fix*: Rename the inner variable (e.g., `pageName`).

5.  **Initialization Error**:
    *   *Bad Code*: `const x;`
    *   *Why*: You must give `const` a value immediately.
    *   *Fix*: `const x = null;` (or some value).

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Type `const` by default.
    2.  If the linter yells "reassigned", change it to `let`.
    3.  If you type `var`, slap your own hand. 
*   **When NOT to use `const`**: inside a basic `for` loop iterator (`for (let i=0...)`).

### Refactor demo: messy → clean
```javascript
// ❌ Messy (Old School)
var tax = 0.2;
var price = 100;
if (price > 50) {
  var tax = 0.1; // Oops! This changes the global tax because 'var' ignores blocks!
}
```

```javascript
// ✅ Clean (Modern)
const defaultTax = 0.2;
const price = 100;
let finalTax = defaultTax; // We know this might change

if (price > 50) {
  finalTax = 0.1; // Only changes this specific logic
}
```

# 6) Practice section
### Easy
1.  Declare a `const` variable for your birth year.
2.  Declare a `let` variable for your current age.
3.  Try to update the birth year (observe error). Update the age (success).

### Medium
1.  Write a function using `const` variables that takes a `price` and returns the price with 20% tax.
2.  Create a `const` object representing a `user`. Change their name property. Did it work? Why?

### Hard
1.  Refactor this code to remove all `var`:
    ```javascript
    var items = ["A", "B"];
    for (var i = 0; i < items.length; i++) {
        var message = "Item: " + items[i];
    }
    console.log(message); // This works with var, but breaks with let. Why? Fix it.
    ```

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy
const birthYear = 1990;
let age = 34;
// birthYear = 1991; // Error
age = 35; // OK

// Medium 1
const calculateTotal = (price) => {
    const taxRate = 0.2;
    return price + (price * taxRate);
};

// Medium 2
const user = { name: "Bob" };
user.name = "Alice"; // Works! 'const' only locks the container, not the contents.

// Hard
const items = ["A", "B"];
// We probably wanted 'message' to be used inside, but if we need it outside:
let lastMessage = ""; 

for (let i = 0; i < items.length; i++) {
    const message = `Item: ${items[i]}`;
    console.log(message);
    lastMessage = message; // Save it if we need it later
}
```
</details>

# 7) Quick review checklist
- [ ] I always start with `const`.
- [ ] I only use `let` if the value changes (like a counter or toggle).
- [ ] I **never** use `var`.
- [ ] I understand `const` objects can still be muted (changed inside).
- [ ] I use descriptive names (`userProfile` instead of `u`).
- [ ] I initialize `const` immediately (`const x = 5`).
