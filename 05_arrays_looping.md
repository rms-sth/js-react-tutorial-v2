# Tutorial: Arrays & Looping

## 🧠 Core Explanation & Mental Model
*   **The Concept**: Sometimes you have a LOT of data. Instead of making 100 variables (`item1`, `item2`...), you make ONE list.
*   **The Mental Model**: **An Array is like an Egg Carton.**
    *   🥚 **The Carton**: The Array variable.
    *   🔢 **The Index**: The slot number (Starts at 0, not 1!).
    *   🥚 **The Element**: The egg inside the slot.

    **Looping** is like a Robot on an assembly line. It goes to slot 0, does a job. Moves to slot 1, does the job. Repeats until the end.

## ⚛️ React-Specific Example
Arrays are EVERYTHING in React.
*   **Lists**: If you have a list of comments, products, or friends, it's an Array.
*   **Rendering**: You will use `array.map()` to turn a list of data (`["Apple", "Banana"]`) into a list of HTML elements (`<div>Apple</div>`, `<div>Banana</div>`).

## ⚠️ 5 Common Pitfalls
1.  **Off-By-One Error**: Trying to get the 10th item from a list of 10 items.
    *   Remember: Slots are 0 to 9. Slot 10 doesn't exist! (Result: `undefined`).
2.  **Modifying `const` Arrays**:
    *   `const list = []`.
    *   `list.push("A")` is ✅ OK! (You modify the *insides*).
    *   `list = ["B"]` is ❌ BAD! (You can't replace the carton).
3.  **The Infinite Loop**: `for (let i = 0; i < 10; i--)`.
    *   You are counting *down* forever. Your browser will freeze and crash. 💥
4.  **Confusing `map` and `forEach`**:
    *   `map`: Returns a NEW array (Use this in React).
    *   `forEach`: Just does work, returns nothing (Use this for logic).
5.  **Empty Arrays**: `array[0]` on an empty list is `undefined`. Always check if logic implies the list *could* be empty.

## 🌟 Best Practices
*   **Plural Naming**: `const user` (One person). `const users` (List). Use plurals for arrays!
*   **Use `.length`**: Don't guess the size. `users.length` tells you the truth.
*   **Prefer `map`/`filter`**: Modern JS prefers these over clunky `for` loops.

### ❌ Bad vs ✅ Good Code
```javascript
// ❌ Bad Code
const u = ["Bob", "Alice"]; // 'u'? Vague.
for (var i = 0; i < 2; i++) { // 'var', magic number '2'
    console.log(u[i]);
}
```

```javascript
// ✅ Good Code
const users = ["Bob", "Alice"]; // Plural name
users.forEach((user) => {       // Clean loop, no numbers needed
    console.log(user);
});
```

## 🏋️‍♀️ Exercises
### Level 1: Easy
Create an array called `shoppingList` with 3 items. Log the **first** item to the console.

### Level 2: Medium
Use a loop (or `forEach`) to log "I need to buy [item]" for every item in your `shoppingList`.

### Level 3: Hard
Create an array of numbers `[1, 2, 3]`. Use `.map()` to create a NEW array where every number is doubled `[2, 4, 6]`.

<details>
<summary>👀 Click to see Solutions</summary>

### Level 1 Solution
```javascript
const shoppingList = ["Milk", "Eggs", "Bread"];
console.log(shoppingList[0]); // 0 is the first slot!
```

### Level 2 Solution
```javascript
shoppingList.forEach((item) => {
    console.log(`I need to buy ${item}`);
});
```

### Level 3 Solution
```javascript
const numbers = [1, 2, 3];
const doubled = numbers.map((num) => num * 2);
console.log(doubled);
```
</details>

## ✅ Final Checklist
- [ ] I remember arrays start at 0.
- [ ] I use plural names (`items`) for arrays.
- [ ] I know `map` transforms a list into a new list.
