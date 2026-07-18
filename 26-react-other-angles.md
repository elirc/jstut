# React — The Same Material, Other Angles

Everything from Parts 8 and 17, re-taught as a story, analogies, diagrams, flashcards, cheat sheets, and quizzes. Same room, different doors.

---

## 1. The Story

Think of a React app as a **theater production**. Your components are not actors — they're the **script**. The script is a pure description: given the current state of the story, here's what the stage should look like. React is the **stage crew**: it reads your script, compares the described stage to the actual stage (the DOM), and moves only the props that changed.

The deal you sign with React: **you never touch the stage directly**. You change the *story* (state), and the crew updates the stage. This is the inversion that makes everything else make sense.

A **component** is a scene-description function: data in (props), JSX out. **Props** are lines handed down from the parent scene — read-only; an actor doesn't rewrite the lines they were handed. When a scene needs memory of its own — a counter, a form draft — that's **state** (`useState`). And here's the trick that confuses everyone for a week: when state changes, **the function runs again, top to bottom**. Every render is a fresh performance; your `const`s are recreated; the only things that persist are what React stores between performances (state, refs). That's why `count` is just a closure snapshot — and why two quick `setCount(count + 1)` calls add 1, not 2 (both read the same snapshot; fix: `setCount(c => c + 1)`).

The crew detects change *by reference* (the claim-ticket rule from the JS file). Mutate an array and the ticket number is unchanged — the crew shrugs, nothing re-renders. So every update makes a *new* ticket: spread, `map`, `filter`. State lists need **keys** — name tags so the crew can match last performance's actors to this one's; index keys are name tags that say "whoever is third in line," which falls apart when the line reorders.

Where should memory live? **As low as possible, lifted as high as necessary.** Two sibling scenes sharing data → the memory moves up to their common parent, which hands it down (props) along with a "request a change" callback. Data flows down, events flow up — one direction only, so there's nothing to synchronize. And anything you can *compute* from existing state — totals, filtered lists — should be a plain `const` in the render body, never duplicated into its own state (stale-copy bugs live there).

Some things aren't descriptions of the stage at all: fetching data, timers, subscriptions, touching real DOM APIs. Those are **side effects**, and they go in `useEffect` — "after the curtain rises, do this; and here's how to undo it" (the cleanup). The dependency array is the contract for *when* it re-runs. Every effect that starts something must return a cleanup that stops it; that's the difference between a clock and a memory leak.

When the prop-passing gets absurd — the user object threaded through six layout scenes that never read it — **Context** is the theater's PA system: a provider broadcasts; any descendant tunes in with `useContext`. Use it for slow-changing, app-wide things (theme, current user); it's a broadcast, so every listener re-renders on every change.

When state transitions get rule-heavy — forms with interdependent fields, multi-step flows — graduate from scattered `useState`s to **`useReducer`**: one pure function that is the single rulebook of legal transitions, fed by dispatched actions (tagged like discriminated unions, because they are). And when the same `useState`+`useEffect` choreography appears in two components, extract it into a **custom hook** — components share *logic* through hooks the way they share *UI* through components. Each caller gets its own copy of the state; hooks share recipes, not pots.

Server data is a different beast: it's not your state, it's a **cache of someone else's truth**. React Query manages that cache by key — deduping requests, serving stale-while-revalidating, refetching after mutations — which deletes the AbortController/race-guard boilerplate you'd otherwise hand-roll. Errors in render need **error boundaries** (sandbags around independent regions so one failed widget doesn't sink the page); modals need **portals** (rendered elsewhere in the DOM, still in the React family); performance work follows one law — **measure first** (Profiler), then ship less (code splitting), render less (virtualization), re-render less (memo + stable references, in that order). And tests should watch the play like an audience member (Testing Library: roles, names, visible outcomes), never read the script's margin notes (internals).

---

## 2. One Analogy Per Concept

| Concept | Analogy |
|---|---|
| Component | A scene-description function: state in, stage description out |
| JSX | Stage directions that look like HTML but are JavaScript in costume |
| Props | Lines handed down by the parent — read-only |
| `children` | A picture frame: the frame doesn't know what photo it holds |
| State | The scene's own memory between performances |
| Re-render | A fresh performance of the function, top to bottom |
| `setState` setter | A note to the stage crew: "story changed — re-perform" |
| Mutating state | Repainting a prop backstage and being surprised nobody noticed (same ticket number) |
| Stale closure | An actor reading from last performance's script snapshot |
| Functional update `c => c+1` | "Whatever the latest count is, add one" — a note, not a number |
| Keys | Name tags so the crew matches actors across performances |
| Index keys | Name tags that say "3rd in line" — chaos when the line reorders |
| Conditional render | Stage directions with ordinary if/else — because they're just JS |
| Controlled input | A puppet: the state holds the strings; the input shows only what state says |
| `useEffect` | "After the curtain rises, do X — and here's how to undo X" |
| Dependency array | The effect's re-run contract: "redo this when these change" |
| Cleanup function | The teardown crew — forget it and timers/listeners pile up |
| Lifting state up | Moving the shared whiteboard to the office both teams can see |
| Derived state | Math done live on the whiteboard — never copied to a second board that goes stale |
| Context | The PA system — broadcast to any depth, every listener hears every announcement |
| `useReducer` | One rulebook of legal moves; components just submit move requests (actions) |
| Custom hook | A shared recipe — each kitchen using it cooks in its own pot |
| `useRef` | A backstage cubby: persists between performances, changing it raises no curtain |
| `React.memo` | A doorman who turns away re-renders with identical props (compared by ticket number!) |
| `useMemo`/`useCallback` | Keeping the same ticket number across performances so the doorman recognizes you |
| Code splitting / `lazy` | Don't ship the whole costume warehouse — deliver each act's costumes when the act starts |
| Suspense fallback | The "scene loading" placard while costumes arrive |
| Virtualization | Building only the 20 set pieces visible to the audience, swapping as they scroll |
| Error boundary | Sandbags around each stage section — one flooded section doesn't sink the show |
| Portal | An actor performing in the lobby but still on the show's payroll (context, events intact) |
| React Query | A library cache of someone else's books — it deals with freshness, you just ask by key |
| Mutation + invalidation | Returning a book and telling the library "re-check everything on that shelf" |
| Testing Library | Reviewing the play from a seat in the audience, not from the script margins |

---

## 3. Diagrams

### The render loop

```text
        ┌────────────────────────────────────────────┐
        │                                            │
   state change                                      │
        │                                            │
        ▼                                            │
  setX(newValue) ──▶ React re-runs Component() ──▶ new JSX
                          │                          │
                          │ (fresh consts, fresh     ▼
                          │  closures — every time)  diff vs previous JSX
                          │                          │
                          ▼                          ▼
                    effects whose deps        update ONLY changed DOM
                    changed run after paint        (then user interacts → setX...)
```

### Where does this data live? (the decision tree)

```text
Can it be COMPUTED from existing props/state?
 ├─ yes → derive it: const total = ...   (never useState — copies go stale)
 └─ no → Does more than one component need it?
          ├─ no  → useState in that component (keep state LOW)
          ├─ siblings → lift to common parent, pass down + callback
          ├─ whole app, changes rarely → Context (theme, user)
          ├─ whole app, changes a lot  → state library / reducer+context
          └─ it's SERVER data → it's a cache → React Query, not useState
```

### One-way data flow

```text
            ┌─────────────────┐
            │  SearchPage     │   state: query  ← single source of truth
            └───┬─────────┬───┘
         props ▼           ▼ props
   ┌──────────────┐  ┌──────────────┐
   │  SearchBox   │  │ ResultsList  │   both always agree —
   │ value={query}│  │ query={query}│   there's only ONE query
   └──────┬───────┘  └──────────────┘
          │ onQueryChange("cat")           data flows DOWN ↓
          └────────────▲ callbacks flow UP ↑ (events)
```

### Effect lifecycle

```text
mount ──▶ render ──▶ [effect runs] ──▶ deps change? ──▶ [cleanup OLD] ──▶ [effect NEW]
                                                              ...
unmount ──────────────────────────────▶ [cleanup runs last time]

start something in the effect  ⇒  stop it in the cleanup
fetch → abort · setInterval → clearInterval · addEventListener → remove
```

---

## 4. Flashcards

**Rendering & state**

| Q | A |
|---|---|
| What happens when you call a setter? | React schedules a re-run of the component function with the new value; DOM diffs after |
| Why does `count++` do nothing? | Mutation changes a local copy; React only reacts to setter calls with new values/references |
| Two `setCount(count + 1)` calls add only 1 — why? | Both closures captured the same snapshot. Fix: `setCount(c => c + 1)` |
| Why must state updates be immutable? | Change detection is reference comparison — same reference looks like "no change" |
| `useState(expensive())` vs `useState(() => expensive())`? | First runs `expensive` every render (result discarded after mount); lazy init runs once |
| Why are index keys dangerous? | React matches items by key; on insert/delete/reorder, state sticks to the wrong rows |
| `{items.length && <List/>}` renders what when empty? | A literal `0` — use `length > 0` or a ternary |
| Where do computed values belong? | Plain consts in the render body — derived, never duplicated into state |

**Effects & data**

| Q | A |
|---|---|
| What belongs in useEffect? | Side effects only: fetch, subscriptions, timers, manual DOM. *Not* derivable data |
| `[]` vs `[x]` vs no array? | Once after mount / when x changes / after every render (rarely right) |
| What must every effect that starts something do? | Return a cleanup that stops it — runs before re-run and at unmount |
| Why abort the fetch in cleanup? | Old slow response can land after new fast one and overwrite it (race) |
| The loading/success/error state shape? | A discriminated union on `status` — data exists only on success |
| Why React Query over useEffect fetching? | Cache by key: dedup, stale-while-revalidate, retries, invalidation after mutations — all the boilerplate, solved |
| After a successful mutation you should...? | Invalidate the affected query keys — lists refetch themselves |

**Architecture**

| Q | A |
|---|---|
| Two siblings need the same data — move it where? | Their closest common ancestor; pass value down + change-callback down |
| Context is for...? Not for...? | App-wide, slow-changing data (theme, user). Not rapidly-changing data — every change re-renders all consumers |
| Why memoize a context `value` object? | Inline `{{...}}` is a new reference every render → all consumers re-render every time |
| useState → useReducer when? | Transitions have rules, fields change together, update logic should be testable as a pure function |
| What is a custom hook, mechanically? | A `use*` function calling other hooks — shares logic; each caller gets independent state |
| useRef vs useState? | Both persist across renders; ref changes don't re-render. DOM access + non-visual values (timer ids) |
| When do memo/useMemo/useCallback actually help? | When a measured-hot child receives stable-by-reference props — they work as a set; unmeasured memoization is noise |

**Resilience, performance, testing**

| Q | A |
|---|---|
| What do error boundaries catch — and not? | Render/lifecycle errors in the subtree. NOT event handlers, async code, server errors |
| Why portals for modals? | Escape ancestor `overflow/z-index/transform` clipping while keeping context and React events |
| The performance order of operations? | Profile → ship less (split) → render less (virtualize, move state down) → re-render less (memo) |
| 10,000-row table fix? | Virtualization — render the ~25 visible rows, not memoization of 10,000 |
| RTL's query priority? | getByRole > getByLabelText > getByText > getByTestId (last resort) |
| Why MSW over mocking fetch? | Intercepts at the network edge — your real fetch wrapper, query lib, and error paths all run |
| `findByText` vs `getByText`? | findBy awaits async appearance (loading → data); getBy expects it now |

---

## 5. Cheat Sheets

### Hook chooser

```text
remember a value, re-render on change            useState
many related values, rule-based transitions      useReducer
side effect after render (+ cleanup!)            useEffect
read app-wide value                              useContext
persist WITHOUT re-render / DOM node             useRef
cache computed value across renders              useMemo
cache function identity across renders           useCallback
share stateful logic between components          custom hook (use___)
```

### State update recipes (JSX edition of the JS sheet)

```jsx
setItems([...items, newItem]);                          // add
setItems(items.filter(i => i.id !== id));               // remove
setItems(items.map(i => i.id === id ? {...i, done: !i.done} : i));  // update one
setForm({ ...form, [field]: value });                   // form field
setCount(c => c + 1);                                   // depends on previous
useState(() => JSON.parse(localStorage.getItem(k)));    // expensive init
```

### Effect templates

```jsx
// fetch with cancel
useEffect(() => {
  const ctl = new AbortController();
  fetchData(id, ctl.signal).then(setData).catch(e => {
    if (e.name !== "AbortError") setError(e);
  });
  return () => ctl.abort();
}, [id]);

// subscription / timer
useEffect(() => {
  const tid = setInterval(tick, 1000);
  return () => clearInterval(tid);
}, []);

// event listener
useEffect(() => {
  const onKey = (e) => e.key === "Escape" && onClose();
  document.addEventListener("keydown", onKey);
  return () => document.removeEventListener("keydown", onKey);
}, [onClose]);
```

### Smells → fixes

```text
state that mirrors a prop                  → derive or key the component
useEffect computing derived data           → plain const in render
6 useStates updated together               → useReducer
same useState+useEffect combo twice        → custom hook
prop threaded through 4 silent layers      → context (if slow-changing)
"works until I delete an item" lists       → real keys, not index
modal clipped by parent                    → portal
whole app white-screens on one widget      → granular error boundaries
fetch logic with manual race guards        → React Query
memo everywhere "just in case"             → remove; profile first
```

---

## 6. Spot the Bug

```jsx
// ① Fires immediately on every render — why?
<button onClick={deleteItem(item.id)}>Delete</button>

// ② Checkbox state jumps to the wrong row after deleting — why?
{todos.map((todo, i) => <TodoRow key={i} todo={todo} />)}

// ③ List never updates — why?
const addTag = (tag) => { tags.push(tag); setTags(tags); };

// ④ Interval runs twice after remount, three times after the next — why?
useEffect(() => { setInterval(tick, 1000); }, []);

// ⑤ Always shows the initial count in the alert — why?
useEffect(() => {
  const id = setInterval(() => alert(count), 5000);
  return () => clearInterval(id);
}, []);

// ⑥ Total is sometimes stale — why?
const [total, setTotal] = useState(0);
useEffect(() => { setTotal(items.reduce((s, i) => s + i.price, 0)); }, [items]);

// ⑦ Every keystroke re-renders the entire app — why?
<UserContext.Provider value={{ user, setUser }}>
```

**Answers:**
① That's a *call*, not a function. `onClick={() => deleteItem(item.id)}`.
② Index keys — identity follows the position, not the item. Use `todo.id`.
③ `push` mutates: same array reference, React sees "no change." `setTags([...tags, tag])`.
④ No cleanup — each mount stacks another interval. Return `() => clearInterval(id)`.
⑤ Stale closure: the effect ran once and captured the initial `count`. Add `count` to deps (or use a ref/functional pattern).
⑥ Derived data stored as state — it lags one render and can desync. `const total = items.reduce(...)`, no state, no effect.
⑦ Inline object = new reference each render → all consumers re-render. `useMemo` the value (and note: typing into context-stored state broadcasts everywhere — maybe that state belongs lower).

---

## 7. One-Liners to Keep

- **"Components describe; React reconciles."** You change the story, the crew changes the stage.
- **"Every render is a fresh performance."** Consts are recreated; only state/refs persist.
- **"New reference or it didn't happen."** Immutability isn't style — it's the change detector.
- **"State as low as possible, lifted as high as necessary."**
- **"Derive, don't duplicate."** If you can compute it, never store it.
- **"Whatever an effect starts, its cleanup stops."**
- **"Keys are identity, not position."**
- **"Server data is a cache, not state."**
- **"Context is a broadcast, not a store."**
- **"Profile, ship less, render less, re-render less — in that order."**
- **"Test the play from the audience."**

---

*Pairs with: Parts [8](08-react-fundamentals.md) and [17](17-advanced-react.md).*
