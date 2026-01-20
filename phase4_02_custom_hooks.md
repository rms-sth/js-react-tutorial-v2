# 1) What you’re learning
**Topic**: Custom Hooks

**Why it matters in React**:
*   Components share **UI** (Buttons, Cards).
*   Hooks share **Logic** (Fetching data, Form handling, Toggles).
*   If you find yourself copying `useEffect` or `useState` logic between components, extract it into a Custom Hook.
*   It keeps your components clean: `const { data } = useFetch('/api')`.

# 2) JavaScript fundamentals behind it
Custom Hooks are **Just Functions**.
*   They MUST start with `use` (e.g., `useWindowSize`).
*   They can call **other Hooks** (`useState`, `useEffect`).
*   Scope: Every time you use the hook, it creates completely independent state. It does NOT share state between components (use Context for that).

# 3) React usage
Let's extract a simple "Toggle" logic.

```jsx
// 1. Define the Hook
function useToggle(initialValue = false) {
  const [on, setOn] = useState(initialValue);
  const toggle = () => setOn(!on);
  
  // Return whatever you want (array, object, value)
  return [on, toggle];
}

// 2. Use it in Component A
function Modal() {
  const [isOpen, toggleOpen] = useToggle(false);
  return (
    <>
      <button onClick={toggleOpen}>Open Modal</button>
      {isOpen && <div>Content</div>}
    </>
  );
}

// 3. Use it in Component B
function Spoiler() {
  const [visible, toggleVisible] = useToggle(false); // Independent!
  return <button onClick={toggleVisible}>Show Spoiler</button>
}
```

# 4) Common pitfalls (minimum 5)
1.  **Naming Violation**:
    *   *Bad Code*: `function createToggle() { ... }`
    *   *Why*: If it doesn't start with `use`, React (and linters) won't know it's a hook. You might break rules of hooks.
    *   *Fix*: Always start with `use`.

2.  **Conditional Hook Calls**:
    *   *Bad Code*: `if (x) { useHook() }`.
    *   *Why*: Hooks must be called in the exact same order every render.
    *   *Fix*: Top level only.

3.  **Expecting Shared State**:
    *   *Pitfall*: "I used `useUser` in Header and Sidebar, why don't they sync?"
    *   *Why*: Custom hooks just reuse *logic*, not state. `useState` inside the hook runs separately for each component.
    *   *Fix*: Use Context + Custom Hook if needs to be shared.

4.  **Over-abstraction**:
    *   *Pitfall*: Creating `useButton` that just returns a button.
    *   *Why*: Hooks are for *behavior*, Components are for *UI*. Don't mix them up needlessly.

5.  **Missing Dependencies**:
    *   *Code*: Inside your custom hook, your `useEffect` is missing deps.
    *   *Result*: Bugs will spread to every component that uses this hook.
    *   *Fix*: Be stricter with custom hooks than components.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Return an object `{ value, handler }` if there are many return values (easier to not worry about order).
    2.  Return an array `[value, set]` if it's small (like `useState`).
    3.  Keep hooks pure if possible.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Duplicated Fetch Logic)
function CompA() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  useEffect(() => { 
     fetch('/a').then(r=>r.json()).then(d => { setData(d); setLoading(false); }) 
  }, []);
  if (loading) return "Loading...";
  return data.name;
}
// CompB has the exact same code...
```

```jsx
// ✅ Clean (useFetch)
// hooks/useFetch.js
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  useEffect(() => { 
     fetch(url).then(r=>r.json()).then(d => { setData(d); setLoading(false); }) 
  }, [url]);
  return { data, loading };
}

// Usage
function CompA() {
  const { data, loading } = useFetch('/a');
  if (loading) return "Loading...";
  return data.name;
}
```

# 6) Practice section
### Easy
1.  Create `useBoolean(initial)`. It returns `{ value, setTrue, setFalse, toggle }`.
2.  Use it to control a simple "Show/Hide" text.

### Medium
1.  **useWindowWidth**: Returns the current window width (number). Updates on resize. (Use `useEffect` with cleanup!).
2.  **useInput**: Takes initial value. Returns `{ value, onChange }`.
    *   Usage: `<input {...useInput("hello")} />` (This is the ultimate controlled input shortcut).

### Hard
1.  **useLocalStorage(key, initialValue)**:
    *   Initialize state from localStorage (lazy initializer `useState(() => ...)`).
    *   When state updates, save to localStorage (`useEffect`).
    *   This makes any variable persistent!

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
function useBoolean(init) {
  const [v, setV] = useState(init);
  return { value: v, setTrue:()=>setV(true), setFalse:()=>setV(false), toggle:()=>setV(!v) };
}

// Medium 1 (Window)
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  useEffect(() => {
    const handle = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handle);
    return () => window.removeEventListener('resize', handle);
  }, []);
  return width;
}

// Medium 2 (Input)
function useInput(init) {
  const [val, setVal] = useState(init);
  return { value: val, onChange: e => setVal(e.target.value) };
}

// Hard (useLocalStorage)
function useLocalStorage(key, init) {
  const [val, setVal] = useState(() => {
     const saved = localStorage.getItem(key);
     return saved ? JSON.parse(saved) : init;
  });
  
  useEffect(() => {
     localStorage.setItem(key, JSON.stringify(val));
     // Optional: Handle cleanup or error
  }, [key, val]);
  
  return [val, setVal];
}
```
</details>

# 7) Quick review checklist
- [ ] My hook name starts with `use`.
- [ ] I called other hooks inside it (`useState`, `useEffect`).
- [ ] I understand it doesn't share state globally (unless using Context).
- [ ] I abstracted complex logic out of my view components.
