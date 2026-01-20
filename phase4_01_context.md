# 1) What you’re learning
**Topic**: Context API (`useContext`)

**Why it matters in React**:
*   **Prop Drilling** is painful (passing data down 10 levels).
*   **Context** is a "Teleporter".
*   You put data in a Provider at the top, and *any* child component can grab it directly, skipping the middle layers.
*   Ideal for: User Auth, Theme (Dark Mode), Language Settings.

# 2) JavaScript fundamentals behind it
It's just **Closure** and **Scope**.
Think of it like a Global Variable, but scoped to a specific part of your Component Tree.

# 3) React usage
Three Steps:
1.  **Create**: `createContext()`.
2.  **Provide**: Wrap parents in `<Context.Provider value={...}>`.
3.  **Consume**: Children use `useContext(Context)`.

```jsx
import { createContext, useContext, useState } from 'react';

// 1. Create the Context (The "Channel")
const ThemeContext = createContext(null);

// 2. The Provider (The "Broadcast Tower")
function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Navbar /> {/* No props passed! */}
      <Main />
    </ThemeContext.Provider>
  );
}

// 3. The Consumer (The "Radio")
// Deeply nested component
function ToggleButton() {
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Current: {theme}
    </button>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Overusing Context**:
    *   *Pitfall*: Putting *everything* in Context to avoid props.
    *   *Why*: Context makes components harder to reuse (they *must* have the provider). Performance can suffer if not careful.
    *   *Fix*: Use Props for 1-2 levels. Use Context for "Global" things.

2.  **Missing Provider**:
    *   *Error*: `useContext` returns `undefined` (or the default value).
    *   *Why*: You forgot to wrap the app in `<Provider>`.
    *   *Fix*: Check your `App.jsx` or `main.jsx`.

3.  **Performance (Re-renders)**:
    *   *Pitfall*: `value={{ a: 1, b: 2 }}` creates a NEW object every render.
    *   *Result*: Every component consuming context re-renders, even if data didn't change (rarely an issue for small apps, big issue for huge ones).
    *   *Fix*: Use `useMemo` for the value object (Advanced).

4.  **Complex Logic inside Component**:
    *   *Bad*: Writing 50 lines of Auth logic inside `App.jsx`.
    *   *Fix*: Create a separate file `AuthProvider.jsx` that exports a custom component `<AuthProvider>`.

5.  **Default Value Confusion**:
    *   *Code*: `createContext("defaultValue")`
    *   *Pitfall*: This default is ONLY used if there is **NO Provider** above. It is NOT the "initial state" of the provider.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Create a custom hook `useTheme()` so consumers don't need to import the Context object directly.
    2.  Separate the Provider into its own file.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Raw usage)
// Page.jsx
import { UserContext } from './App';
const user = useContext(UserContext); // Must import Context + Hook
```

```jsx
// ✅ Clean (Custom Hook pattern)
// context/UserContext.jsx
const UserContext = createContext();

export function UserProvider({ children }) {
  const [user, setUser] = useState(null);
  return <UserContext.Provider value={user}>{children}</UserContext.Provider>;
}

// Custom Hook!
export const useUser = () => useContext(UserContext);

// Page.jsx (Usage)
import { useUser } from './context/UserContext';
const user = useUser(); // Clean!
```

# 6) Practice section
### Easy
1.  Create a `ColorContext`. Pass a color "red" from App to a button deep down.
2.  The button style should use that color.

### Medium
1.  **Dark Mode**:
    *   State `isDark` in App.
    *   Context provides `{ isDark, toggle }`.
    *   Deep component "Card" changes background color based on `isDark`.
    *   Another deep component "Switch" toggles it.

### Hard
1.  **Auth Context (Mock)**:
    *   Create `AuthProvider`. It holds `user` (null or object).
    *   Provide `login(username)` function: sets user object.
    *   Provide `logout()` function: sets user to null.
    *   Create a `Navbar` that shows "Login" button (if null) or "Welcome [Name] | Logout" (if user).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
const ColorCtx = createContext();
<ColorCtx.Provider value="red"><Child/></ColorCtx.Provider>
const color = useContext(ColorCtx);

// Medium (Dark Mode)
const ThemeCtx = createContext();
function App() {
  const [dark, setDark] = useState(false);
  return <ThemeCtx.Provider value={{ dark, toggle: () => setDark(!dark) }}><Page/></ThemeCtx.Provider>
}
function Card() {
  const { dark } = useContext(ThemeCtx);
  return <div style={{ background: dark ? "#333" : "#fff" }}>Content</div>
}

// Hard (Auth)
const AuthCtx = createContext();
function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const login = (name) => setUser({ name });
  const logout = () => setUser(null);
  return <AuthCtx.Provider value={{ user, login, logout }}>{children}</AuthCtx.Provider>
}
```
</details>

# 7) Quick review checklist
- [ ] I used `createContext` outside the component.
- [ ] I wrapped my app (or section) in `<Provider>`.
- [ ] I passed a `value` prop to the Provider.
- [ ] I used `useContext` to consume it.
- [ ] (Bonus) I created a custom hook wrapper (`useMyContext`).
