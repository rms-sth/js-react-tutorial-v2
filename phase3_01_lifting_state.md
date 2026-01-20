# 1) What you’re learning
**Topic**: Lifting State Up

**Why it matters in React**:
*   Data flows **Down** (Parent -> Child).
*   Sometimes **Sibling A** needs to talk to **Sibling B**.
*   Siblings cannot talk directly. They must talk to the Parent, who passes the message down.
*   "Lifting State" means moving the `useState` from the child **up** to the parent.

# 2) JavaScript fundamentals behind it
It's just **Scope**.
If `var a` is inside `function Child()`, then `Parent` can't see it.
If `var a` is inside `function Parent()`, then both `Child` and `Parent` can see it (if passed down).

Mental Model: **The Water Tank**.
*   If each apartment has its own small tank, they can't share water.
*   If you put one big tank on the Roof (Parent), pipes (Props) can send water to every apartment.

# 3) React usage
**Scenario**: Two buttons. When you click one, *both* should update.

```jsx
// ❌ WRONG: State is trapped inside Child
function Child() {
  const [count, setCount] = useState(0); 
  return <button>{count}</button>;
}
// If you have two <Child /> components, they act independently.

// ✅ RIGHT: Lift State to Parent
function Parent() {
  // 1. State lives here
  const [count, setCount] = useState(0);

  return (
    <div>
      {/* 2. Pass data (count) and control (setCount) down */}
      <Child count={count} onClick={() => setCount(count + 1)} />
      <Child count={count} onClick={() => setCount(count + 1)} />
    </div>
  );
}

function Child({ count, onClick }) {
  // 3. Child is now "Controlled". It has no state of its own.
  return <button onClick={onClick}>{count}</button>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Duplicate State**:
    *   *Bad Code*: Parent has `count`, Child also has `const [myCount, setMyCount] = useState(props.count)`.
    *   *Why*: If Parent updates `count`, Child's `myCount` **won't change** (it only initializes once). "Source of Truth" is broken.
    *   *Fix*: Don't use state in Child. Just use `props.count`.

2.  **Lifting Too High**:
    *   *Pitfall*: Moving *everything* to `App.jsx`.
    *   *Why*: Every keystroke in a tiny input re-renders the entire page. Performance killer.
    *   *Fix*: Lift state to the *closest common ancestor*, not the root.

3.  **Prop Drilling Hell**:
    *   *Pitfall*: Passing `setCount` down 5 layers just so a button can click it.
    *   *Fix*: Use Context (Advanced) or Component Composition (Phase 4).

4.  **Forgetting to pass the handler**:
    *   *Code*: `<Child count={count} />` (No onClick prop).
    *   *Result*: Child is read-only. It can't update anything.

5.  **Renaming props confusingly**:
    *   *Parent*: `<Child update={setCount} />`
    *   *Child*: `function Child({ onClick })`
    *   *Error*: `onClick` is undefined because you passed it as `update`. Names must match!

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  If two components need the same data, find their parent. Move state there.
    2.  Name the handler prop `on[Event]` (e.g., `onNameChange`, `onDelete`).
    3.  Treat the Child as "Dumb" (Display only) and Parent as "Smart" (Logic).

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Trying to sync two states)
// Child A: [text, setText]
// Child B: [text, setText]
// Trying to use useEffect to sync them... Nightmare.
```

```jsx
// ✅ Clean (Single Source of Truth)
// Parent: [text, setText]
// Child A: <Input value={text} onChange={setText} />
// Child B: <Display value={text} />
```

# 6) Practice section
### Easy
1.  Create a `Parent` with a `count` state.
2.  Create a `Display` component that just shows the number.
3.  Create a `Button` component that adds 1.
4.  Put them together so clicking `Button` updates `Display`.

### Medium
1.  **Tab Switcher**:
    *   Parent holds `activeTab` ID ("home" or "about").
    *   Pass `activeTab` + `setActiveTab` to a `responseNavBar` component.
    *   Pass `activeTab` to a `Content` component to show different text.

### Hard
1.  **Accordion**:
    *   You have 3 `Panel` components.
    *   Only **ONE** panel can be open at a time.
    *   Lift the `openIndex` state to the Parent.
    *   When you click Panel 1, Panel 2 and 3 must close automatically.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
function Parent() {
  const [c, setC] = useState(0);
  return <><Display num={c} /> <Btn add={() => setC(c+1)} /></>;
}
function Display({ num }) { return <h1>{num}</h1> }
function Btn({ add }) { return <button onClick={add}>+</button> }

// Hard (Accordion)
function Accordion() {
  const [openIndex, setOpen] = useState(0); // 0 is open by default

  return (
    <>
      <Panel isOpen={openIndex === 0} onShow={() => setOpen(0)} />
      <Panel isOpen={openIndex === 1} onShow={() => setOpen(1)} />
      <Panel isOpen={openIndex === 2} onShow={() => setOpen(2)} />
    </>
  );
}
function Panel({ isOpen, onShow }) {
  return (
    <div>
      <button onClick={onShow}>{isOpen ? "Hide" : "Show"}</button>
      {isOpen && <p>Content...</p>}
    </div>
  );
}
```
</details>

# 7) Quick review checklist
- [ ] I identified the "Lowest Common Ancestor" for the state.
- [ ] I passed the *value* down as a prop.
- [ ] I passed the *setter function* (or a handler) down as a prop.
- [ ] I removed the local state from the child components.
