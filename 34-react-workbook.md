# React Workbook — Build the Fundamentals

Six exercises with hint ladders, full solutions, and explanations. Build them in a Vite sandbox (`npm create vite@latest`) — typing them out is the exercise.

---

## Exercise 1 — Counter With Rules (useState, events, derived UI)

**Task:** A counter with +/− buttons and rules: never below 0, max 10, the + button disables at max, and a message shows "Limit reached" at 10. No extra state beyond the count.

<details><summary>Hints</summary>

1. One `useState(0)` — everything else derives.
2. Clamp inside functional updates: `setN(n => Math.min(10, n + 1))`.
3. `disabled={...}` and the message are computed inline from `n`.
</details>

**Solution:**

```jsx
function Counter() {
  const [n, setN] = useState(0);
  const atMax = n >= 10;                       // derived, not state

  return (
    <div>
      <button onClick={() => setN(v => Math.max(0, v - 1))} disabled={n === 0}>−</button>
      <span>{n}</span>
      <button onClick={() => setN(v => Math.min(10, v + 1))} disabled={atMax}>+</button>
      {atMax && <p>Limit reached</p>}
    </div>
  );
}
```

**Why it works:** one piece of real state; `atMax`, the disabled flags, and the message are all *derived* in the render body — they can never desync because they're recomputed from `n` every render. The functional updates (`v => ...`) make the clamps correct even under rapid clicks. If you reached for `const [atMax, setAtMax] = useState(false)`, that's the derive-don't-duplicate lesson: delete it.

---

## Exercise 2 — Controlled Signup Form (forms, validation, one handler)

**Task:** A form with name, email, and plan (select: free/pro). Submit is disabled until name is non-empty and email contains "@". On submit, prevent the reload and log the values. One `onChange` handler for all fields.

<details><summary>Hints</summary>

1. State: one object `{ name: "", email: "", plan: "free" }`.
2. Give each input a `name` attribute; the handler spreads with a computed key.
3. Validity is a derived `const`, used by `disabled`.
</details>

**Solution:**

```jsx
function Signup() {
  const [form, setForm] = useState({ name: "", email: "", plan: "free" });

  const onChange = (e) =>
    setForm(f => ({ ...f, [e.target.name]: e.target.value }));

  const isValid = form.name.trim() !== "" && form.email.includes("@");

  function onSubmit(e) {
    e.preventDefault();
    console.log("submitting", form);
  }

  return (
    <form onSubmit={onSubmit}>
      <input name="name" value={form.name} onChange={onChange} placeholder="Name" />
      <input name="email" value={form.email} onChange={onChange} placeholder="Email" />
      <select name="plan" value={form.plan} onChange={onChange}>
        <option value="free">Free</option>
        <option value="pro">Pro</option>
      </select>
      <button disabled={!isValid}>Sign up</button>
    </form>
  );
}
```

**Why it works:** every field is controlled (`value` from state, `onChange` into state), so the form's truth lives in one object — validation and the disabled button are plain JS over it. The single handler is three JS fundamentals stacked: functional update, spread, computed property name (`[e.target.name]`). `e.preventDefault()` stops the full-page reload that native forms perform.

**Extension:** add per-field error messages that appear only after a field is *touched* (a second state object `{ name: false, email: false }` set in `onBlur`).

---

## Exercise 3 — Todo List Done Right (lists, keys, immutable updates)

**Task:** Add todos via the form; each row has a checkbox (toggle done), a delete button, and done items render struck-through. A footer shows "3 left". No mutation anywhere; real keys.

<details><summary>Hints</summary>

1. Shape: `{ id, text, done }`; `crypto.randomUUID()` for ids.
2. Toggle = `map` + conditional spread; delete = `filter`.
3. "Left" count is derived: `todos.filter(t => !t.done).length`.
</details>

**Solution:**

```jsx
function Todos() {
  const [todos, setTodos] = useState([]);
  const [text, setText] = useState("");

  const add = (e) => {
    e.preventDefault();
    if (!text.trim()) return;
    setTodos(ts => [...ts, { id: crypto.randomUUID(), text: text.trim(), done: false }]);
    setText("");
  };
  const toggle = (id) =>
    setTodos(ts => ts.map(t => (t.id === id ? { ...t, done: !t.done } : t)));
  const remove = (id) =>
    setTodos(ts => ts.filter(t => t.id !== id));

  const left = todos.filter(t => !t.done).length;

  return (
    <>
      <form onSubmit={add}>
        <input value={text} onChange={(e) => setText(e.target.value)} />
        <button>Add</button>
      </form>
      <ul>
        {todos.map(t => (
          <li key={t.id} style={{ textDecoration: t.done ? "line-through" : "none" }}>
            <input type="checkbox" checked={t.done} onChange={() => toggle(t.id)} />
            {t.text}
            <button onClick={() => remove(t.id)}>✕</button>
          </li>
        ))}
      </ul>
      <footer>{left} left</footer>
    </>
  );
}
```

**Why it works:** this is the JS workbook's cart exercise wearing JSX — add/toggle/remove are spread/map/filter, producing new references so React sees every change. `key={t.id}` keeps row identity stable through deletes (an index key here would migrate the strikethrough/checkbox to the wrong row — try it and watch). The handlers close over each row's `id` via arrow wrappers, and the footer count derives instead of being tracked.

---

## Exercise 4 — Fetch a User Profile (useEffect, async states, cancellation)

**Task:** `<Profile userId={...}/>` fetches `https://jsonplaceholder.typicode.com/users/{id}` and renders loading / error / data states. Changing `userId` refetches; stale responses must never overwrite fresh ones. Add buttons to switch between users 1–3.

<details><summary>Hints</summary>

1. State: one discriminated object `{ status: "loading" | "error" | "success", ... }`.
2. The effect depends on `[userId]`; cleanup aborts the old request.
3. Ignore `AbortError` in the catch.
</details>

**Solution:**

```jsx
function Profile({ userId }) {
  const [state, setState] = useState({ status: "loading" });

  useEffect(() => {
    const ctl = new AbortController();
    setState({ status: "loading" });

    fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, { signal: ctl.signal })
      .then(r => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json(); })
      .then(user => setState({ status: "success", user }))
      .catch(err => {
        if (err.name !== "AbortError") setState({ status: "error", message: err.message });
      });

    return () => ctl.abort();          // cancels the OLD request on id change/unmount
  }, [userId]);

  if (state.status === "loading") return <p>Loading…</p>;
  if (state.status === "error") return <p>Error: {state.message}</p>;
  return <h2>{state.user.name} — {state.user.email}</h2>;
}

function App() {
  const [id, setId] = useState(1);
  return (
    <>
      {[1, 2, 3].map(n => <button key={n} onClick={() => setId(n)}>{n}</button>)}
      <Profile userId={id} />
    </>
  );
}
```

**Why it works:** the single state object makes impossible combinations (data *and* error) unrepresentable — render is a clean three-way branch. The effect re-runs when `userId` changes, and its cleanup aborts the in-flight request for the *previous* user; click 1→2 quickly and the slow response for 1 can't clobber 2 (the race every hand-rolled fetch eventually loses). This is also the exact boilerplate React Query deletes — build it once so the library isn't magic.

---

## Exercise 5 — Lift the State (siblings, one-way data flow)

**Task:** A filterable product list: `<SearchBox/>` (input) and `<ProductList/>` (filtered results) as *siblings*. Typing filters the list, case-insensitive. Then add a `<ResultCount/>` sibling without restructuring.

<details><summary>Hints</summary>

1. Neither sibling owns the query — their common parent does.
2. SearchBox gets `value` + `onChange`; the others get what they need.
3. The filtered array is derived in the parent — compute once, pass down.
</details>

**Solution:**

```jsx
const PRODUCTS = [
  { id: 1, name: "Laptop" }, { id: 2, name: "Lamp" }, { id: 3, name: "Mouse" },
];

function SearchBox({ value, onChange }) {
  return <input value={value} onChange={(e) => onChange(e.target.value)} placeholder="Search…" />;
}
function ProductList({ products }) {
  return <ul>{products.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
function ResultCount({ count }) {
  return <p>{count} result{count === 1 ? "" : "s"}</p>;
}

function CatalogPage() {
  const [query, setQuery] = useState("");

  const visible = PRODUCTS.filter(p =>
    p.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <>
      <SearchBox value={query} onChange={setQuery} />
      <ResultCount count={visible.length} />
      <ProductList products={visible} />
    </>
  );
}
```

**Why it works:** the query lives at the *lowest common parent*; data flows down (props), changes flow up (the `onChange` callback). Adding `<ResultCount/>` cost two lines because the derived `visible` array already existed in the right place — that's the payoff of lifting: new consumers plug into the single source of truth. Notice the children are dumb and reusable; only the parent knows the page's story.

---

## Exercise 6 — Extract a Custom Hook (`useLocalStorage`)

**Task:** Exercise 3's todos vanish on refresh. Build `useLocalStorage(key, initial)` with the same API as `useState`, persist the todos with it, then reuse it for a dark-mode toggle — proving the hook shares *logic*, not *data*.

<details><summary>Hints</summary>

1. Lazy initializer: read+parse localStorage once.
2. An effect with `[key, value]` deps writes back on change.
3. Return `[value, setValue]` — drop-in for useState.
</details>

**Solution:**

```jsx
function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    try {
      const stored = localStorage.getItem(key);
      return stored !== null ? JSON.parse(stored) : initial;
    } catch {
      return initial;                          // corrupt JSON → fall back
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Swap one line in Exercise 3:
const [todos, setTodos] = useLocalStorage("todos", []);

// Reuse — completely independent state:
function ThemeToggle() {
  const [dark, setDark] = useLocalStorage("dark", false);
  return <button onClick={() => setDark(d => !d)}>{dark ? "🌙" : "☀️"}</button>;
}
```

**Why it works:** everything inside is fundamentals you've already drilled — lazy `useState` init (parse once, not every render), an effect syncing state outward (a true side effect, so an effect is *correct* here), JSON round-tripping with a try/catch at the boundary. Because the hook returns the `[value, setter]` pair, swapping it into Exercise 3 is one line. The todos and the theme are separate states — each call to the hook gets its own `useState` under the hood. When you see the same state+effect choreography twice, this extraction is the move.

**Extension:** sync across tabs — add a second effect listening for the `storage` window event and updating local state (remember the cleanup).

---

## What to do next

- Rebuild Exercises 3 and 4 from memory in a few days — list updates and the fetch effect are the two muscle-memory patterns.
- Combine everything: persist Exercise 5's query with `useLocalStorage`, fetch the products like Exercise 4, and you have a real mini-app touching every fundamental.
