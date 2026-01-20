# 1) What you’re learning
**Topic**: Template Literals (Backticks `` ` ` ``)

**Why it matters in React**:
*   React code is 50% combining strings and variables (e.g., dynamic class names: `` className={`btn ${isActive ? 'active' : ''}`} ``).
*   Cleaning up messy URL strings for API calls.
*   Writing multi-line text without ugly `\n` characters.

# 2) JavaScript fundamentals behind it
Before ES6, we used the plus sign `+` to glue strings. It was messy.
Now we use **Backticks** (tilted quote key above Tab) and `${}` to inject variables.

1.  **Interpolation**: Injecting variables using `${variable}`.
2.  **Multiline**: You can hit Enter inside backticks and it works.

```javascript
const name = "Alice";

// Old Way (Clunky)
const msg = "Hello " + name + "!";

// New Way (Clean)
const msg = `Hello ${name}!`; 
```

# 3) React usage
You will use this constantly for **Dynamic Classes** and **Styles**.

```jsx
function Button({ type, label }) {
  // If type is "danger", className becomes "btn btn-danger"
  return (
    <button className={`btn btn-${type}`}>
      {label}
    </button>
  );
}

function UserCard({ user }) {
  // Multiline strings are easy for formatted text
  const bio = `
    User: ${user.name}
    Role: ${user.role}
    Joined: ${user.year}
  `;
  
  return <div title={bio}>Hover me</div>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Using Single Quotes**: 
    *   *Bad Code*: `'Hello ${name}'`
    *   *Why*: It just prints the literal symbols `${name}`. You MUST use backticks `` ` ``.
    *   *Fix*: Change `'` to `` ` ``.

2.  **[Object Object] Bug**:
    *   *Bad Code*: `` `User: ${userObj}` ``
    *   *Why*: JS tries to turn an object into a string, which looks like `"[object Object]"`.
    *   *Fix*: Use `JSON.stringify(userObj)` or pick a specific property like `${userObj.name}`.

3.  **Unnecessary Function Calls**:
    *   *Bad Code*: `` `Result: ${calculate()}` `` (inside a render loop)
    *   *Why*: If `calculate()` is slow, your app lags.
    *   *Fix*: Calculate it in a `useMemo` or variable first: `const res = calculate();` then `` `${res}` ``.

4.  **Whitespace Surprise**:
    *   *Code*:
        ```javascript
        const text = `
          Line 1
          Line 2
        `;
        ```
    *   *Why*: The indentation (spaces before Line 1) is INCLUDED in the string.
    *   *Fix*: Be aware, or trim it if needed.

5.  **Injecting HTML (XSS)**:
    *   *Bad Code*: `` <div dangerouslySetInnerHTML={{ __html: `<b>${userInput}</b>` }} /> ``
    *   *Why*: Security risk!
    *   *Fix*: Let React handle the rendering normally: `<b>{userInput}</b>`.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  If you see a `+` with a string, rewrite it with backticks.
    2.  Use it for constructing API URLs: `` const url = `/api/users/${id}`; ``.
*   **When NOT to use**: If the string is just plain text (e.g., `const color = "red"`), standard quotes are fine/faster.

### Refactor demo: messy → clean
```javascript
// ❌ Messy
const url = "https://api.com/items/" + itemId + "?sort=" + sortOrder + "&limit=" + 10;
```

```javascript
// ✅ Clean
const url = `https://api.com/items/${itemId}?sort=${sortOrder}&limit=10`;
```

# 6) Practice section
### Easy
1.  Create variables `firstName` and `lastName`. Use template literals to create a `fullName` variable.
2.  Log a sentence like "I am X years old" using an `age` variable.

### Medium
1.  Write a function `getClass` that takes `isPrimary` (boolean). Return "btn-primary" if true, "btn-secondary" if false. Use a template literal (hint: ternary inside `${}`).

### Hard
1.  Write a function that takes a `product` object (name, price) and returns a formatted HTML string (just a string) like:
    ```
    <div>
      <h1>Name</h1>
      <p>$Price</p>
    </div>
    ```
    (Preserve the newlines).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy 1
const fullName = `${firstName} ${lastName}`;

// Easy 2
console.log(`I am ${age} years old`);

// Medium 1
const getClass = (isPrimary) => `btn-${isPrimary ? 'primary' : 'secondary'}`;

// Hard
const renderProduct = (product) => `
  <div>
    <h1>${product.name}</h1>
    <p>$${product.price}</p>
  </div>
`;
```
</details>

# 7) Quick review checklist
- [ ] I define template literals with backticks `` ` ``.
- [ ] I use `${var}` to insert variables.
- [ ] I use it for all dynamic strings (URLs, classes).
- [ ] I check for `[object Object]` bugs.
