# 1) What you’re learning
**Topic**: State (`useState`)

**Why it matters in React**:
*   Props are read-only (passed from above). **State** is *your* memory.
*   State lets a component "remember" things (User input, Is modal open? Current count).
*   When State changes, React **Re-renders** (refreshes) the component to show the new UI.

# 2) JavaScript fundamentals behind it
It's just variables... but with superpowers.
Normal variables `let x = 0` disappear when the function finishes.
**State** is kept alive by React *outside* your function, like putting data in a locker that persists between reloads.

# 3) React usage
We use the `useState` Hook. It returns an array with: `[currentValue, functionToUpdateIt]`.

```jsx
import { useState } from 'react';

function Counter() {
  // 1. Initialize state (starts at 0)
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Current count: {count}</p>
      {/* 2. Call the setter function to update */}
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Mutating State Directly**:
    *   *Bad Code*: `count = 5;` or `user.name = "Bob";`
    *   *Why*: React won't know the data changed. It won't refresh the screen.
    *   *Fix*: Always use the setter: `setCount(5)` or `setUser({ ...user, name: "Bob" })`.

2.  **State Updates are Async**:
    *   *Code*: `setCount(count + 1); console.log(count);`
    *   *Result*: The console logs the *old* value! React updates in the "next frame".
    *   *Fix*: Don't rely on the value immediately on the next line. Use `useEffect` if you need to react to the change.

3.  **Dependent Updates**:
    *   *Scenario*: Calling `setCount(count + 1)` three times in a row.
    *   *Result*: It only adds 1, because they all used the old snapshot.
    *   *Fix*: Use the functional update: `setCount(prev => prev + 1)`.

4.  **Infinite Loop**:
    *   *Bad Code*: `const [x, setX] = useState(0); setX(5);` (In the main body).
    *   *Why*: Render -> setX causes Render -> setX causes Render... boom. 💥
    *   *Fix*: Only call setters inside Event Handlers or Effects.

5.  **State Object Merging**:
    *   *Difference*: In old Class components, `setState` merged objects automatically.
    *   *Hook*: `useState` replaces the WHOLE object.
    *   *Fix*: Always spread the old state: `setUser({ ...prevUser, name: "New" })`.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use specific state (`count`, `text`) rather than giant objects (`allAppData`) when possible.
    2.  Use `const` for the state variable. You can't change it manually anyway.
    3.  Group related state into one object ONLY if they always change together (like x/y coordinates).

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Redundant State)
const [firstName, setFirst] = useState("Bob");
const [lastName, setLast] = useState("Smith");
const [fullName, setFull] = useState("Bob Smith"); // Don't do this!

// When you change first name, you must remember to update fullName too. Bug prone.
```

```jsx
// ✅ Clean (Derived State)
const [firstName, setFirst] = useState("Bob");
const [lastName, setLast] = useState("Smith");

// Just calculate it! It updates automatically when they change.
const fullName = `${firstName} ${lastName}`; 
```

# 6) Practice section
### Easy
1.  Create a "Toggle" button. State `isOn` (true/false). Text says "ON" or "OFF".
2.  Create an input field. State `text`. As you type, show the text in a `<p>` below.

### Medium
1.  Create a `Counter` that increments, decrements, and resets to 0.
2.  **Object State**: Create a Form with `username` and `email`. Use ONE state object `{ username: "", email: "" }` to handle both. (Hint: `onChange={(e) => setState({ ...state, username: e.target.value })}`).

### Hard
1.  **Todo List**: State is an Array `[]`.
    *   Input adds a new item to the list.
    *   Clicking an item removes it (use `filter`).
    *   (Remember: immutable arrays!).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy 1
const [isOn, setIsOn] = useState(false);
<button onClick={() => setIsOn(!isOn)}>{isOn ? "ON" : "OFF"}</button>

// Easy 2
const [text, setText] = useState("");
<input onChange={(e) => setText(e.target.value)} />

// Medium 2 (Object State)
const [form, setForm] = useState({ user: "", email: "" });
// Update only user, keep email
setForm({ ...form, user: "New" });

// Hard (Todo Add/Remove)
const [todos, setTodos] = useState([]);
// Add
setTodos([...todos, "New Item"]); 
// Remove (Filter out the one we clicked)
const remove = (index) => setTodos(todos.filter((_, i) => i !== index));
```
</details>

# 7) Quick review checklist
- [ ] I define state at the top of my component.
- [ ] I never modify state directly.
- [ ] I use Functional Updates `setCount(prev => prev + 1)` when calculation depends on existing value.
- [ ] I use derived constants instead of redundant state.
