# 1) What you’re learning
**Topic**: Routing (React Router)

**Why it matters in React**:
*   React is a SPA (Single Page Application). You have one `index.html`.
*   Real apps have URLs (`/home`, `/login`, `/user/1`).
*   **React Router** fakes navigation. It reads the browser URL and conditionally renders the correct component without refreshing the page.

# 2) JavaScript fundamentals behind it
It uses the browser's **History API** (`window.history.pushState`).
It prevents the default browser behavior (requesting a new page from the server) and handles it entirely in JS memory.

# 3) React usage
Library: `react-router-dom`.
Components:
1.  `BrowserRouter`: Wraps the app.
2.  `Routes` / `Route`: Defines the mapping (URL -> Component).
3.  `Link`: Replaces `<a href>`.

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      {/* Navigation (Always visible) */}
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link>
      </nav>

      {/* The Dynamic Part */}
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:id" element={<Profile />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

# 4) Common pitfalls (minimum 5)
1.  **Using `<a>` tags**:
    *   *Bad Code*: `<a href="/about">About</a>`
    *   *Result*: Full page refresh! App reloads from scratch.
    *   *Fix*: Use `<Link to="/about">`.

2.  **Wrong Order (Old version)**:
    *   *Reference*: In v5, order mattered. In v6+, React Router is smart and finds the best match automatically.
    *   *Note*: `<Route path="/users/new">` works fine alongside `<Route path="/users/:id">`.

3.  **Missing `BrowserRouter`**:
    *   *Error*: "Generic Error: useRoutes() may be used only in the context of a <Router>."
    *   *Fix*: Wrap `<App />` in `<BrowserRouter>` in `main.jsx`.

4.  **Navigating in Logic**:
    *   *Attempt*: `window.location.href = "/home"` (Full refresh).
    *   *Fix*: Use the hook: `const navigate = useNavigate(); navigate('/home');`

5.  **Clean URLs**:
    *   *Pitfall*: Server gives 404 when you refresh `/about`.
    *   *Why*: The server looks for a file named `about.html`. It doesn't exist!
    *   *Fix*: Configure your request (Vite/Netlify/Vercel) to Rewrite all requests to `index.html`.

# 5) Good ways of writing (best practices)
*   **Rules of thumb**:
    1.  Use `<Link>` for internal links, `<a>` for external (Google.com).
    2.  Use Dynamic Parameters (`:id`) for things like User Profiles.
    3.  Use "Layout Routes" (Nested Routes) to share headers/sidebars.

### Refactor demo: messy → clean
```jsx
// ❌ Messy (Manual Conditionals)
const path = window.location.pathname;
if (path === '/') return <Home />;
if (path === '/about') return <About />;
```

```jsx
// ✅ Clean (Declarative Router)
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
</Routes>
```

# 6) Practice section
### Easy
1.  Set up 2 pages: Home, Contact. Add Links to switch between them.
2.  Add a "Not Found" route that matches everything else (`*`).

### Medium
1.  **Dynamic ID**: Create a route `/product/:id`.
    *   Inside the Product component, use `useParams()` to grab the ID and display it.
2.  **Navigate Hook**: Create a "Login" button. When clicked, wait 1 second (mock api), then redirect user to `/dashboard` using `useNavigate`.

### Hard
1.  **Nested Layouts**:
    *   `/admin` -> Shows Admin Dashboard.
    *   `/admin/users` -> Shows User List inside the Dashboard.
    *   Use `<Outlet />` to render the child content inside the parent Admin layout.

<details>
<summary>👀 Click to see Solutions</summary>

### Solutions
```jsx
// Easy 1
<Routes>
  <Route path="/" element={<Home/>} />
  <Route path="/contact" element={<Contact/>} />
</Routes>

// Medium 1
import { useParams } from 'react-router-dom';
function Product() {
  const { id } = useParams();
  return <h1>Product ID: {id}</h1>;
}

// Medium 2
import { useNavigate } from 'react-router-dom';
function Login() {
  const navigate = useNavigate();
  const handle = () => {
    setTimeout(() => navigate('/dashboard'), 1000);
  };
  return <button onClick={handle}>Log In</button>;
}

// Hard (Outlet)
function AdminLayout() {
  return (
    <div>
      <h1>Admin Sidebar</h1>
      <Outlet /> {/* Child route renders here */}
    </div>
  );
}
// Route config:
<Route path="/admin" element={<AdminLayout/>}>
  <Route path="users" element={<UserList/>} />
</Route>
```
</details>

# 7) Quick review checklist
- [ ] I used `<Link>` instead of `<a>`.
- [ ] I used `useNavigate` for programmatic navigation.
- [ ] I used `useParams` to read URL data (`:id`).
- [ ] I wrapped my app in `<BrowserRouter>`.
