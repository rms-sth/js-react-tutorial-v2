# 1) What you’re learning
**Topic**: Async JavaScript (Promises, Async/Await)

**Why it matters in React**:
*   React apps are useless without data. You need to fetch data from an API.
*   Fetching data is "slow" (it takes time). You can't freeze the screen while waiting.
*   You need to handle "Loading" and "Error" states while waiting for the Promise to finish.

# 2) JavaScript fundamentals behind it
JavaScript is **Single Threaded** (it can only do one thing at a time).
If you request data from a server, JS can't stop and wait. It must say "Okay, let me know when that's done, I'll keep working on UI."

1.  **Promise**: A receipt. "I promise to give you data later (Resolved) or tell you what went wrong (Rejected)."
2.  **Async/Await**: The modern way to handle Promises. It looks like synchronous code ("Wait for this line"), but it doesn't freeze the browser.

```javascript
// Old Way (Chaining)
fetch('/api/user')
  .then(data => console.log(data))
  .catch(err => console.error(err));

// Modern Way (Async/Await)
async function getUser() {
  try {
    const data = await fetch('/api/user');
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

# 3) React usage
We stick async logic inside `useEffect` (on mount) or Event Handlers (on click).

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);

  // 1. Fetch on Mount (useEffect)
  useEffect(() => {
    // Only async functions can 'await'. So we make an inner function.
    const fetchData = async () => {
      setLoading(true);
      try {
        const res = await fetch(`/api/users/${userId}`);
        const data = await res.json();
        setUser(data);
      } catch (error) {
        console.error("Failed", error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchData();
  }, [userId]); // Run when userId changes

  if (loading) return <div>Loading...</div>;
  if (!user) return <div>No User</div>;
  return <h1>{user.name}</h1>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Async in `useEffect` root**:
    *   *Bad Code*: `useEffect(async () => { await ... })`
    *   *Why*: `useEffect` cannot return a Promise (it expects a cleanup function).
    *   *Fix*: Create an inner `async` function and call it (like above).

2.  **Forgetting `await`**:
    *   *Code*: `const data = fetch('/api')`
    *   *Result*: `data` is a Promise, not the actual JSON!
    *   *Fix*: `const data = await fetch('/api')`

3.  **Missing Error Handling**:
    *   *Code*: `await fetch()` without `try/catch`.
    *   *Result*: If the network fails, your app crashes white screen.
    *   *Fix*: Always wrap in `try/catch`.

4.  **Setting State on Unmounted Component**:
    *   *Scenario*: You start a fetch, then switch pages. The fetch finishes and tries to `setUser`.
    *   *Error*: "Can't perform state update on unmounted component".
    *   *Fix*: (Advanced) Use a clean-up flag or modern query libraries (TanStack Query) which handle this.

5.  **Race Conditions**:
    *   *Scenario*: Click "Item 1", then quickly "Item 2". "Item 1" might finish LAST and overwrite "Item 2".
    *   *Fix*: Check if the active ID matches the result, or use an AbortController.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Always use `try/catch/finally`.
    2.  Use `finally` to set `loading(false)` (simpler than doing it in both try and catch).
    3.  For real apps, use **TanStack Query** (React Query) instead of raw `useEffect`. It solves all the race conditions/caching for you.

### Refactor demo: messy → clean
```javascript
// ❌ Messy
useEffect(() => {
  fetch('/api').then(res => {
     res.json().then(data => {
        setState(data);
     })
  })
}, []);
```

```javascript
// ✅ Clean
useEffect(() => {
  const load = async () => {
    const res = await fetch('/api');
    const data = await res.json();
    setState(data);
  };
  load();
}, []);
```

# 6) Practice section
### Easy
1.  Write a simple `async` function that waits for a hardcoded Promise (use `setTimeout`).
2.  Use `fetch` to get data from `https://jsonplaceholder.typicode.com/todos/1` and log it.

### Medium
1.  Create a "Search" function. It takes a query, fetches `/api/search?q=${query}`, and returns the results. Handle errors.
2.  Write a script that fetches User A and User B **in parallel** (at the same time) using `Promise.all`.

### Hard
1.  Write a React hook `useFetch(url)` that handles loading, error, and data state for any URL.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy 1
async function wait() {
  await new Promise(r => setTimeout(r, 1000));
  console.log("Done");
}

// Easy 2
async function getTodo() {
  const res = await fetch('https://jsonplaceholder.typicode.com/todos/1');
  console.log(await res.json());
}

// Medium 1
async function search(query) {
  try {
    const res = await fetch(`/api/search?q=${query}`);
    return await res.json();
  } catch (e) {
    return [];
  }
}

// Medium 2
async function getBoth() {
  const [userA, userB] = await Promise.all([
     fetch('/user/1'),
     fetch('/user/2')
  ]);
}
```
</details>

# 7) Quick review checklist
- [ ] I define an inner `async` function inside `useEffect`.
- [ ] I always use `await` before `fetch` AND before `.json()`.
- [ ] I wrapped my call in `try/catch`.
- [ ] I have a `loading` state to show the user something is happening.
