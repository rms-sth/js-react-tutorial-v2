# 1) What you’re learning
**Topic**: Side Effects (`useEffect`)

**Why it matters in React**:
*   React Components are supposed to be "Pure" (Input Props -> Output JSX).
*   But apps need to do "Side Effects" (Fetch API, Change Page Title, Subscribe to Chat).
*   **useEffect** is the designated safe zone for these "Impure" actions.

# 2) JavaScript fundamentals behind it
React renders... AND THEN runs Effects.
*   **Render**: Think "painting the screen". (Should be fast, clean).
*   **Effect**: Think "Doing the heavy lifting afterward". (Network calls, timers).

# 3) React usage
`useEffect(function, dependenciesArray)`

1.  **Every Render**: No array. (Rare).
2.  **Mount Only** (On Load): Empty array `[]`. (Common for API calls).
3.  **On Change**: Array with variables `[userId]`. Runs when `userId` changes.

```jsx
import { useEffect, useState } from 'react';

function UserPage({ id }) {
  const [data, setData] = useState(null);

  // Run this logic WHENEVER 'id' changes.
  useEffect(() => {
    console.log("Fetching new user...");
    fetch(`/api/user/${id}`)
      .then(res => res.json())
      .then(json => setData(json));
      
    // Optional: Cleanup function (runs before next effect or unmount)
    return () => console.log("Cleaning up old request...");
  }, [id]); // Dependency Array

  return <div>{data?.name}</div>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Missing Dependency Array**:
    *   *Code*: `useEffect(() => { ... })` (No `[]`).
    *   *Result*: Runs infinitely if you set state inside it! Loop of Death. 💀
    *   *Fix*: Pass `[]` or `[prop]`.

2.  **Lying about Dependencies**:
    *   *Scenario*: You use `userId` inside the effect, but don't put it in the array `[]`.
    *   *Result*: The effect uses the stale (old) `userId` forever. Bugs!
    *   *Fix*: If you use a variable inside, put it in the array. (ESLint helps here).

3.  **Object Dependencies**:
    *   *Code*: `useEffect(..., [userObj])`
    *   *Pitfall*: Objects are compared by reference. If `userObj` is recreated every render (even if identical data), the Effect re-runs constantly.
    *   *Fix*: Use `userObj.id` in the array, or `useMemo`.

4.  **Async Function as Effect**:
    *   *Bad Code*: `useEffect(async () => { ... })`
    *   *Error*: useEffect must return a *cleanup function*, not a Promise.
    *   *Fix*: define `async function fetchData()` inside, then call `fetchData()`.

5.  **Memory Leaks**:
    *   *Scenario*: `setInterval` inside useEffect without cleanup.
    *   *Result*: Every time the component re-renders, you start a NEW timer. 10 renders = 10 timers running at once.
    *   *Fix*: return `() => clearInterval(timer)` from the effect.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Keep effects small. One use case per useEffect.
    2.  Always define the dependency array.
    3.  If you set state based on previous state, use the functional updater (`setCount(c => c+1)`), so you don't have to add `count` to the dependency array.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Two jobs in one effect)
useEffect(() => {
  document.title = "Hello";
  fetch('/api').then(...);
}, []);
```

```jsx
// ✅ Clean (Separated concerns)
useEffect(() => {
  document.title = "Hello";
}, []);

useEffect(() => {
  const load = async () => { ... };
  load();
}, []); // This one might have different dependencies later!
```

# 6) Practice section
### Easy
1.  Create a component that logs "Component Mounted" ONLY once when it loads.
2.  Create a component that updates the browser tab title (`document.title`) every time you click a counter button.

### Medium
1.  **Window Resize**: Add a `resize` event listener in usagesEffect. Log the window width.
    *   **Crucial**: Remove the listener in the cleanup function!
2.  **Countdown**: Create a timer that counts down from 10 to 0 using `setInterval` inside useEffect. Stop at 0.

### Hard
1.  **Fetch on Type**: An input field. When user types, wait 500ms (debounce), then log "Searching for [text]".
    *   If user types again before 500ms, cancel the previous timeout (cleanup!).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy 1
useEffect(() => console.log("Mounted"), []);

// Easy 2
useEffect(() => { document.title = `Count: ${count}`; }, [count]);

// Medium 1 (Resize)
useEffect(() => {
  const handleResize = () => console.log(window.innerWidth);
  window.addEventListener('resize', handleResize);
  return () => window.removeEventListener('resize', handleResize); // Cleanup!
}, []);

// Hard (Debounce)
useEffect(() => {
  const timer = setTimeout(() => {
    console.log("Searching for:", text);
  }, 500);
  // If 'text' changes before 500ms, this runs and kills the old timer
  return () => clearTimeout(timer); 
}, [text]);
```
</details>

# 7) Quick review checklist
- [ ] I included the dependency array `[]`.
- [ ] I listed ALL variables I used inside the array.
- [ ] I included a cleanup function if I used subscriptions/timers.
- [ ] I did NOT make the effect function `async` directly.
