# 1) What you’re learning
**Topic**: Forms & Inputs (Controlled Components)

**Why it matters in React**:
*   In HTML, inputs manage their own state (you type, it updates).
*   In React, **WE** control the state.
*   **Controlled Component**: React State (`val`) -> Input Value (`value={val}`) -> User Types (`onChange`) -> React State (`setVal`). The loop is closed.

# 2) JavaScript fundamentals behind it
It relies on the **Event Object** (`e`).
`e.target.value` contains what the user just typed.

# 3) React usage
The "Two-Way Binding" pattern.

```jsx
function SignupForm() {
  const [email, setEmail] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault(); // Stop page refresh!
    console.log("Submitting:", email);
  };

  return (
    <form onSubmit={handleSubmit}>
      <label>Email:</label>
      <input 
        type="email" 
        value={email} // 1. Controlled by State
        onChange={(e) => setEmail(e.target.value)} // 2. Update State on type
      />
      <button>Submit</button>
    </form>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Forgetting `e.preventDefault`**:
    *   *Result*: Component refreshes the whole page when you hit Submit. React state is lost.
    *   *Fix*: Always call `e.preventDefault()` in `onSubmit`.

2.  **Uncontrolled input warning**:
    *   *Code*: `useState()` (undefined start).
    *   *Result*: "A component is changing an uncontrolled input to be controlled."
    *   *Fix*: Initialize state with empty string: `useState("")`. Do not use `null`.

3.  **Forgetting `onChange`**:
    *   *Code*: `<input value={text} />`
    *   *Result*: You type, but nothing happens! Ideally React locks it because `value` is fixed to state.
    *   *Fix*: Add `onChange`.

4.  **Handling Checkboxes**:
    *   *Pitfall*: `e.target.value` is arguably useless for checkboxes.
    *   *Fix*: Use `e.target.checked` instead!

5.  **State Lag**:
    *   *Code*: `handleChange(e) { setText(e.val); console.log(text); }`
    *   *Result*: Console logs old text.
    *   *Fix*: Log `e.target.value` directly if you need to see it now, or use `useEffect`.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use one object for complex forms (`const [form, setForm] = useState({ name: "", email: "" })`).
    2.  Use a generic handler `handleChange` for that object.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Separate states)
const [first, setFirst] = useState("");
const [last, setLast] = useState("");
const [email, setEmail] = useState("");
// 3 handlers...
```

```jsx
// ✅ Clean (Unified)
const [form, setForm] = useState({ first: "", last: "", email: "" });

const handleChange = (e) => {
  const { name, value } = e.target;
  setForm({ ...form, [name]: value });
};

// Usage: <input name="first" value={form.first} onChange={handleChange} />
```

# 6) Practice section
### Easy
1.  Create an input field for "Username". Display "Welcome, [Username]" below it as you type.
2.  Initialize the input with "Guest".

### Medium
1.  **Checkbox**: A checkbox "Accept Terms". Provide a Submit button.
2.  Enable the Submit button ONLY if the checkbox is checked (`disabled={!accepted}`).

### Hard
1.  **Multi-Input Form**:
    *   Inputs: Name, Age, Bio.
    *   Store in one `formData` object.
    *   On Submit, alert the JSON string of the object.
    *   Prevent default refresh.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Medium
const [accepted, setAccepted] = useState(false);
<input type="checkbox" checked={accepted} onChange={e => setAccepted(e.target.checked)} />
<button disabled={!accepted}>Submit</button>

// Hard
const [data, setData] = useState({ name: "", age: "", bio: "" });

const handleChange = (e) => {
   setData({ ...data, [e.target.name]: e.target.value });
};

const submit = (e) => {
   e.preventDefault();
   alert(JSON.stringify(data));
};
```
</details>

# 7) Quick review checklist
- [ ] I initialized state with `""` (not null/undefined).
- [ ] I used `value={state}` AND `onChange`.
- [ ] I used `e.preventDefault()` on form submit.
- [ ] I used `e.target.checked` for checkboxes.
