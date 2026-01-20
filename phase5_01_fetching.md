# 1) What you’re learning
**Topic**: Fetching Data (useEffect + fetch)

**Why it matters in React**:
*   React apps are empty shells without data.
*   You need to get data from a server (API) to show users, products, or feeds.
*   We use the native `fetch` API inside a `useEffect` hook.

# 2) JavaScript fundamentals behind it
*   **Promise**: Fetch returns a promise.
*   **Async/Await**: The clean way to handle promises.
*   **JSON**: The format data comes in (String -> Object).

# 3) React usage
Standard Pattern:
1.  State to hold data (`null` or `[]` initially).
2.  `useEffect` to trigger the fetch on mount.
3.  Set the state when data arrives.

```jsx
import { useState, useEffect } from 'react';

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    // Define async function
    const fetchUsers = async () => {
      const response = await fetch('https://jsonplaceholder.typicode.com/users');
      const data = await response.json();
      setUsers(data); // Save to state
    };

    // Call it
    fetchUsers();
  }, []); // [] = Run once on mount

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Infinite Loop**:
    *   *Bad*: `useEffect(() => { setUsers(...) })` (No dependency array).
    *   *Result*: Fetch -> Set State -> Re-render -> Fetch... (Crash).
    *   *Fix*: Always pass `[]` if you only want it on load.

2.  **Unmounted State Update**:
    *   *Scenario*: Request takes 5 seconds. User leaves the page after 1 second. Request finishes and tries to `setUsers`.
    *   *Error*: "Can't perform a React state update on an unmounted component."
    *   *Fix*: Use a cleanup flag (shown in Best Practices).

3.  ** forgetting `.json()`**:
    *   *Code*: `const data = await fetch(url)`.
    *   *Result*: `data` is a Response object, not your array!
    *   *Fix*: `const json = await data.json()`.

4.  **Race Conditions**:
    *   *Scenario*: User clicks "User 1", then quickly "User 2".
    *   *Result*: "User 1" might arrive *after* "User 2" and overwrite the screen with the wrong data.
    *   *Fix*: Use an `AbortController` or React Query.

5.  **Hardcoding URLs everywhere**:
    *   *Bad*: `fetch('http://localhost:3000/users')` in 50 files.
    *   *Fix*: Create a base URL constant or a custom hook.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Always use `try/catch` to handle network failures.
    2.  Use a cleanup function to avoid setting state if the component unmounts.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (No error handling, no cleanup)
useEffect(() => {
   fetch('/api').then(r => r.json()).then(d => setData(d));
}, []);
```

```jsx
// ✅ Clean (Robust)
useEffect(() => {
  let active = true; // Cleanup flag

  const load = async () => {
    try {
      const res = await fetch('/api');
      const data = await res.json();
      if (active) setData(data); // Only set if still valid
    } catch (e) {
      console.error(e);
    }
  };

  load();
  return () => { active = false; }; // Cleanup
}, []);
```

# 6) Practice section
### Easy
1.  Fetch a list of Todos from `https://jsonplaceholder.typicode.com/todos` and display the first 5 titles.
2.  Store them in state.

### Medium
1.  **Fetch on Click**: Don't fetch on mount. add a "Load Data" button. Only fetch when clicked.
2.  **Fetch by ID**: Create a component `User({ id })`. Fetch `https://jsonplaceholder.typicode.com/users/${id}` whenever the `id` prop changes.

### Hard
1.  **Search API**:
    *   Input field for "Query".
    *   `useEffect` listens to `query`.
    *   Fetch `/search?q={query}`.
    *   **Debounce**: Only fetch if the user stops typing for 500ms (use `setTimeout` inside effect).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
useEffect(() => {
  fetch('https://jsonplaceholder.typicode.com/todos')
    .then(r => r.json())
    .then(d => setTodos(d.slice(0, 5)));
}, []);

// Medium 2 (Fetch by ID)
useEffect(() => {
  if (!id) return;
  fetch(`.../users/${id}`).then(r => r.json()).then(setUser);
}, [id]); // Run when ID changes!

// Hard (Debounced Search)
useEffect(() => {
  const timer = setTimeout(() => {
    fetch(`/api/search?q=${query}`).then(...);
  }, 500);
  return () => clearTimeout(timer); // Cleanup timeout on every keystroke
}, [query]);
```
</details>

# 7) Quick review checklist
- [ ] I included the dependency array `[]`.
- [ ] I used `await response.json()` to parse the body.
- [ ] I wrapped the code in `try/catch`.
- [ ] I am handling the case where data is `null` (initial render).
