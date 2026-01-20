# 1) What you’re learning
**Topic**: JSON Handling (`stringify` / `parse`)

**Why it matters in React**:
*   The internet speaks JSON (JavaScript Object Notation).
*   Your API sends JSON. You receive JSON.
*   Local Storage stores Strings (so you must convert Objects -> JSON String).

# 2) JavaScript fundamentals behind it
JSON is just a text format that *looks* like a JS object.
Note: Key names in JSON MUST be wrapped in double quotes `"key": "value"`.

1.  **`JSON.stringify(obj)`**: Turns a JS Object into a JSON String. (Sending data).
2.  **`JSON.parse(string)`**: Turns a JSON String back into a JS Object. (Receiving data).

```javascript
const user = { id: 1, name: "Bob" };

// 1. Stringify (Object -> Text)
const jsonString = JSON.stringify(user); 
// Result: '{"id":1,"name":"Bob"}'

// 2. Parse (Text -> Object)
const parsedUser = JSON.parse(jsonString);
// Result: { id: 1, name: "Bob" }
```

# 3) React usage
We use this for **Local Storage** (saving data in the browser) and **API Requests**.

```jsx
// 1. Sending Data (POST request)
async function saveUser(userData) {
  await fetch('/api/save', {
    method: 'POST',
    body: JSON.stringify(userData) // Must send string over the wire
  });
}

// 2. Local Storage Hook
function useStickyState() {
  const [theme, setTheme] = useState(() => {
    // Read from storage on load
    const saved = localStorage.getItem("theme");
    // Parse the string back to an object (or value)
    return saved ? JSON.parse(saved) : "light";
  });

  useEffect(() => {
    // Save to storage on change
    localStorage.setItem("theme", JSON.stringify(theme));
  }, [theme]);
}
```

# 4) Common pitfalls (minimum 5)
1.  **Parsing "undefined"**:
    *   *Code*: `JSON.parse(undefined)`
    *   *Error*: Syntax Error.
    *   *Fix*: Check if the string exists first. `string && JSON.parse(string)`.

2.  **Deep Copy Shortcut**:
    *   *Trick*: `JSON.parse(JSON.stringify(obj))` creates a deep copy.
    *   *Pitfall*: It deletes Functions, Dates, and `undefined` values! Be careful.

3.  **Circular References**:
    *   *Code*: `obj.self = obj; JSON.stringify(obj)`
    *   *Error*: "Converting circular structure to JSON".
    *   *Fix*: Don't nest an object inside itself if you plan to stringify it.

4.  **Trailing Commas**:
    *   *JSON*: `{"a": 1,}` -> Error! JSON hates trailing commas. JS loves them.

5.  **Formatting**:
    *   *Code*: `JSON.stringify(data, null, 2)`
    *   *Why*: If you log a huge JSON blob, it's unreadable. adding `null, 2` formats it with 2-space indentation. Great for debugging!

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Always wrap `JSON.parse` in a `try/catch` block. If the data is corrupted, your app crashes.
    2.  Use `JSON.stringify(obj, null, 2)` for logging.

### Refactor demo: messy → clean
```javascript
// ❌ Messy (Unsafe Parse)
const data = localStorage.getItem("settings");
const settings = JSON.parse(data); // If data is null/garbage, app crashes.
```

```javascript
// ✅ Clean (Safe Parse)
const data = localStorage.getItem("settings");
let settings = {};
try {
  settings = JSON.parse(data) || {};
} catch (e) {
  console.warn("Settings corrupted, resetting");
}
```

# 6) Practice section
### Easy
1.  Create an object `pet = { type: "cat" }`. Convert it to a string.
2.  Take the string `'{"id": 10}'` and convert it to a JS object.

### Medium
1.  Write a function `saveToLocal(key, value)` that safely stringifies and saves to localStorage.
2.  Write `getFromLocal(key)` that parses and returns the data (or null if missing).

### Hard
1.  Try to stringify an object containing a function: `{ doWork: () => {} }`. Log the result. What happened to the function?

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy 1
JSON.stringify(pet);

// Easy 2
JSON.parse('{"id": 10}');

// Medium
const saveToLocal = (key, val) => localStorage.setItem(key, JSON.stringify(val));
const getFromLocal = (key) => JSON.parse(localStorage.getItem(key));

// Hard
// The function disappears!
// Result: "{}"
// JSON only supports data (strings, numbers, booleans, objects, arrays), not logic.
```
</details>

# 7) Quick review checklist
- [ ] I used `JSON.stringify` before sending data to API.
- [ ] I used `JSON.parse` when reading from LocalStorage.
- [ ] I remembered that JSON keys need double quotes `""`.
- [ ] I wrapped `parse` in `try/catch` to be safe.
