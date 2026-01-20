# 1) What you’re learning
**Topic**: Reducers (`useReducer`)

**Why it matters in React**:
*   `useState` is great for simple things (number, strings, one object).
*   `useReducer` is for **Complex State Logic**.
*   Scenario: A shopping cart. "Add Item" might change the total, the count, AND the inventory list. 1 action -> Multiple state updates.
*   Centralizes logic: All your state math lives in one function, not scattered in handlers.

# 2) JavaScript fundamentals behind it
It's just the `.reduce()` concept on steroids.
`f(state, action) => newState`
*   **State**: The current data (Snapshot).
*   **Action**: An instruction object `{ type: 'ADD', payload: 1 }`.
*   **Reducer**: A pure function that calculates the next state.

# 3) React usage
`const [state, dispatch] = useReducer(reducer, initialState);`

```jsx
import { useReducer } from 'react';

// 1. Defined Outside Component (Pure Function)
function cartReducer(state, action) {
  switch (action.type) {
    case 'add':
      return { 
        ...state, 
        count: state.count + 1, 
        total: state.total + action.payload.price 
      };
    case 'reset':
      return { count: 0, total: 0 };
    default:
      return state;
  }
}

// 2. Used Inside
function ShoppingCart() {
  const [state, dispatch] = useReducer(cartReducer, { count: 0, total: 0 });

  return (
    <div>
      <p>Items: {state.count} | Total: ${state.total}</p>
      <button onClick={() => dispatch({ type: 'add', payload: { price: 10 } })}>
        Add Item ($10)
      </button>
      <button onClick={() => dispatch({ type: 'reset' })}>
        Reset
      </button>
    </div>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Mutating State in Reducer**:
    *   *Bad Code*: `state.count++`
    *   *Why*: Reducers MUST be pure. React won't update if you mutate.
    *   *Fix*: Always return a NEW object (`{ ...state, count: ... }`).

2.  **Forgetting `default` case**:
    *   *Code*: Switch without default.
    *   *Result*: If you dispatch an unknown action, it returns `undefined`. State disappears!
    *   *Fix*: `default: return state;` (Do nothing).

3.  **Complex Logic in Component**:
    *   *Pitfall*: Putting all the logic inside the `onClick` instead of the `reducer`.
    *   *Why*: Defeats the purpose. The reducer should hold the logic. The component just says "User clicked this".

4.  **No Type Safety (JS only)**:
    *   *Pitfall*: Dispatching `{ type: 'ad' }` (Typo).
    *   *Result*: Nothing happens silent failure.
    *   *Fix*: Use constants (`const ADD = 'add'`) to prevent typos.

5.  **Using it for tiny state**:
    *   *Pitfall*: Using reducer for a simple Toggle or Input.
    *   *Why*: Too much boilerplate code.
    *   *Fix*: Stick to `useState` for simple things.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use Constants for action types (`const ACTIONS = { INCREMENT: 'increment' }`).
    2.  Keep the reducer pure (No API calls inside the reducer!).
    3.  Pass `dispatch` down to children context deeply instead of passing 10 handler functions.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Complex useState)
const [users, setUsers] = useState([]);
const deleteUser = (id) => {
   // Complex Logic: remove user, update logs, lower count...
   const newUsers = users.filter(...)
   // ... 20 lines of logic ...
   setUsers(newUsers);
}
```

```jsx
// ✅ Clean (useReducer)
// In logic.js: case 'delete': return { ...state, users: filter(...), count: -1 }

// In Component:
dispatch({ type: 'delete', id: 1 }); // Simple!
```

# 6) Practice section
### Easy
1.  Create a "Counter" reducer. Actions: `increment` (+1), `decrement` (-1).
2.  Use `useReducer` to display it.

### Medium
1.  **Form Reducer**:
    *   State: `{ name: "", email: "" }`.
    *   Action: `{ type: 'input', field: 'name', value: 'Bob' }`.
    *   One generic handler updates any field.

### Hard
1.  **Todo List Reducer**:
    *   State: `[]`.
    *   Actions: `add` (id, text), `delete` (id), `toggle` (id).
    *   Implement the reducer logic properly without mutation.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy (Counter)
function reducer(state, action) {
  if (action.type === 'inc') return state + 1;
  if (action.type === 'dec') return state - 1;
  return state;
}

// Medium (Form)
function formReducer(state, action) {
  if (action.type === 'input') {
     return { ...state, [action.field]: action.value };
  }
  return state;
}
// dispatch({ type: 'input', field: 'email', value: 'a@b.com' })

// Hard (Todos)
function todoReducer(todos, action) {
  switch (action.type) {
    case 'add': 
      return [...todos, { id: Date.now(), text: action.text, done: false }];
    case 'delete':
      return todos.filter(t => t.id !== action.id);
    case 'toggle':
      return todos.map(t => t.id === action.id ? { ...t, done: !t.done } : t);
    default:
      return todos;
  }
}
```
</details>

# 7) Quick review checklist
- [ ] I used `switch` statement inside the reducer.
- [ ] I included a `default: return state` case.
- [ ] I dispatched objects with a `type`.
- [ ] I never mutated state (always returned `{...state}`).
