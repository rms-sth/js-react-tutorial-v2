# 1) What you’re learning
**Topic**: Modules (`import` / `export`)

**Why it matters in React**:
*   React apps are built by **splitting** code into many small files (Components, Utils, Styles).
*   ES Modules are the glue that connects these files.
*   You need to know when to use `{ curly }` braces and when not to.

# 2) JavaScript fundamentals behind it
Before 2015, JS files were hard to connect. Now we have two main keywords:

1.  **Export**: "I want this function/variable to be available outside this file."
2.  **Import**: "I want to use that function/variable from another file."

There are two styles:
*   **Named Export**: You export specific names. You must import the exact same name.
*   **Default Export**: You export ONE main thing. You can import it with ANY name.

```javascript
// constants.js
export const API_KEY = "123";      // Named Export
export const MAX_USERS = 50;       // Named Export
export default function log() {}   // Default Export (only 1 per file)

// main.js
import log, { API_KEY } from './constants.js';
```

# 3) React usage
React Components usually use **Default Export**, while helper functions use **Named Exports**.

```jsx
// Button.jsx (The Component)
const Button = () => <button>Click</button>;
export default Button; // The main thing

// utils.js (The Helpers)
export const formatDate = (date) => { ... };
export const calculateTax = (price) => { ... };

// UserProfile.jsx (The Consumer)
import Button from './Button';              // Default (No curlies)
import { formatDate } from './utils';       // Named (Curlies needed)
```

# 4) Common pitfalls (minimum 5)
1.  **Curly Brace Confusion**:
    *   *Bad Code*: `import Button from './utils'` (When Button is a Named export).
    *   *Result*: `Button` is undefined.
    *   *Fix*: Named exports need curlies `import { Button } from ...`. Default exports do not.

2.  **Wrong File Extension**:
    *   *Code*: `import Button from './Button'` (in Vite)
    *   *Pitfall*: Sometimes you need `.jsx` or `.ts` extensions depending on your build tool. (Vite usually handles it, but native browsers don't).

3.  **Typo in Path**:
    *   *Code*: `import X from './compnents/X'`
    *   *Result*: "Module not found".
    *   *Fix*: Check your spelling and folder structure.

4.  **Circular Dependencies**:
    *   *Pitfall*: File A imports B. File B imports A.
    *   *Result*: One of them becomes `undefined` mysteriously.
    *   *Fix*: Extract the shared logic to a third file C, and have both import C.

5.  **Mixed Exports**:
    *   *Code*: `export default const x = 1`
    *   *Error*: Syntax Error. You can't `export default const`.
    *   *Fix*: `const x = 1; export default x;`

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  One component per file = `export default`.
    2.  Library of functions (utils) = `export const ...` (Named).
    3.  Keep imports organized (React imports first, then libraries, then local files).

### Refactor demo: messy → clean
```javascript
// ❌ Messy
// tools.js
function a() {}
function b() {}
export default { a, b }; // Exporting an object? Hard to tree-shake.
```

```javascript
// ✅ Clean
// tools.js
export function a() {}
export function b() {}
// Now I can import { a } and ignore b.
```

# 6) Practice section
### Easy
1.  Create a file `math.js` that exports `add` and `subtract`. Import them in `main.js`.
2.  Create a file `User.js` that default exports a user object. Import it as `SuperUser`.

### Medium
1.  Create a file `config.js` with both a default export (the app name) and named exports (API keys). Import all of them in another file.
2.  Try to import a named export *without* curly braces and see the error.

### Hard
1.  Use `import * as Utils` to import EVERYTHING from `utils.js` as a single object.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```javascript
// Easy 1
// math.js
export const add = (a,b) => a+b;
export const sub = (a,b) => a-b;
// main.js
import { add, sub } from './math.js';

// Easy 2
// User.js
const user = { name: "Bob" };
export default user;
// main.js
import SuperUser from './User.js'; // Renamed freely!

// Medium 1
// config.js
export const API = "123";
const APP_NAME = "MyApp";
export default APP_NAME;
// main.js
import Name, { API } from './config.js';

// Hard
import * as Utils from './utils.js';
Utils.formatDate();
```
</details>

# 7) Quick review checklist
- [ ] I check if I need `{ }` (Named) or not (Default).
- [ ] I use Default Export for single Components.
- [ ] I use Named Export for utility libraries.
- [ ] I check my relative paths (`./` vs `../`).
