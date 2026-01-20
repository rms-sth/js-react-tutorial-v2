# Tutorial: Objects

## 🧠 Core Explanation & Mental Model
*   **The Concept**: Arrays are for *lists* of things. Objects are for *describing* a single thing in detail.
*   **The Mental Model**: **An Object is like a Physical ID Card.**
    *   💳 **The Card**: The Object variable.
    *   🔑 **The Key**: The field name (e.g., "Name", "DOB", "Eye Color").
    *   📝 **The Value**: The data written next to it ("Alice", "1990", "Blue").

    Arrays use Numbers (`list[0]`). Objects use Words (`person.name`).

## ⚛️ React-Specific Example
React is BUILT on objects.
*   **Props**: When you pass data to a component `<Welcome name="Alice" />`, React wraps it in an object: `props = { name: "Alice" }`.
*   **Style**: In React, inline styles are objects: `style={{ color: "red" }}` (Not a string!).

## ⚠️ 5 Common Pitfalls
1.  **Dot vs Bracket Notation**:
    *   `person.name`: easy, standard.
    *   `person[name]`: ❌ Error! It looks for a variable named `name`.
    *   `person["name"]`: ✅ Works, but usually unncessary unless the key has spaces.
2.  **Accessing Missing Keys**: `person.address` when address doesn't exist gives `undefined`. If you try `person.address.street`, your app crashes ("Cannot read property of undefined").
3.  **Keys are Strings**: You don't write quotes in code (`name: "Bob"`), but historically keys are just strings.
4.  **`const` Objects**:
    *   `const car = { color: "red" }`.
    *   `car.color = "blue"` is ✅ OK! (You painted the car).
    *   `car = { color: "green" }` is ❌ BAD! (You can't swap the car).
5.  **Shallow Copy**: `const x = {a:1}; const y = x;`. If you change `y`, you change `x` too! They point to the *same* ID card.

## 🌟 Best Practices
*   **Destructuring**: The cool kid way to unpack objects.
    *   Instead of `const name = person.name;`, use `const { name } = person;`.
*   **Trailing Commas**: `name: "Bob",` <-- leave that comma there. It makes adding new lines easier later.

### ❌ Bad vs ✅ Good Code
```javascript
// ❌ Bad Code
const p = { n: "Alice", a: 25 }; // Single letters save no time and cause confusion.
console.log(p['n']); // Why brackets? Use dots.
```

```javascript
// ✅ Good Code
const person = { 
    name: "Alice", 
    age: 25, 
}; 
const { name } = person; // Destructuring
console.log(name);
```

## 🏋️‍♀️ Exercises
### Level 1: Easy
Create an object `myself` with `firstName`, `lastName`, and `age`. Log your `firstName`.

### Level 2: Medium
Add a new property `hobby` to your `myself` object *after* you created it. (Hint: Just assign it!).

### Level 3: Hard
Use **Destructuring** to pull `city` out of this object:
```javascript
const location = { city: "New York", country: "USA" };
```

<details>
<summary>👀 Click to see Solutions</summary>

### Level 1 Solution
```javascript
const myself = {
    firstName: "John",
    lastName: "Doe",
    age: 30,
};
console.log(myself.firstName);
```

### Level 2 Solution
```javascript
myself.hobby = "Coding"; // Added!
console.log(myself);
```

### Level 3 Solution
```javascript
const { city } = location;
console.log(city);
```
</details>

## ✅ Final Checklist
- [ ] I use Dot Notation (`obj.key`) usually.
- [ ] I understand `const` objects can still be modified inside.
- [ ] I know how to use Destructuring `{ key } = obj`.
