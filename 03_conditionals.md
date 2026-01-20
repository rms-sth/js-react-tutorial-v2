# Tutorial: Conditionals (Making Decisions)

## 🧠 Core Explanation & Mental Model
*   **The Concept**: Code needs to make choices. "If this happens, do that."
*   **The Mental Model**: **The Bouncer at a Club.**
    *   🚪 **The If Statement**: The Bouncer.
    *   📋 **The Condition**: The ID Check (`age >= 18`).
    *   ✅ **The Block**: Inside the club (Code runs if true).
    *   ❌ **The Else**: The sidewalk (Code runs if false).

## ⚛️ React-Specific Example
In React, we use "Conditional Rendering" to show/hide parts of the UI.
*   *Loading Spinner*: **IF** data is loading... show Spinner. **ELSE**... show Data.
*   *User Profile*: **IF** logged in... show Avatar. **ELSE**... show Login Button.

## ⚠️ 5 Common Pitfalls
1.  **The "Always True" If**: `if (name = "Bob")`. You used `=` (Assignment) so it sets the name to Bob and lets him in every time! Use `===`.
2.  **Unreachable Code**: 
    ```javascript
    if (x > 10) { ... }
    else if (x > 5) { ... }
    ```
    If x is 15, only the first block runs. The second one is skipped even though 15 > 5. Order matters!
3.  **Missing Curly Braces**: Always use `{ }`. Without them, only the *very next line* is part of the `if`.
4.  **Complex Logic**: `if (a > 5 && b < 2 || c === "cat" && !d)`. My brain hurts. Break it down into variables.
5.  **Else If Hell**: Naming 10 `else if`s in a row. Use a `switch` statement or an object lookup instead (Advanced, but good to know).

## 🌟 Best Practices
*   **Guard Clauses**: Return early!
    *   *Bad*: `if (user) { ...lots of code... }`
    *   *Good*: `if (!user) return; ...lots of code...` (Kick them out early if they aren't on the list).
*   **Boolean Names**: Name variables like questions: `isLoading`, `hasAccess`, `isValid`.

### ❌ Bad vs ✅ Good Code
```javascript
// ❌ Bad Code
if (x === 10) 
    console.log("Ten"); // Risky without braces
    console.log("Won!"); // This line ALWAYS runs, confusingly.
```

```javascript
// ✅ Good Code
if (x === 10) {
    console.log("Ten");
    console.log("Won!");
}
```

## 🏋️‍♀️ Exercises
### Level 1: Easy
Write an `if/else` statement. If `time` is less than 12, log "Good Morning". Otherwise, log "Good Afternoon".

### Level 2: Medium
Write a "Bouncer" check.
*   If `age` is under 18: Log "Too young".
*   If `age` is 18 to 21: Log "Come in, but no drinking".
*   If `age` is over 21: Log "Come in and party".

### Level 3: Hard
Convert this to a **Ternary Operator** (One line `if/else`):
```javascript
let message;
if (isHappy) {
    message = "😊";
} else {
    message = "😢";
}
```

<details>
<summary>👀 Click to see Solutions</summary>

### Level 1 Solution
```javascript
const time = 10;
if (time < 12) {
    console.log("Good Morning");
} else {
    console.log("Good Afternoon");
}
```

### Level 2 Solution
```javascript
if (age < 18) {
    console.log("Too young");
} else if (age < 21) {
    console.log("Come in, no drinking");
} else {
    console.log("Come in and party");
}
```

### Level 3 Solution
```javascript
const message = isHappy ? "😊" : "😢";
```
</details>

## ✅ Final Checklist
- [ ] I use `{ }` for every if/else block.
- [ ] I check for `===` inside the condition.
- [ ] I know how to ask Yes/No questions to the Bouncer.
