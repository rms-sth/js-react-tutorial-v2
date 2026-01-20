# Tutorial: Basic Operators

## 🧠 Core Explanation & Mental Model
*   **The Concept**: Operators are the symbols we use to do math or compare things in code.
*   **The Mental Model**: **Operators are like tools in a toolbox.**
    *   ➕ **The Plus (`+`)**: A glue gun. It sticks numbers together ($5 + 5 = 10$) OR sticks text together ("Hello" + "World" = "HelloWorld").
    *   ➖ **The Minus (`-`)**: Scissors. Cuts numbers down.
    *   ⚖️ **The Equals (`===`)**: A balance scale. It checks "Does the left side weigh the same as the right side?".

## ⚛️ React-Specific Example
You use operators constantly in React to decide **what to show**.
*   **Ternary Operator (`? :`)**: It's like a fork in the road.
    *   `isLoggedIn ? "Show Profile" : "Show Login Button"`
    *   "If logged in, go left. If not, go right."

## ⚠️ 5 Common Pitfalls
1.  **The Double Equals (`==`) Trap**: `==` is lazy. It thinks `"5"` (text) is the same as `5` (number). **Always use triple equals (`===`)**.
2.  **Confusing `+` with Text**: `10 + "10"` equals `"1010"`, not `20`. If you touch text, everything acts like text.
3.  **The Not (`!`) Operator**: `!true` is `false`. Beginners often miss the tiny exclamation mark.
4.  **Math on Strings**: `"Hello" - "o"` does NOT work (Result: `NaN` - Not a Number). You can't subtract letters.
5.  **assignment (`=`) vs comparison (`===`)**: We said this before, but it's the #1 mistake. `if (x = 5)` will break your code. `if (x === 5)` is what you want.

## 🌟 Best Practices
*   **Use Parentheses**: `(a + b) * c` is clearer than `a + b * c`. Help the computer (and yourself) know what happens first.
*   **Shortcuts**: `x = x + 1` is boring. Use `x++` (increment) or `x += 1`.
*   **Template Literals**: Instead of `"Hello " + name + "!"`, use backticks: `` `Hello ${name}!` ``. It's the modern glue gun.

### ❌ Bad vs ✅ Good Code
```javascript
// ❌ Bad Code
if (score == "100") { ... } // Mixing text and numbers with lazy comparison
let message = "Score: " + score + " points"; // Messy glue
```

```javascript
// ✅ Good Code
if (score === 100) { ... } // Strict comparison
let message = `Score: ${score} points`; // Clean backticks
```

## 🏋️‍♀️ Exercises
### Level 1: Easy
Create two variables `price` (10) and `tax` (2). Create a third variable `total` that adds them together.

### Level 2: Medium
What is the result of this?
```javascript
let x = 10;
x += 5;
x++;
```

### Level 3: Hard (Mental Check)
What is the value of `result`?
```javascript
const result = "5" + 5 - 2;
```

<details>
<summary>👀 Click to see Solutions</summary>

### Level 1 Solution
```javascript
const price = 10;
const tax = 2;
const total = price + tax; // 12
```

### Level 2 Solution
**16**
*   `x` starts at 10.
*   `x += 5` makes it 15.
*   `x++` adds 1, making it 16.

### Level 3 Solution
**"53"** (The string "55" minus 2... wait!)
Actually, it's **53**... BUT wait!
Let's look closer: `"5" + 5` = `"55"` (String).
`"55" - 2` = **53** (Number).
JavaScript tries to be helpful and converts the string "55" to a number to do the subtraction.
**Pitfall Alert**: This is confusing! Don't write code like this.
</details>

## ✅ Final Checklist
- [ ] I always use `===` (Triple Equals).
- [ ] I use backticks `` ` ` `` for combining text and variables.
- [ ] I know how to make a counter go up (`x++`).
