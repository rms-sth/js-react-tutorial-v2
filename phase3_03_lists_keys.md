# 1) What you’re learning
**Topic**: Lists & Keys

**Why it matters in React**:
*   Most apps are lists (Feed of posts, List of users, Shopping Cart items).
*   You don't write `<div 1> <div 2> <div 3>` manually.
*   You use `.map()` to generate UI from data.
*   **Keys** are critical to help React track items when they move, delete, or re-order.

# 2) JavaScript fundamentals behind it
*   **`Array.map()`**: It takes an array of Data X and turns it into an array of UI Y.
*   It returns a **new array**.

```javascript
const data = ["Apple", "Orange"];
const ui = data.map(item => <h1>{item}</h1>);
// Result: [ <h1>Apple</h1>, <h1>Orange</h1> ]
```

# 3) React usage
React renders arrays of elements automatically.

```jsx
function GroceryList() {
  const items = [
    { id: 1, name: "Milk" },
    { id: 2, name: "Bread" },
  ];

  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>
          {item.name}
        </li>
      ))}
    </ul>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Using Index as Key**:
    *   *Bad Code*: `key={index}`
    *   *Why*: If you delete item #1, item #2 becomes item #1. React thinks "Oh, item #1 changed text" instead of "Item #1 is gone". Bugs happen (especially with inputs).
    *   *Fix*: Always use a unique ID from the database (`item.id`).

2.  **Missing Key**:
    *   *Error*: "Each child in a list should have a unique 'key' prop."
    *   *Result*: React re-renders the WHOLE list on every change instead of just the one item. Slow.

3.  **Keys on the wrong element**:
    *   *Bad Code*: 
        ```jsx
        items.map(item => (
          <>
            <h1 key={item.id}>{item.name}</h1> {/* Wrong! */}
            <p>Desc</p>
          </>
        ))
        ```
    *   *Why*: The Key must be on the **outermost** element returned by the map.
    *   *Fix*: `<React.Fragment key={item.id}>` (or a `div`).

4.  **Implicit Return Confusion**:
    *   *Code*: `items.map(item => { <li>{item}</li> })`
    *   *Result*: Nothing shows up!
    *   *Why*: You used curly braces `{}` but forgot `return`.
    *   *Fix*: Use parens `()` for implicit return: `items.map(item => ( ... ))`.

5.  **Rendering Objects**:
    *   *Code*: `items.map(item => <div>{item}</div>)`
    *   *Error*: "Objects are not valid as a React child".
    *   *Fix*: `{item.name}`

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Always use `.map()`.
    2.  Always use `item.id` as Key.
    3.  Extract the list item into a separate component if it's complex (`<ListItem key={item.id} data={item} />`).

### Refactor demo: messy → clean
```jsx
// ❌ Messy
{users.map((u, i) => {
   return <div key={i}>
      <b>{u.name}</b>
      <span>{u.email}</span>
      <button onClick={() => del(i)}>X</button>
   </div>
})}
```

```jsx
// ✅ Clean
{users.map((user) => (
  <UserRow 
    key={user.id}    // ID as key
    user={user} 
    onDelete={() => handleDelete(user.id)} 
  />
))}
```

# 6) Practice section
### Easy
1.  Render a list of strings `["A", "B", "C"]` into 3 paragraphs.
2.  Add a `key` using the string itself (assuming they are unique).

### Medium
1.  Render a list of objects `{ id, title, completed }`.
2.  If `completed` is true, put a strikethrough line on the title. (Conditional styling).

### Hard
1.  **Selection List**:
    *   Render a list of items.
    *   When you click one, it becomes "Selected" (highlighted background).
    *   Only one item can be selected at a time. (Lift state `selectedId`).

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy
{["A", "B", "C"].map(x => <p key={x}>{x}</p>)}

// Medium
{todos.map(todo => (
  <div 
    key={todo.id} 
    style={{ textDecoration: todo.completed ? "line-through" : "none" }}
  >
    {todo.title}
  </div>
))}

// Hard
function List() {
  const [selectedId, setSelected] = useState(null);
  
  return items.map(item => (
     <li 
       key={item.id}
       className={selectedId === item.id ? "active" : ""}
       onClick={() => setSelected(item.id)}
     >
       {item.name}
     </li>
  ));
}
```
</details>

# 7) Quick review checklist
- [ ] I used `item.id` (database ID) as the key.
- [ ] I did not use the array index `i` as the key (unless list is static).
- [ ] I placed the key on the **outermost** element inside the map.
- [ ] I used `()` for implicit return to avoid "missing return" bugs.
