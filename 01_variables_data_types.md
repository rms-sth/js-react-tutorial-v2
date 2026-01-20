# Tutorial: Variables & Data Types

## 🧠 Core Explanation & Mental Model
*   **The Concept**: Imagine your computer's memory is a giant, empty warehouse. To keep track of things, we use **Variables**.
*   **The Mental Model**: **Variables are like labeled storage boxes.**
    *   📦 **The Box**: This is the variable itself.
    *   🏷️ **The Label**: This is the **name** you give it (so you can find it later).
    *   🍕 **The Content**: This is the **data** (value) you put inside.

    *Example*: You take a box, label it `lunch`, and put a `Pizza` inside. Later, you tell the computer "Give me `lunch`", and it hands you the `Pizza`.

## ⚛️ React-Specific Example
In standard JavaScript, you just move boxes around.
In **React**, some boxes are special. They are connected to the screen!

*   **Normal Variable**: You change the contents, but the screen stays the same.
*   **React State**: When you change what's in *this* box, React automatically repaints the screen to show the new data. Use these for things like "Score" or "User Name".

## ⚠️ 5 Common Pitfalls
1.  **Using `var`**: This is an old, rusty box type from the 90s. It leaks. **Never use it.** Use `let` or `const`.
2.  **The Equals Sign (`=`)**: In math, `=` means "is equal to". In coding, it means **"Put this inside that"**.
    *   `x = 5` means "Put 5 inside the box named x".
3.  **Vague Labels**: Naming a box `x` or `data` is like labeling a kitchen box "Stuff". You'll never find your plates! Name it `userAge` or `groceryList`.
4.  **Misunderstanding `const`**: `const` stands for **Constant**. It means "You cannot throw this box away and get a new one". You must keep this specific box forever.
5.  **Forgetting Quotes**:
    *   `let name = "Alex"` → "Alex" is text (Success!).
    *   `let name = Alex` → Computer panics: "Who is Alex? Is that another variable? I can't find it!"

## 🌟 Best Practices
*   **Default to `const`**: Start every variable with `const`. Only change it to `let` if you *know* you need to overwrite it later.
*   **CamelCase**: Write multi-word names like `myFavoriteColor`. Start lowercase, then CapitalizeEachNewWord.
*   **Be Descriptive**: Code is read by humans more than computers. Be clear!

### ❌ Bad vs ✅ Good Code
```javascript
// ❌ Bad Code
var n = "John";      // 'var' is old, 'n' is a mystery label.
let color = 'red';   // You never change this, so why use 'let'?

// ❌ Confusing Code
let pizza = 10;      // Is this 10 pizzas? Or price $10? confusing!
```

```javascript
// ✅ Good Code
const firstName = "John";  // Clear label, using const (won't change)
let currentScore = 0;      // Clear label, using let (will change)

const pizzaPrice = 10;     // Much clearer!
```

## 🏋️‍♀️ Exercises

### Level 1: Easy
Write a line of code to create a **constant** variable named `myPet` and put the name of your pet (or a dream pet) inside it.

### Level 2: Medium
Look at this code. What will happen?
```javascript
const money = 100;
money = 90;
```

### Level 3: Hard (Mental Check)
Why is `const x;` illegal? (Hint: Think about the box analogy with `const`).

<details>
<summary>👀 Click to see Solutions</summary>

### Level 1 Solution
```javascript
const myPet = "Fluffy"; // Don't forget the quotes!
```

### Level 2 Solution
**Error!** You used `const` for `money`, which means "This box cannot be replaced/reassigned". But then you tried to replace 100 with 90. You should have used `let`.

### Level 3 Solution
Because `const` locks the box **immediately**. You can't create a locked box with nothing inside it because you can never open it again to put something in! You must fill it right away: `const x = 5;`
</details>

## ✅ Final Checklist
- [ ] I will treat `=` as "putting things in a box", not "equals".
- [ ] I will use `const` by default.
- [ ] I clearly labeled (named) my variables.
