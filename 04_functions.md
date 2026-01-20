# Tutorial: Functions (The Workers)

## 🧠 Core Explanation & Mental Model
*   **The Concept**: A block of code you can save and run whenever you want.
*   **The Mental Model**: **A Function is like a Robot / Toaster.**
    *   🤖 **The Robot**: It sits in the corner doing nothing until you call it.
    *   🔘 **The Call**: You press the button (`myFunction()`) to wake it up.
    *   🍞 **The Arguments (Inputs)**: You put bread in.
    *   🥯 **The Return (Output)**: It pops toast out.

## ⚛️ React-Specific Example
In React, **Components ARE Functions**.
*   Input: `Props` (Settings).
*   Output: `JSX` (The UI you see).

`function WelcomeButton(props) { return <button>Hello</button>; }`
This is literally just a function that spits out HTML!

## ⚠️ 5 Common Pitfalls
1.  **Forgetting Parentheses**:
    *   `runRobot` → You are looking at the robot.
    *   `runRobot()` → You are **pressing the start button**.
2.  **Missing `return`**: If your robot makes a sandwich but doesn't hand it to you (return it), the sandwich disappears into the void. The result is `undefined`.
3.  **Global Variables**: Don't reach outside the robot to grab things. Pass them in as arguments. Robots shouldn't steal from the kitchen; give them ingredients!
4.  **Shadowing**: Naming an input `x` when you already have a global `x`. The robot gets confused. Keep names unique.
5.  **Too strict**: Making a robot that ONLY toasts bagels. Make it toast *anything* (accept arguments).

## 🌟 Best Practices
*   **Verb-Noun Names**: `calculateTotal`, `fetchUser`, `showModal`. Functions DO things.
*   **One Job**: A toaster shouldn't also wash dishes. If your function is 50 lines long, break it into two robots.
*   **Arrow Functions**: The modern shorthand.
    *   `const add = (a, b) => a + b;` (Sleek robot).

### ❌ Bad vs ✅ Good Code
```javascript
// ❌ Bad Code
function doIt(n) { // "doIt" tells me nothing
    console.log(n * 2); // It doesn't give me the value back (no return)
}
```

```javascript
// ✅ Good Code
function doubleNumber(number) {
    return number * 2; // Hands the result back
}
```

## 🏋️‍♀️ Exercises
### Level 1: Easy
Write a function named `sayHello` that takes a `name` and returns "Hello [name]!".

### Level 2: Medium
Write a function `calculateArea` that takes `width` and `height`, and returns the area (width * height).

### Level 3: Hard
Convert this to an **Arrow Function**:
```javascript
function subtract(a, b) {
    return a - b;
}
```

<details>
<summary>👀 Click to see Solutions</summary>

### Level 1 Solution
```javascript
function sayHello(name) {
    return `Hello ${name}!`;
}
```

### Level 2 Solution
```javascript
function calculateArea(width, height) {
    return width * height;
}
```

### Level 3 Solution
```javascript
const subtract = (a, b) => a - b;
```
</details>

## ✅ Final Checklist
- [ ] I know that `()` turns the robot ON.
- [ ] I checked if my function needs a `return` statement.
- [ ] I named my function with a Verb (Action word).
