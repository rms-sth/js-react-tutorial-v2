# 1) What you’re learning
**Topic**: Destructuring (Arrays & Objects)

**Why it matters in React**:
*   It's how you read **Props**. (`function Button({ label })` instead of `props.label`).
*   It's how you read **State**. (`const [count, setCount] = useState(0)`).
*   It saves typing repeats like `user.name`, `user.age`, `user.email`... just grab them all at once!

# 2) JavaScript fundamentals behind it
Destructuring is "Unpacking". You take a collection (Object or Array) and rip out the pieces you want into variables.

1.  **Object Destructuring**: Match the **Key** name.
2.  **Array Destructuring**: Match the **Position** (Order).

```javascript
// Object: Grab by Key
const person = { name: "Bob", age: 30 };
const { name, age } = person; 
// Now you have a variable 'name' ("Bob") and 'age' (30)

// Array: Grab by Order
const colors = ["red", "blue"];
const [first, second] = colors;
// 'first' is "red", 'second' is "blue"
```

# 3) React usage
This is the #1 syntax you will see in React docs.

```jsx
// 1. Props Destructuring (Most Common)
function UserCard({ name, role = "Guest" }) { // Unpacking props immediately
  return <h1>{name} is a {role}</h1>;
}

// 2. State Destructuring (Array)
function Counter() {
  // useState returns an array [value, setterFunction]
  const [count, setCount] = useState(0); 

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

# 4) Common pitfalls (minimum 5)
1.  **Wrong Brackets**:
    *   *Bad Code*: `const [name] = userObj;` (Using `[]` for an Object!)
    *   *Error*: "userObj is not iterable".
    *   *Fix*: Objects use `{}`, Arrays use `[]`.

2.  **Missing Keys**:
    *   *Code*: `const { pizza } = user;` (If user doesn't have pizza...)
    *   *Result*: `undefined` (No error, just silent failure).
    *   *Fix*: Defaults: `const { pizza = "Cheese" } = user;`

3.  **Renaming Confusion**:
    *   *Code*: `const { name: fullName } = user;`
    *   *Pitfall*: You tried to access `name` later.
    *   *Why*: You *renamed* it to `fullName`. `name` variable doesn't exist anymore!

4.  **Deep Destructuring**:
    *   *Code*: `const { address: { street } } = user;`
    *   *Pitfall*: If `user.address` is missing, your app CRASHES.
    *   *Fix*: Be careful. Often safer to do `const street = user.address?.street`.

5.  **Defaults don't work on null**:
    *   *Code*: `const { role = "Guest" } = { role: null };`
    *   *Result*: `role` is `null`.
    *   *Why*: Defaults only trigger on `undefined`.
    *   *Fix*: Manual check `role || "Guest"`.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Always destructure props in the function arguments `({ prop1, prop2 })`.
    2.  Use default values in the destructuring `({ isActive = false })`.
    3.  Don't destructure more than 2 levels deep (hard to read).

### Refactor demo: messy → clean
```javascript
// ❌ Messy
function displayUser(props) {
  const n = props.user.name;
  const a = props.user.age;
  console.log(n + " is " + a);
}
```

```javascript
// ✅ Clean
function displayUser({ user: { name, age } }) {
  console.log(`${name} is ${age}`);
}
```

# 6) Practice section
### Easy
1.  Destructure `firstName` from `{ firstName: "John", id: 1 }`.
2.  Destructure the first two numbers from `[10, 20, 30]`.

### Medium
1.  Destructure `title` from a `movie` object, but rename it to `movieTitle`.
2.  Destructure `theme` from `settings`, giving it a default value of "dark".

### Hard
1.  Destructure specific properties from a nested object:
    `const data = { results: { user: { id: 99 } } }`. Extract `id` into a variable named `userId`.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy 1
const { firstName } = { firstName: "John", id: 1 };

// Easy 2
const [num1, num2] = [10, 20, 30];

// Medium 1
const { title: movieTitle } = movie;

// Medium 2
const { theme = "dark" } = settings;

// Hard
const { results: { user: { id: userId } } } = data;
```
</details>

# 7) Quick review checklist
- [ ] I use `{}` for Objects and `[]` for Arrays.
- [ ] I always destructure React Props.
- [ ] I use defaults (`=`) to prevent `undefined`.
- [ ] I understand how renaming works (`key: newName`).
