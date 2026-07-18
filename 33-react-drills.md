# React Drills — Fundamentals Through Many Small Examples

Each drill: predict what renders / what happens / what's wrong, then check. These assume the JS drills (file 29) are solid — most React bugs are JS bugs wearing a component costume.

---

## A. JSX & Components

**A1.**
```jsx
function Tag() { return <span>tag</span>; }
function App() {
  return <div><Tag /><tag /></div>;
}
```
**What happens:** `<Tag />` renders the component; `<tag />` renders a literal (unknown) HTML element. Capitalization *is* the component signal — a lowercase component silently becomes a DOM tag. Real-world symptom: "my component renders as nothing."

**A2.**
```jsx
const n = 0, s = "", flag = false, u = undefined;
return <div>{n}{s}{flag}{u}</div>;
```
**Renders:** just `0`. Numbers render (including 0!); empty string renders nothing visible; `false`, `undefined`, `null` render nothing. This is why `{items.length && <List/>}` leaks a `0`.

**A3.**
```jsx
return (
  <h1>Title</h1>
  <p>Body</p>
);
```
**Compile error** — adjacent JSX needs one root. Fix with a fragment: `<><h1/><p/></>`. (Fragments add no DOM node.)

**A4.**
```jsx
const user = { name: "<img src=x onerror=alert(1)>" };
return <div>{user.name}</div>;
```
**Renders the text** `<img src=x ...>` — harmlessly escaped. JSX interpolation auto-escapes; XSS requires opting in via `dangerouslySetInnerHTML` (the name is the warning).

**A5.**
```jsx
<button class="btn" onclick={save}>Save</button>
```
**Two bugs:** `class` → `className`, `onclick` → `onClick` (and it wants a function reference, which `save` is — fine). JSX attributes are camelCased JS properties, not HTML.

---

## B. Props

**B1.**
```jsx
function Price({ amount, currency = "USD" }) {
  return <span>{amount} {currency}</span>;
}
<Price amount={5} />
<Price amount="5" />
```
**Both render** (`5 USD`), but the second passes a *string* — `amount + 1` downstream becomes `"51"`. Quotes pass strings; braces pass expressions. `amount={5}` is the number.

**B2.**
```jsx
function Card({ title, children }) {
  return <div className="card"><h3>{title}</h3>{children}</div>;
}
<Card title="Stats"><p>42 users</p></Card>
```
**Renders** the paragraph inside the card — nested JSX arrives as the `children` prop. The composition primitive: the Card owns the frame, the caller owns the content.

**B3.**
```jsx
function Child({ user }) {
  user.name = "Hacked";          // ⚠️
  return <p>{user.name}</p>;
}
```
**Compiles and runs — and is a serious bug.** Props are passed by reference (JS rule); mutating one corrupts the parent's state *without* triggering a render, causing ghost inconsistencies later. Props are read-only by contract; the language can't enforce it, the rules do.

**B4.**
```jsx
<Button onClick={() => del(id)} label="Delete" />
<Button onClick={del(id)} label="Delete" />
```
**The second calls `del(id)` during render** — its return value (likely `undefined`) becomes the handler, and if `del` sets state you've built an infinite render loop. Handlers take a *function*; the arrow defers the call.

---

## C. useState

**C1.**
```jsx
function C() {
  const [n, setN] = useState(0);
  return <button onClick={() => { setN(n + 1); console.log(n); }}>{n}</button>;
}
// Click once. What logs? What renders?
```
**Logs `0`; renders `1`.** The setter doesn't change `n` in *this* closure — it schedules a re-render where a *new* `n` is 1. State is a snapshot per render; the log shows the old snapshot.

**C2.**
```jsx
const bump2 = () => { setN(n + 1); setN(n + 1); };
const bump2ok = () => { setN(v => v + 1); setN(v => v + 1); };
```
**`bump2` adds 1** (both calls computed `n + 1` from the same snapshot); **`bump2ok` adds 2** (each updater receives the latest value). Depends-on-previous → functional form, always.

**C3.**
```jsx
const [items, setItems] = useState([]);
const add = (x) => { items.push(x); setItems(items); };
```
**The list never re-renders.** `push` mutates; `setItems(items)` passes the *same reference*, and React's `Object.is` comparison says "unchanged." Fix: `setItems([...items, x])`. New reference or it didn't happen.

**C4.**
```jsx
const [data] = useState(JSON.parse(localStorage.getItem("big") ?? "{}"));
const [data2] = useState(() => JSON.parse(localStorage.getItem("big") ?? "{}"));
```
**Both "work";** the first re-parses on *every render* and throws the result away (the argument is evaluated to call `useState`); the second parses once (lazy initializer). Expensive init → pass a function.

**C5.**
```jsx
function Counter() { const [n, setN] = useState(0); /* ... */ }
<Counter /> <Counter />
```
**Independent counters.** State belongs to the component *instance* — each mounted `<Counter/>` gets its own. (Same code, separate memory — like two calls to a closure factory.)

---

## D. Lists & Conditionals

**D1.**
```jsx
{todos.map(t => <li>{t.text}</li>)}
```
**Works, with a console warning** — missing `key`. React can't track identity across renders; updates degrade to "re-render everything" and reorder bugs appear. `<li key={t.id}>`.

**D2.**
```jsx
{todos.map((t, i) => <TodoRow key={i} todo={t} />)}
// User deletes the FIRST todo. What happens to row state (e.g., a checked box)?
```
**The checkbox "moves" to the wrong todo.** With index keys, identity = position: after deletion every row inherits its predecessor's key, so React matches old state to new items by position. Stable ids fix it.

**D3.**
```jsx
{user.isAdmin && <AdminPanel />}
{user ? <Profile user={user} /> : <Login />}
{error && <Banner msg={error} />}
```
**All idiomatic.** `&&` = render-or-nothing; ternary = either/or. One caveat from A2: make sure the left of `&&` is a *boolean-ish* that isn't `0` (`count > 0 &&`, not `count &&`).

**D4.**
```jsx
function List({ items }) {
  if (!items) return null;
  if (items.length === 0) return <Empty />;
  return <ul>{items.map(i => <Item key={i.id} {...i} />)}</ul>;
}
```
**Clean.** Early returns for whole-state branches (missing, empty, normal) beat nested ternaries; `return null` renders nothing — a legal, common result.

---

## E. Events & Forms

**E1.**
```jsx
<form onSubmit={(e) => { save(fields); }}>
```
**The page reloads** and `save` may not finish — default form submission navigates. First line of every JS-handled submit: `e.preventDefault()`.

**E2.**
```jsx
const [email, setEmail] = useState("");
<input value={email} />
```
**The input is read-only** (typing does nothing): `value` pins the display to state, and nothing updates state. Controlled inputs are a pair: `value={email}` **and** `onChange={(e) => setEmail(e.target.value)}`.

**E3.**
```jsx
const [form, setForm] = useState({ name: "", email: "" });
const onChange = (e) => setForm({ ...form, [e.target.name]: e.target.value });
<input name="email" value={form.email} onChange={onChange} />
```
**The one-handler form.** `name` on the input + computed property name in the spread = any number of fields, one handler. (All three JS idioms — spread, computed keys, controlled state — in one line.)

**E4.**
```jsx
<select value={plan} onChange={(e) => setPlan(e.target.value)}>
  <option value="free">Free</option>
  <option value="pro">Pro</option>
</select>
<button disabled={!email.includes("@")}>Submit</button>
```
**Selects are controlled the same way** as inputs (no `selected` attribute needed); and derived UI (`disabled`) is computed from state inline — no separate `isValid` state to keep in sync.

---

## F. useEffect

**F1.**
```jsx
useEffect(() => { document.title = `${count} clicks`; });
useEffect(() => { document.title = `${count} clicks`; }, [count]);
useEffect(() => { fetchInitial().then(setData); }, []);
```
**Every render / when count changes / once after mount.** The dependency array is the contract: absent, `[x]`, `[]`. The first is rarely what you want.

**F2.**
```jsx
useEffect(() => {
  const id = setInterval(() => setSec(s => s + 1), 1000);
}, []);
```
**Leak + double-speed in StrictMode.** No cleanup: unmount leaves the interval running (and dev StrictMode mounts twice, stacking two). Return `() => clearInterval(id)`. Whatever an effect starts, its cleanup stops.

**F3.**
```jsx
useEffect(() => {
  fetch(`/api/users/${userId}`).then(r => r.json()).then(setUser);
}, []);
// userId is a prop. What's wrong?
```
**Stale data on prop change** — the effect ran once and never again; switching users shows the old one. Deps must include what the effect *uses*: `[userId]`. (The lint rule exists precisely for this; trust it.)

**F4.**
```jsx
useEffect(() => {
  const ctl = new AbortController();
  fetch(`/api/u/${id}`, { signal: ctl.signal }).then(r => r.json()).then(setUser)
    .catch(e => { if (e.name !== "AbortError") setError(e); });
  return () => ctl.abort();
}, [id]);
```
**The complete fetch effect.** Cleanup aborts the *previous* request when `id` changes — without it, a slow old response can land after the fast new one and overwrite it (the race). Memorize this shape (or use React Query and delete it).

**F5.**
```jsx
const [total, setTotal] = useState(0);
useEffect(() => { setTotal(items.reduce((s, i) => s + i.price, 0)); }, [items]);
```
**Works, but wrong tool** — derived data as state lags a render and can desync. Replace all of it with `const total = items.reduce(...)` in the body. Effects are for *side* effects, not derivations.

---

## G. Lifting State & Context

**G1.**
```jsx
function Parent() {
  const [query, setQuery] = useState("");
  return <><SearchBox value={query} onChange={setQuery} /><Results query={query} /></>;
}
```
**The lifting pattern.** The siblings can't talk; the parent owns the state, hands the value down to both and the setter to one. They agree *by construction* — there is only one `query`.

**G2.**
```jsx
const Ctx = createContext(null);
function App() {
  return <Ctx.Provider value={{ user, logout }}><Page /></Ctx.Provider>;
}
function DeepButton() {
  const { logout } = useContext(Ctx);
  return <button onClick={logout}>Out</button>;
}
```
**Works at any depth** — no prop threading. Two cautions: the inline `{{ user, logout }}` is a new object every render (all consumers re-render — `useMemo` it), and `useContext` reads the *nearest* provider above (none → the `createContext(null)` default; guard for it).

**G3.**
```jsx
// Component A: const [cart, setCart] = useState([]);
// Component B (sibling): const [cart, setCart] = useState([]);
```
**Two carts.** Hooks share *logic*, not *data* — duplicated `useState` in two components is two independent states. Shared data needs lifting (G1), context (G2), or a store.

---

## H. Refs & Memo (light fundamentals)

**H1.**
```jsx
const renders = useRef(0);
renders.current++;
const [n, setN] = useState(0);
```
**`renders.current` counts renders without causing them.** Refs persist across renders (like state) but writing them schedules nothing (unlike state). Use for timer ids, previous values, DOM nodes — anything non-visual.

**H2.**
```jsx
const inputRef = useRef(null);
useEffect(() => { inputRef.current.focus(); }, []);
return <input ref={inputRef} />;
```
**Autofocus on mount.** `ref` on a DOM element fills `.current` with the node; effects run after the DOM exists, so the focus call is safe there (not during render).

**H3.**
```jsx
const Expensive = React.memo(function Expensive({ data, onPick }) { ... });
function Parent() {
  const [n, setN] = useState(0);
  return <><button onClick={() => setN(n+1)}>{n}</button>
           <Expensive data={rows} onPick={(id) => track(id)} /></>;
}
```
**The memo never helps** — `onPick` is a *new function* each render (and if `rows` is computed inline, same problem), so props always "changed." `useCallback(onPick)`/`useMemo(rows)` stabilize identities. The trio works as a set — and only bother once profiling says this child is hot.

---

## Scorecard

Misses in: A/B → reread Topics 46–47 · C → 48 · D → 49 · E → 50 · F → 51 · G → 52–53 · H → 55.
The four to overtrain: **C1/C2** (snapshots + functional updates), **C3** (new reference or nothing), **D2** (index keys), **F4** (the complete fetch effect). They account for most real-world React bugs.
