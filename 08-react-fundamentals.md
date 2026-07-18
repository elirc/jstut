# Part 8 — React Fundamentals

React is a library for building UIs from **components**: functions that take data (props) and return a description of the UI (JSX). When data changes, React re-runs the affected components and efficiently updates the real DOM to match. Everything in React is built on the JS fundamentals from earlier parts — closures, immutability, array methods, and destructuring are doing the work under every hook.

---

## 46. Components & JSX

### Definition

A **component** is a function whose name starts with a capital letter and returns **JSX** — an HTML-like syntax that compiles to JavaScript function calls. JSX is *JavaScript* wearing markup clothing: `{ }` embeds any expression, attributes are camelCased (`className`, `onClick`), and components compose like tags.

### Use case 1: a component is just a function

```jsx
function Badge({ label, count }) {
  return (
    <span className="badge">
      {label}: {count > 99 ? "99+" : count}
    </span>
  );
}

// Used like an element — capital letter tells JSX it's a component:
<Badge label="Inbox" count={142} />
```

**Explanation:** `{count > 99 ? "99+" : count}` is a plain JS ternary evaluated inline — anything in braces is an expression (variables, function calls, `map`s; not statements like `if`). Attributes differ from HTML where HTML clashed with JS keywords: `className` not `class`, `htmlFor` not `for`. Strings pass as `"text"`, everything else as `{expression}`.

### Use case 2: JSX rules — one root, fragments, expressions only

```jsx
function ProfileCard({ user }) {
  const joined = new Date(user.joinedAt).toLocaleDateString();

  return (
    <>                                         {/* fragment: group without extra div */}
      <h2>{user.name}</h2>
      <p>Joined {joined}</p>
      <img src={user.avatarUrl} alt={`${user.name}'s avatar`} />
    </>
  );
}
```

**Explanation:** A component returns **one** root node — a fragment (`<>...</>`) groups siblings without adding a wrapper `<div>` to the real DOM. Logic that doesn't fit an inline expression (like formatting `joined`) goes in plain JS *above* the `return` — a component body is a normal function body. Note JSX auto-escapes embedded values, so `{user.name}` is XSS-safe by default (unlike `innerHTML`, Topic 25).

---

## 47. Props & Composition

### Definition

**Props** are the inputs a parent passes to a child — received as a single object, almost always destructured in the parameter list (Topic 13). Props are **read-only**: a component never modifies its own props; data flows one way, parent → child. The special `children` prop holds whatever was nested between a component's tags, enabling wrapper/layout components.

### Use case 1: configuring children with props

```jsx
function Button({ label, variant = "primary", disabled = false, onClick }) {
  return (
    <button className={`btn btn-${variant}`} disabled={disabled} onClick={onClick}>
      {label}
    </button>
  );
}

<Button label="Save" onClick={handleSave} />
<Button label="Delete" variant="danger" onClick={handleDelete} />
```

**Explanation:** Props are how one component serves many use cases — same `Button`, different data and behavior. Defaults live in the destructuring (`variant = "primary"`). Functions pass as props just like values (first-class functions, Topic 6): that's how children notify parents — the parent hands down a callback, the child calls it.

### Use case 2: `children` — components that wrap

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <div className="card-body">{children}</div>
    </div>
  );
}

<Card title="Stats">
  <p>Active users: 1,204</p>     {/* ← this JSX becomes the children prop */}
  <Badge label="New" count={3} />
</Card>
```

**Explanation:** `Card` doesn't know or care what it wraps — it provides the frame, callers provide the content. This is composition, React's answer to inheritance: build layouts, modals, and panels as generic shells and slot arbitrary content inside. If you're tempted to add props like `bodyText`, `bodyImage`, `bodyTable`... use `children` instead.

---

## 48. State with `useState`

### Definition

**State** is data a component owns that changes over time — and when it changes, React re-renders. `useState(initial)` returns `[currentValue, setterFunction]`. Calling the setter (never mutating the value!) schedules a re-render with the new value. State is *per component instance* and persists across renders.

### Use case 1: the mental model — setter triggers re-render

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```

**Explanation:** The component function *re-runs* on every state change — `count` is a fresh `const` each render holding the current value (a closure over React's stored state, Topic 8). Direct mutation (`count++`) changes a local variable and renders nothing; only the setter tells React something happened. Two `<Counter />`s have independent state.

### Use case 2: objects and arrays — update immutably

```jsx
function TodoList() {
  const [todos, setTodos] = useState([]);
  const [form, setForm] = useState({ title: "", priority: "normal" });

  const addTodo = () =>
    setTodos([...todos, { id: crypto.randomUUID(), ...form, done: false }]);

  const toggle = (id) =>
    setTodos(todos.map(t => (t.id === id ? { ...t, done: !t.done } : t)));

  const remove = (id) => setTodos(todos.filter(t => t.id !== id));

  const updateField = (field, value) => setForm({ ...form, [field]: value });
  // ❌ form.title = value — mutation: React sees the same reference, no re-render
}
```

**Explanation:** React detects change by **reference comparison** (Topic 5) — mutate an array and `oldState === newState`, so React skips the update. Hence the immutable idiom: spread to add, `map` to update one item, `filter` to remove (Topic 12). This is where the JS fundamentals stop being theory: every state update is spread/map/filter.

### Use case 3: functional updates and lazy initialization

```jsx
// ❌ stale closure — both calls read the SAME count, net effect +1:
const doubleUp = () => { setCount(count + 1); setCount(count + 1); };

// ✅ functional update — receives the latest value:
const doubleUpRight = () => { setCount(c => c + 1); setCount(c => c + 1); };

// ✅ lazy init — expensive initializer runs only on the FIRST render:
const [data, setData] = useState(() => JSON.parse(localStorage.getItem("draft") ?? "{}"));
```

**Explanation:** Setters don't change the `count` your closure already captured — updates apply on the *next* render. When the new state depends on the old, pass a function (`c => c + 1`); React calls it with the up-to-date value. The lazy-init form (`useState(() => ...)`) avoids re-running expensive computation on every render — `useState(expensive())` would call it each time even though the result is ignored after the first.

---

## 49. Rendering Lists & Conditional Rendering

### Definition

Lists render by `map`-ping data to JSX, with a stable **`key`** prop on each item so React can track identity across re-renders. Conditional rendering uses ordinary JS — ternaries, `&&`, early returns — because JSX is just expressions.

### Use case 1: lists and why keys matter

```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>                {/* ✅ stable, unique identity */}
          <Todo todo={todo} />
        </li>
      ))}
    </ul>
  );
}
// ❌ key={index} — breaks when the list reorders/inserts/deletes:
// React matches items BY KEY; with index keys, deleting item 0 makes every
// item "become" its neighbor — state (checkboxes, inputs) sticks to the wrong rows.
```

**Explanation:** Keys are how React matches last render's items to this render's when diffing. A database id is the right key; the array index is only acceptable for lists that never reorder or change length. The "checkbox stays checked on the wrong row after delete" bug is almost always an index key.

### Use case 2: the conditional toolkit

```jsx
function Inbox({ user, messages, error }) {
  if (error) return <ErrorBanner error={error} />;      // early return: distinct states
  if (!user) return <LoginPrompt />;

  return (
    <div>
      <h1>Hi {user.name}</h1>
      {user.isAdmin && <AdminPanel />}                   {/* render-if */}
      {messages.length > 0
        ? <MessageList messages={messages} />
        : <p>No messages 🎉</p>}                          {/* either/or */}
    </div>
  );
}
```

**Explanation:** Early returns handle whole-screen states (error, loading, unauthenticated) cleanly. Inline, `cond && <X />` renders X or nothing; ternaries pick between two. One trap: `{messages.length && <List />}` renders a literal `0` when empty (0 is falsy but renderable, Topic 3) — compare explicitly (`length > 0`) or use a ternary.

---

## 50. Events & Forms (Controlled Components)

### Definition

React events use camelCase props (`onClick`, `onChange`, `onSubmit`) receiving a synthetic event object that works like the native one (Topic 25). A **controlled component** is a form input whose value is driven by React state: `value={state}` + `onChange={update state}` — making React the single source of truth for form data.

### Use case 1: a controlled form

```jsx
function SignupForm({ onSignup }) {
  const [email, setEmail] = useState("");
  const [plan, setPlan] = useState("free");

  function handleSubmit(e) {
    e.preventDefault();                          // stop the full-page reload
    if (!email.includes("@")) return;
    onSignup({ email, plan });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}                            // state drives the input…
        onChange={(e) => setEmail(e.target.value)}  // …input updates the state
      />
      <select value={plan} onChange={(e) => setPlan(e.target.value)}>
        <option value="free">Free</option>
        <option value="pro">Pro</option>
      </select>
      <button disabled={!email}>Sign up</button>  {/* UI derives from state */}
    </form>
  );
}
```

**Explanation:** The loop is: keystroke → `onChange` → `setEmail` → re-render → input shows the new value. Because state always holds the current form data, validation, disabling the button, and submitting need no DOM reading — it's all just JS over `email` and `plan`. `e.preventDefault()` on submit is the same necessity as in vanilla JS (Topic 25).

### Use case 2: passing arguments and handler patterns

```jsx
function ItemRow({ item, onDelete, onRename }) {
  return (
    <li>
      {item.name}
      {/* arrow wrapper passes arguments: */}
      <button onClick={() => onDelete(item.id)}>✕</button>

      {/* ❌ onClick={onDelete(item.id)} — CALLS it during render! */}
    </li>
  );
}
```

**Explanation:** Event props need a *function*, not a function call. `onClick={() => onDelete(item.id)}` creates a closure (Topic 8) capturing this row's `item.id`, invoked only on click. The commented mistake runs `onDelete` immediately during rendering — often causing infinite render loops when the handler sets state. This trips up every React beginner exactly once per week for a month.

---

## 51. `useEffect` & Data Fetching

### Definition

`useEffect(fn, deps)` runs *side effects* after render — things outside React's rendering: fetching data, subscriptions, timers, manually touching the DOM. The **dependency array** controls when it re-runs: `[]` = once after mount; `[a, b]` = whenever `a` or `b` changes. The optional **cleanup** function (returned from `fn`) runs before the next effect and on unmount.

### Use case 1: fetching data on mount / on param change

```jsx
function UserProfile({ userId }) {
  const [state, setState] = useState({ status: "loading" });   // Topic 39's pattern!

  useEffect(() => {
    const controller = new AbortController();                  // Topic 24
    setState({ status: "loading" });

    fetch(`/api/users/${userId}`, { signal: controller.signal })
      .then(res => { if (!res.ok) throw new Error(`HTTP ${res.status}`); return res.json(); })
      .then(user => setState({ status: "success", user }))
      .catch(err => {
        if (err.name !== "AbortError") setState({ status: "error", error: err.message });
      });

    return () => controller.abort();          // cleanup: cancel stale request
  }, [userId]);                                // re-run when userId changes

  if (state.status === "loading") return <Spinner />;
  if (state.status === "error") return <p>Error: {state.error}</p>;
  return <h1>{state.user.name}</h1>;
}
```

**Explanation:** The effect runs after mount and again whenever `userId` changes. The cleanup aborts the in-flight request for the *old* user — without it, a slow old response can land after a fast new one and overwrite it (the race condition from Topic 24, now in React form). This loading/success/error shape is the discriminated-union state model from Topic 39. (Production apps usually wrap all this in a library — React Query/SWR — but this is what those libraries do.)

### Use case 2: subscriptions, timers, and the dependency rules

```jsx
function Clock() {
  const [now, setNow] = useState(() => new Date());

  useEffect(() => {
    const id = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(id);            // ← without this: leak + double timers
  }, []);                                      // [] — set up once

  return <time>{now.toLocaleTimeString()}</time>;
}
```

**Explanation:** Anything an effect *starts* (intervals, event listeners, websockets), its cleanup must *stop* — otherwise every remount stacks another timer. Dependency honesty matters: list everything from component scope the effect uses (the lint rule `react-hooks/exhaustive-deps` enforces this — trust it). And not everything is an effect: deriving data from props/state (`const total = items.reduce(...)`) belongs in the component body, not in an effect-plus-state — "you might not need an effect" is the most common React code review comment.

---

## 52. Lifting State Up & One-Way Data Flow

### Definition

When several components need the same data, the state moves **up** to their closest common ancestor; the parent passes the data *down* via props and passes *callbacks* down for children to request changes. Data flows down, events flow up. Deciding **where state lives** is the core React design skill.

### Use case 1: siblings sharing state

```jsx
function SearchPage() {
  const [query, setQuery] = useState("");        // state lives at the common parent

  return (
    <>
      <SearchBox query={query} onQueryChange={setQuery} />
      <ResultsList query={query} />               {/* sibling reads the same state */}
    </>
  );
}

function SearchBox({ query, onQueryChange }) {
  return <input value={query} onChange={(e) => onQueryChange(e.target.value)} />;
}

function ResultsList({ query }) {
  const matches = ALL_ITEMS.filter(i => i.name.toLowerCase().includes(query.toLowerCase()));
  return <ul>{matches.map(m => <li key={m.id}>{m.name}</li>)}</ul>;
}
```

**Explanation:** `SearchBox` doesn't own the query — it *displays* it and *requests changes* via the callback. Because the single source of truth sits in `SearchPage`, both children are always in sync by construction; there's no synchronization code because there's nothing to synchronize. When two components disagree about shared data, the fix is almost always "lift the state to their common parent."

### Use case 2: derive, don't duplicate

```jsx
function Cart({ items }) {
  // ❌ const [total, setTotal] = useState(0); + an effect to keep it in sync
  // ✅ derived during render — can never be stale:
  const total = items.reduce((sum, i) => sum + i.price * i.qty, 0);
  const isEmpty = items.length === 0;

  return isEmpty ? <p>Cart is empty</p> : <p>Total: ${total.toFixed(2)}</p>;
}
```

**Explanation:** State is for what can't be computed; everything computable from existing state/props should be a plain `const` in the render body — recalculated automatically every render, impossible to forget to update. Duplicating derivable data into state (then syncing it with effects) is the most common source of "UI shows stale data" bugs. Minimal state, maximal derivation.

---

## 53. Context — Sharing Data Without Prop Drilling

### Definition

**Context** delivers a value to any depth of the tree without threading it through every intermediate component's props. `createContext` makes one; a `<Provider value={...}>` supplies it; `useContext` reads the nearest provider's value. For app-wide concerns — theme, current user, locale — not a replacement for normal props.

### Use case 1: current user, available everywhere

```jsx
import { createContext, useContext, useState } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const login = async (creds) => setUser(await apiLogin(creds));
  const logout = () => setUser(null);

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {                       // custom hook wraps the context
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside <AuthProvider>");
  return ctx;
}

// Anywhere in the tree, any depth:
function NavBar() {
  const { user, logout } = useAuth();
  return user ? <button onClick={logout}>Log out {user.name}</button> : <LoginLink />;
}
```

**Explanation:** Without context, `user` would pass through every layout component between `App` and `NavBar` — components that don't use it ("prop drilling"). The provider holds the state; `useAuth` reads it from anywhere below. Wrapping `useContext` in a custom hook with a guard is the standard pattern — consumers get a clean API and a clear error if the provider is missing.

### Use case 2: knowing when context is wrong

```jsx
// ⚠️ every value change re-renders ALL consumers:
<AuthContext.Provider value={{ user, login, logout }}>   // new object every render!

// mitigation — stabilize the value:
const value = useMemo(() => ({ user, login, logout }), [user]);
```

**Explanation:** Context is a broadcast: when the provider's `value` changes (and an inline object literal is a *new reference* every render — Topic 5), every consumer re-renders. Fine for rarely-changing data (theme, user); wrong for rapidly-changing data (form text, mouse position). Rule of thumb: props for parent→child, lifting for siblings, context for app-wide and stable, a state library (Zustand/Redux) when updates are frequent and widely consumed.

---

## 54. Custom Hooks

### Definition

A **custom hook** is a function named `use*` that calls other hooks — extracting stateful logic so multiple components can share it. Components share *logic* via hooks the way they share *UI* via components. Each component calling a hook gets its **own independent state** — hooks share code, not data.

### Use case 1: extracting reusable behavior

```jsx
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored !== null ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));    // Topic 15's pattern
  }, [key, value]);

  return [value, setValue];                              // same shape as useState
}

// Any component, one line each:
function Settings() {
  const [theme, setTheme] = useLocalStorage("theme", "dark");
  const [fontSize, setFontSize] = useLocalStorage("fontSize", 14);
  // ...
}
```

**Explanation:** Everything inside is fundamentals you've seen — lazy `useState` init, an effect syncing to storage, JSON round-tripping. The hook packages it behind a `useState`-shaped API; components using it don't know persistence exists. `theme` and `fontSize` are fully independent — two calls, two states.

### Use case 2: taming repeated effect logic

```jsx
function useDebouncedValue(value, delayMs) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(id);          // cancel on every change — debounce!
  }, [value, delayMs]);

  return debounced;
}

function Search() {
  const [text, setText] = useState("");
  const query = useDebouncedValue(text, 300);     // updates 300ms after typing stops

  useEffect(() => {
    if (query) runSearch(query);                  // fires once per pause, not per key
  }, [query]);

  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
```

**Explanation:** This is Topic 8's `debounce`, rebuilt with React primitives: each keystroke re-runs the effect, the cleanup cancels the previous timer, so only the last one survives. The component reads as intent — "the debounced query" — with all timer plumbing hidden. When you notice the same `useState`+`useEffect` choreography in two components, that's the signal to extract a hook.

---

## 55. `useRef`, Memoization & Rendering Behavior

### Definition

Re-renders are React's engine, and three tools manage their cost and edge cases. **`useRef`** holds a mutable value that persists across renders *without* triggering them (and is how you access DOM nodes). **`useMemo`/`useCallback`** cache a computed value / function identity between renders. **`React.memo`** skips re-rendering a child whose props haven't changed. Rule one: don't optimize until something is measurably slow.

### Use case 1: refs — DOM access and render-proof storage

```jsx
function VideoPlayer({ src }) {
  const videoRef = useRef(null);                    // → <video> DOM node

  return (
    <>
      <video ref={videoRef} src={src} />
      <button onClick={() => videoRef.current.play()}>Play</button>
    </>
  );
}

function Stopwatch() {
  const intervalId = useRef(null);                  // mutable box, no re-renders
  const [elapsed, setElapsed] = useState(0);

  const start = () => {
    if (intervalId.current) return;                 // already running
    intervalId.current = setInterval(() => setElapsed(e => e + 1), 1000);
  };
  const stop = () => {
    clearInterval(intervalId.current);
    intervalId.current = null;
  };
  // ...
}
```

**Explanation:** A ref is a box (`{ current: ... }`) React preserves across renders; writing to it causes no re-render — the opposite of state. Two uses: reaching real DOM APIs that React doesn't model (focus, play, scroll, measure), and storing non-visual values like timer ids (state would re-render pointlessly; a plain variable would reset every render — Topic 48's mental model explains why).

### Use case 2: memoization — when identity matters

```jsx
const ProductTable = React.memo(function ProductTable({ products, onSelect }) {
  /* expensive table — skipped if props are unchanged */
});

function Catalog({ products }) {
  const [filter, setFilter] = useState("");

  // cache an expensive computation — recompute only when inputs change:
  const visible = useMemo(
    () => products.filter(p => p.name.includes(filter)).sort(byPrice),
    [products, filter]
  );

  // stable function identity — a new arrow each render would defeat React.memo:
  const handleSelect = useCallback((id) => trackSelection(id), []);

  return <ProductTable products={visible} onSelect={handleSelect} />;
}
```

**Explanation:** `React.memo` compares props **by reference** (Topic 5) — but every render creates *new* arrays from `filter()` and *new* arrow functions, so without `useMemo`/`useCallback` the memo never hits. The three work as a set: memoize the child, stabilize its array/object props with `useMemo`, its function props with `useCallback`. Apply this to measured hot spots (huge lists, expensive charts) — not by default; unmeasured memoization is complexity with no payoff.

---

**Next:** [Part 9 — SQL Fundamentals](09-sql-fundamentals.md)
