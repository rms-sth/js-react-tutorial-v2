# 1) What you’re learning
**Topic**: Sending Data (POST, PUT, DELETE)

**Why it matters in React**:
*   Fetching is safe (Read-Only).
*   Mutating data (Creating, Updating, Deleting) requires standard HTTP methods.
*   You usually trigger these on **Events** (Submit form, Click Delete), not on Mount.

# 2) JavaScript fundamentals behind it
`fetch` defaults to GET.
To send data, you must configure the "Init Object" (second argument):
1.  **Method**: 'POST', 'PUT', 'DELETE'.
2.  **Headers**: Content-Type: application/json.
3.  **Body**: `JSON.stringify(data)`.

# 3) React usage
We create an `async` handler function attached to an event.

```jsx
function CreateUser() {
  const [name, setName] = useState("");

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    // 1. Prepare Request
    const response = await fetch('/api/users', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name })
    });

    // 2. Handle Response
    if (response.ok) {
        alert("User Created!");
        setName(""); // Clear form
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={e => setName(e.target.value)} />
      <button>Save</button>
    </form>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Missing Headers**:
    *   *Error*: Server receives empty body.
    *   *Why*: Server doesn't know it's JSON unless you say `Content-Type: application/json`.
    *   *Fix*: Always include headers for POST/PUT.

2.  **Forgetting `JSON.stringify`**:
    *   *Code*: `body: { name: "Bob" }`
    *   *Error*: "[object Object]" sent to server.
    *   *Fix*: `body: JSON.stringify({ name: "Bob" })`.

3.  **Not updating local state after success**:
    *   *Scenario*: You delete an item on the server, but it's still visible on the screen.
    *   *Fix*: You must *also* remove it from your local React state array (Optimistic UI) or re-fetch the list.

4.  **Double Submit**:
    *   *Scenario*: User clicks "pay" 5 times because it's slow.
    *   *Result*: 5 payments.
    *   *Fix*: Disable the button while `isSubmitting` is true.

5.  **CORS Errors**:
    *   *Error*: "Access to fetch... blocked by CORS policy".
    *   *Why*: Your React app (localhost:5173) is trying to talk to a different Server (localhost:3000). The browser blocks it for security.
    *   *Fix*: Enable CORS on the backend, or use a Proxy.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Disable buttons during submit (`disabled={isSubmitting}`).
    2.  Show a "Saving..." indicator.
    3.  Optimistic Updates: Update the UI *before* the server responds (feels faster), revert if it fails.

### Refactor demo: messy → clean
```jsx
// ❌ Messy
const deleteUser = (id) => {
   fetch(`/users/${id}`, { method: 'DELETE' });
   // Did it work? Who knows. UI doesn't update.
}
```

```jsx
// ✅ Clean (Optimistic)
const deleteUser = async (id) => {
  const oldUsers = users;
  // 1. Update UI immediately (Fast!)
  setUsers(users.filter(u => u.id !== id));

  try {
     // 2. call API
     await fetch(`/users/${id}`, { method: 'DELETE' });
  } catch (e) {
     // 3. Revert if failed
     setUsers(oldUsers);
     alert("Failed to delete");
  }
}
```

# 6) Practice section
### Easy
1.  Create a button "Send Hello". When clicked, POST `{ msg: "Hello" }` to `https://jsonplaceholder.typicode.com/posts`.
2.  Log the response ID.

### Medium
1.  **Edit Form**:
    *   Inputs pre-filled with user data.
    *   On Save, send PUT request with updated data.
    *   Disable button while saving.

### Hard
1.  **Full CRUD Manager**:
    *   Show list of items.
    *   Top: "Add Item" form (POST). Update list on success.
    *   Right side: "Delete" button (DELETE). Remove from list on success.
    *   Use `try/catch` and Loading states for everything.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
const send = async () => {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts', {
     method: 'POST',
     body: JSON.stringify({ msg: "Hello" }),
     headers: { 'content-type': 'application/json' } // IMPORTANT for jsonplaceholder
  });
  const data = await res.json();
  console.log(data.id);
};

// Medium (Disable)
<button disabled={isSaving}>
  {isSaving ? "Saving..." : "Save"}
</button>
```
</details>

# 7) Quick review checklist
- [ ] I set `method: 'POST'` (or PUT/DELETE).
- [ ] I added header `Content-Type: application/json`.
- [ ] I stringified the body.
- [ ] I provided visual feedback (disabled button/loading spinner).
