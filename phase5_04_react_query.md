# 1) What you’re learning
**Topic**: React Query (TanStack Query)

**Why it matters in React**:
*   Managing `loading`, `error`, `data`, `refetching`, `caching`, `deduplicating` manually with `useEffect` is **HARD**.
*   **React Query** is the industry standard library that does all of that for you in 1 line.
*   It caches data. If you go to "Home" -> "Profile" -> "Home", the data is instantly there (no loading spinner!).

# 2) JavaScript fundamentals behind it
It uses a **Cache Key** system.
`['user', 1]` -> Maps to the data for User ID 1.
If the key exists in memory and is fresh, it returns it instantly. If not, it runs your fetch function.

# 3) React usage
1.  Wrap App in `<QueryClientProvider>`.
2.  Use `useQuery(key, fetcher)`.

```jsx
import { useQuery } from '@tanstack/react-query';

// The Fetcher Function (Standard JS)
const fetchTodos = async () => {
  const res = await fetch('/api/todos');
  return res.json();
};

function TodoList() {
  // The Magic Hook
  const { data, isLoading, error } = useQuery({
     queryKey: ['todos'], 
     queryFn: fetchTodos 
  });

  if (isLoading) return <span>Loading...</span>;
  if (error) return <span>Error: {error.message}</span>;

  return <div>{data.length} Todos</div>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Missing Global Provider**:
    *   *Error*: "No QueryClient set, use QueryClientProvider..."
    *   *Fix*: You must wrap your root App.

2.  **Keys must be Arrays**:
    *   *Old Version*: `useQuery('todos', ...)`
    *   *New Version (v5)*: `useQuery({ queryKey: ['todos'], ... })`. Always use an array!

3.  **Keys must be Unique**:
    *   *Pitfall*: Using `['user']` for ALL users.
    *   *Result*: User 1's data will overwrite User 2's data in the cache.
    *   *Fix*: Include ID in key: `['user', userId]`.

4.  **Not returning data**:
    *   *Pitfall*: Your fetcher function forgets to `return res.json()`.
    *   *Result*: `data` remains undefined.

5.  **Ignoring `isPending` vs `isLoading`**:
    *   (Advanced): v5 distinguishes between "Initial Loading" and "Background Refetching". Be aware of which one you want.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Pass Dependency variables into the Key: `useQuery({ queryKey: ['search', text], ... })`. It will auto-refetch when `text` changes!
    2.  Use `DevTools` to inspect the cache.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Manual useEffect)
useEffect(() => {
   setLoading(true);
   fetch(url).then(d => { setData(d); setLoading(false); })
}, [url]);
// + 20 lines to handle caching, race conditions, refetch on focus...
```

```jsx
// ✅ Clean (React Query)
const { data } = useQuery({ 
  queryKey: ['data', url], 
  queryFn: () => fetch(url).then(r => r.json()) 
});
// Handles caching, refetching, deduplication, stale-time automatically.
```

# 6) Practice section
### Easy
1.  Install `npm i @tanstack/react-query`.
2.  Wrap your App in the Provider.
3.  Replace your "Get Todos" useEffect with `useQuery`.

### Medium
1.  **Refetch Button**:
    *   Get `refetch` from the hook: `const { refetch } = useQuery(...)`.
    *   Add a button "Refresh List" that calls it manually.

### Hard
1.  **Mutations (Sending Data)**:
    *   Use `useMutation` to create a new Todo.
    *   On success, invalidate the `['todos']` query so the list updates automatically.
    *   `queryClient.invalidateQueries(['todos'])`.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy (Setup)
const client = new QueryClient();
<QueryClientProvider client={client}><App/></QueryClientProvider>

// Hard (Mutation)
const mutation = useMutation({
  mutationFn: (newTodo) => axios.post('/todos', newTodo),
  onSuccess: () => {
    // Boom! List refreshes automatically. No manual state update needed.
    queryClient.invalidateQueries({ queryKey: ['todos'] });
  }
});

// Usage
<button onClick={() => mutation.mutate({ title: "New" })}>Add</button>
```
</details>

# 7) Quick review checklist
- [ ] I wrapped my app in `QueryClientProvider`.
- [ ] My `queryKey` is an Array `['key', id]`.
- [ ] I included all variables (`id`, `filter`) in the Key.
- [ ] I understand this replaces `useEffect` for fetching.
