# Tutorial: DOM Manipulation (Interactivity)

## 🧠 Core Explanation & Mental Model
*   **The Concept**: HTML is just text. The browser turns that text into a tree of objects called the **DOM** (Document Object Model). JavaScript can reach into that tree and change things.
*   **The Mental Model**: **The Puppet Master.**
    *   🎭 **The Puppet**: The HTML Element (`<h1>`, `<button>`).
    *   🧵 **The Strings**: The DOM API.
    *   👋 **The Master**: JavaScript.
    *   Be careful! If you pull strings too hard, the puppet gets tangled (spaghetti code).

## ⚛️ React-Specific Example
**STOP!** 🛑
In React, you **RARELY** touch the DOM directly.
*   **Vanilla JS**: "Find button. Change text to 'Clicked'." (Imperative).
*   **React**: "Button text is `{status}`. When clicked, change `status` variable." (Declarative).
React is the Puppet Master for you. You just tell React what you want.

*However*, understanding the DOM helps you know what React is doing under the hood.

## ⚠️ 5 Common Pitfalls
1.  **Script Placement**: Putting your `<script>` tag in the `<head>` creates a race. JS runs before the HTML exists! Result: `null` error. Put scripts at the bottom `</body>`.
2.  **`innerHTML` Security**: `element.innerHTML = userInput`. Danger! Users can inject viruses (XSS attacks). Use `innerText` for text.
3.  **Selecting the Wrong Thing**: `querySelector('.btn')` selects only the **First** button. `querySelectorAll` selects **All** of them.
4.  **Events Overwrite**: `btn.onclick = func1`. Later `btn.onclick = func2`. The first one is gone! Use `addEventListener` to have multiple listeners.
5.  **Forgetting `#` and `.`**: 
    *   `querySelector("box")` searches for a TAG `<box>`.
    *   `querySelector(".box")` searches for CLASS `<div class="box">`.

## 🌟 Best Practices
*   **Use `querySelector`**: It's the Swiss Army Knife. It selects anything (ID, Class, Tag).
*   **Cache Elements**: Don't search for the button 100 times. Find it once, save it to a variable (`const btn = ...`), then use the variable.
*   **Event Delegation**: (Advanced) Put one listener on a parent instead of 100 listeners on children.

### ❌ Bad vs ✅ Good Code
```javascript
// ❌ Bad Code (Old School)
const box = document.getElementById("box"); // Okay, but limited
box.innerHTML = "Hello"; // Risky if user input
box.style.color = "red"; // Mixing CSS and JS is messy
```

```javascript
// ✅ Good Code
const box = document.querySelector("#box");
box.innerText = "Hello"; // Safe for text
box.classList.add("active"); // Let CSS handle the styling!
```

## 🏋️‍♀️ Exercises
### Level 1: Easy
Assume there is a `<button id="myBtn">Click Me</button>`. Write code to find it and save it to a variable.

### Level 2: Medium
Add a "Click" listener to that button. When clicked, log "Ouch!" to the console.

### Level 3: Hard
Change the background color of the `document.body` to "pink" when the button is clicked.

<details>
<summary>👀 Click to see Solutions</summary>

### Level 1 Solution
```javascript
const btn = document.querySelector("#myBtn");
```

### Level 2 Solution
```javascript
btn.addEventListener("click", () => {
    console.log("Ouch!");
});
```

### Level 3 Solution
```javascript
btn.addEventListener("click", () => {
    document.body.style.backgroundColor = "pink";
});
```
</details>

## ✅ Final Checklist
- [ ] I know React will do most of this for me later.
- [ ] I use `querySelector` to find puppets.
- [ ] I always use `addEventListener`, not `.onclick`.
