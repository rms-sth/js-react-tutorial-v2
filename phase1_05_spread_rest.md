# 1) What you’re learning
**Topic**: Spread (`...`) & Rest (`...`) Operators

**Why it matters in React**:
*   **Immutability**: React requires you to create NEW objects/arrays when updating state. The Spread operator (`...`) is the standard way to clone and modify data without mutation.
*   **Props**: Passing all props to a child component: `<input {...props} />`.

# 2) JavaScript fundamentals behind it
It looks like three dots `...`, but it has two jobs depending on where you use it.

1.  **Spread (Right side of `=`)**: "Explode" an array/object into individual pieces. Used for copying/merging.
2.  **Rest (Left side of `=`)**: "Collect" multiple leftovers into one array.

```javascript
// 1. Spread (Copying)
const oldArray = [1, 2];
const newArray = [...oldArray, 3]; // [1, 2, 3]

// 2. Rest (Collecting arguments)
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b);
}
sum(1, 2, 3, 4); // numbers becomes [1, 2, 3, 4]
```

# 3) React usage
You will use **Object Spread** almost daily to update State.

```jsx
// Updating an Object in State
const [user, setUser] = useState({ name: "Bob", age: 30 });

function haveBirthday() {
  // ❌ BAD (Mutation)
  // user.age = 31; 
  
  // ✅ GOOD (Spread)
  // "Copy all properties of 'user', THEN overwrite 'age'"
  setUser({ ...user, age: user.age + 1 });
}

// Passing Props
function FancyInput(props) {
  // Pass 'className' manually, spread the rest (onClick, value, type)
  return <input className="fancy" {...props} />;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Shallow Copy Only**:
    *   *Pitfall*: Spread only copies the top level. Nested objects are still references!
    *   *Code*: `const a = { x: { y: 1 } }; const b = { ...a };`
    *   *Result*: `b.x.y` points to the SAME spot as `a.x.y`. Changing one changes the other.

2.  **Order Matters**:
    *   *Code*: `const newObj = { x: 99, ...oldObj }` vs `const newObj = { ...oldObj, x: 99 }`.
    *   *Why*: The **last** one wins. If `oldObj` has `x: 1`, the first example is overwritten by `oldObj`. The second example overwrites `oldObj` with `99`. (Usually you want the second).

3.  **Spreading non-iterables**:
    *   *Code*: `[...{a:1}]`
    *   *Error*: Objects are not iterable. You can't spread an object into an array (usually).

4.  **Over-spreading Props**:
    *   *Code*: `<div {...props} />`
    *   *Pitfall*: You might accidentally pass internal props (like `history` or `apiKey`) to a DOM element, causing React warnings ("Unknown prop").

5.  **Confusion with Rest**:
    *   *Code*: `function(...a, b) {}`
    *   *Error*: Rest element must be last. `function(a, ...b) {}` is correct.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Always use Spread for State updates.
    2.  Put your overrides AFTER the spread: `{ ...defaults, ...userSettings }`.
*   **When NOT to use**: Deep cloning. For deep clones, use `structuredClone()`, not spread.

### Refactor demo: messy → clean
```javascript
// ❌ Messy (Mutation)
const newUser = user;
newUser.isActive = true; // This mutates the original 'user' too!
```

```javascript
// ✅ Clean (Spread)
const newUser = { ...user, isActive: true }; // Totally new object. Safely detached.
```

# 6) Practice section
### Easy
1.  Use spread to merge two arrays `[1, 2]` and `[3, 4]`.
2.  Use spread to clone an object `{ name: "A" }` and add `age: 20`.

### Medium
1.  Write a function `mergeSettings` that accepts `defaultSettings` and `userSettings`, merging them so user settings win.
2.  Use **Rest** syntax in a function `logAll` that accepts infinite arguments and logs them as an array.

### Hard
1.  Update a nested state object safely using spread:
    `const state = { profile: { theme: "light" } }`. Change theme to "dark" without mutating.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy 1
const merged = [...arr1, ...arr2];

// Easy 2
const newObj = { ...obj, age: 20 };

// Medium 1
const mergeSettings = (defaults, user) => ({ ...defaults, ...user });

// Medium 2
const logAll = (...args) => console.log(args);

// Hard
// We must spread the outer layer AND the inner layer
const newState = {
  ...state,
  profile: {
    ...state.profile,
    theme: "dark"
  }
};
```
</details>

# 7) Quick review checklist
- [ ] I put overrides *after* the spread (`{ ...obj, key: val }`).
- [ ] I always use spread for React State updates.
- [ ] I know spread is only a shallow copy.
- [ ] I use rest `...args` for gathering unknown arguments.
