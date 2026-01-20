# 1) What you’re learning
**Topic**: Conditional Rendering

**Why it matters in React**:
*   React doesn't have `ng-if` or `v-if` like other frameworks.
*   You use standard JavaScript (`if`, `&&`, `? :`) to show or hide elements.
*   Examples: "Loading..." vs Data, "Log In" vs "Log Out", Admin features.

# 2) JavaScript fundamentals behind it
React Components are functions. You can return different things based on logic.
*   **Ternary**: `condition ? trueThing : falseThing`.
*   **AND Operator**: `condition && thing`. (Short-circuiting: If condition is false, JS stops and returns nothing).

# 3) React usage

**Method 1: The Ternary (Fork in the road)**
Use this when you have **two states** (A or B).
```jsx
function LoginButton({ isLoggedIn }) {
  return (
    <button>
      {isLoggedIn ? "Log Out" : "Log In"}
    </button>
  );
}
```

**Method 2: The AND Operator (Gatekeeper)**
Use this when you have **one state** (Show or Hide).
```jsx
function AdminPanel({ isAdmin }) {
  return (
    <div>
      <h1>Welcome User</h1>
      {/* If isAdmin is false, the rest is ignored (renders nothing) */}
      {isAdmin && <button>Delete Website</button>}
    </div>
  );
}
```

**Method 3: Early Return (Guard Clause)**
Use this to stop the whole component from rendering.
```jsx
function Profile({ isLoading, user }) {
  if (isLoading) {
    return <Spinner />; // Stop here! Don't run code below.
  }
  
  return <h1>{user.name}</h1>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Rendering `0`**:
    *   *Bad Code*: `{ items.length && <List /> }`
    *   *Pitfall*: If length is 0, JS returns `0` (which renders on screen!). It doesn't return "nothing".
    *   *Fix*: `{ items.length > 0 && <List /> }` (Make it a pure boolean).

2.  **Excessive Ternaries**:
    *   *Bad Code*: `isA ? <A/> : isB ? <B/> : isC ? <C/> : null`
    *   *Why*: Hard to read.
    *   *Fix*: Use `if/else` logic outside the return to determine what to show.

3.  **Using `if` inside JSX**:
    *   *Code*: `return <div> { if (x) { ... } } </div>`
    *   *Error*: Syntax Error. JSX only accepts *expressions* (values), not *statements* (if blocks).
    *   *Fix*: Use Ternary `?` or extract logic outside.

4.  **Duplicating Code**:
    *   *Bad*:
        ```jsx
        if (isAdmin) return <div className="red">Hello</div>
        else return <div className="blue">Hello</div>
        ```
    *   *Fix*: Only make the *dynamic part* conditional:
        `<div className={isAdmin ? "red" : "blue"}>Hello</div>`

5.  **State updates on unmounted component**:
    *   (Related to Conditional Rendering): If you hide a component `<Child />` (unmount it), its state is destroyed.
    *   Don't expect the text input inside to survive if you toggle it off and on.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use `&&` for "Show/Hide".
    2.  Use `? :` for "Either/Or".
    3.  Use "Early Return" for Loading/Error states.

### Refactor demo: messy → clean
```jsx
// ❌ Messy
return (
  <div>
    {isLoading ? <Spinner /> : 
      error ? <ErrorMsg /> : 
      <div>{data.title}</div>
    }
  </div>
);
```

```jsx
// ✅ Clean (Guard Clauses)
if (isLoading) return <Spinner />;
if (error) return <ErrorMsg />;

return <div>{data.title}</div>;
```

# 6) Practice section
### Easy
1.  Create a component `Welcome` that takes `name`. If `name` is missing, render "Hello Guest". If present, "Hello [name]".
2.  Create a "Show Details" button. When clicked, it reveals a paragraph of text below it.

### Medium
1.  **Tab System**: Render 3 buttons. Logic: `activeTab === 'A' && <ContentA />`. Only show the content matching the active button.
2.  **Notification Badge**: If `count > 0`, show a red badge with the number. If 0, show nothing. (Watch out for the "0" bug!).

### Hard
1.  **Auth Flow**:
    *   If `isLoading` -> specific Spinner.
    *   If `!isAuth` -> Login Screen.
    *   If `isAuth && !isVerified` -> "Verify Email" screen.
    *   If `isAuth && isVerified` -> Dashboard.
    *   Implement this using clean `if/else` returns (not nested ternaries).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy 1
<h1>Hello {name || "Guest"}</h1>

// Medium 2
{count > 0 && <span className="badge">{count}</span>}

// Hard
function App({ user, loading }) {
  if (loading) return <Spinner />;
  if (!user) return <Login />;
  if (!user.verified) return <VerifyEmail />;
  
  return <Dashboard />;
}
```
</details>

# 7) Quick review checklist
- [ ] I avoided the `0` printing bug (`length > 0`).
- [ ] I used simple ternaries inside JSX.
- [ ] I used early returns for complex "if/else" logic.
- [ ] I remember that hiding a component destroys its local state.
