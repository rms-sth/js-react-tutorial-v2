# 1) What you’re learning
**Topic**: Loading & Error States

**Why it matters in React**:
*   Network requests are not instant. Users need to know something is happening.
*   Network requests fail (Offline, 500 Error). Users need to know why it failed.
*   A blank white screen is the worst User Experience (UX).

# 2) JavaScript fundamentals behind it
It's just **Booleans** and **Try/Catch**.
*   `isLoading`: True while waiting, False when done.
*   `error`: Null initially, String if `.catch()` happens.

# 3) React usage
Triple State Pattern: `data`, `loading`, `error`.

```jsx
function UserProfile() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true); // Start true!
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchUser()
      .then(data => {
         setUser(data);
         setError(null); // Clear previous errors
      })
      .catch(err => setError(err.message))
      .finally(() => setLoading(false)); // Done regardless of success/fail
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div className="error">Error: {error}</div>;
  
  return <h1>{user.name}</h1>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Loading is false initially**:
    *   *Bad*: `useState(false)`.
    *   *Result*: Component renders "Empty Data" for 1 millisecond -> Then flashes "Loading" -> Then shows data. Flicker effect.
    *   *Fix*: Start `loading = true` if you fetch on mount.

2.  **Not clearing error**:
    *   *Scenario*: User failed once. Retries. Succeeds.
    *   *Result*: Even though `user` is set, `error` is still "Failed".
    *   *Fix*: `setError(null)` at the start of every new request.

3.  **Assuming `fetch` throws on 404**:
    *   *Pitfall*: `fetch` ONLY throws on network disconnected. It does NOT throw on "404 Not Found" or "500 Server Error".
    *   *Fix*: You must check `if (!response.ok) throw new Error('Failed');`.

4.  **UI Jumps**:
    *   *Pitfall*: Loading spinner is 20px tall. Content is 500px tall. Screen jumps wildly.
    *   *Fix*: Use "Skeleton Screens" (Empty gray boxes) that match the content size.

5.  **Infinite Error Loop**:
    *   *Pitfall*: `useEffect` depends on `error`. `error` changes -> Effect runs -> Fetch fails -> `setError` -> Effect runs...
    *   *Fix*: Don't put `error` in dependency array unless you *want* to retry automatically.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use `.finally(() => setLoading(false))` to ensure loading stops even if it crashes.
    2.  Check `response.ok`.
    3.  Create a generic `<AsyncView loading={...} error={...} />` component to handle this UI everywhere.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Silent failure)
fetch(url).then(res => res.json()).then(setData);
// User sees nothing if it breaks.
```

```jsx
// ✅ Clean (Safe Fetch Wrapper)
const safeFetch = async () => {
  setLoading(true);
  setError(null);
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(res.statusText);
    const json = await res.json();
    setData(json);
  } catch (e) {
    setError(e.message);
  } finally {
    setLoading(false);
  }
};
```

# 6) Practice section
### Easy
1.  Take your "Todos" fetch from Module 1.
2.  Add a `loading` state. Show "Getting Todos..." while fetching.
3.  Add a `setTimeout` of 2 seconds in the fetch so you can actually see the loading message.

### Medium
1.  **Simulate Error**:
    *   Try to fetch from `https://jsonplaceholder.typicode.com/invalid-url`.
    *   Catch the error and display "Oops! Could not load.".
    *   Add a "Retry" button that calls the fetch function again.

### Hard
1.  **Skeleton Loader**:
    *   Create a component `<SkeletonTask />` that is just a gray rectangle.
    *   While loading, render an array of 5 skeletons: `[1,2,3,4,5].map(i => <SkeletonTask key={i} />)`.
    *   When loaded, swap them for real tasks.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Medium (Retry)
function App() {
  const [err, setErr] = useState(null);
  const load = () => {
     setErr(null);
     fetch(badUrl).catch(e => setErr("Failed"));
  };
  if (err) return <button onClick={load}>Retry</button>;
}

// Hard (Skeleton)
if (loading) {
  return Array(5).fill(0).map((_, i) => <div key={i} className="skeleton" />);
}
```
</details>

# 7) Quick review checklist
- [ ] I initialized `loading` to true (for mount fetches).
- [ ] I checked `response.ok` manually.
- [ ] I used `.finally()` to turn off loading.
- [ ] I provided a way for the user to recover (Retry button).
