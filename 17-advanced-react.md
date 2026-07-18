# Part 17 — Advanced React

Companion to [Part 8](08-react-fundamentals.md). The patterns that distinguish a React developer from someone who knows `useState`: reducers, performance work, resilience, server state, and testing — all standard interview territory.

---

## 101. `useReducer` & Complex State

### Definition

`useReducer(reducer, initialState)` manages state through a **reducer**: a pure function `(state, action) => newState`. Instead of calling setters, components **dispatch actions** describing *what happened*; the reducer centralizes *how state changes*. The right tool when state transitions have rules, multiple fields change together, or `useState` calls have multiplied past ~4 related pieces. (It's Redux's core idea, built into React.)

### Use case 1: a form with interdependent state

```tsx
type State = { values: FormValues; errors: Errors; status: "editing" | "submitting" | "done" };
type Action =
  | { type: "field_changed"; field: string; value: string }
  | { type: "submit_started" }
  | { type: "submit_failed"; errors: Errors }
  | { type: "submit_succeeded" };                      // Topic 39: discriminated union!

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "field_changed":
      return {
        ...state,
        values: { ...state.values, [action.field]: action.value },
        errors: { ...state.errors, [action.field]: undefined },  // typing clears the error
      };
    case "submit_started":   return { ...state, status: "submitting" };
    case "submit_failed":    return { ...state, status: "editing", errors: action.errors };
    case "submit_succeeded": return { ...state, status: "done" };
  }
}

function SignupForm() {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <input
      disabled={state.status === "submitting"}
      onChange={(e) => dispatch({ type: "field_changed", field: "email", value: e.target.value })}
    />
    /* ... */
  );
}
```

**Explanation:** With separate `useState`s, the rule "changing a field clears its error AND must not work while submitting" is scattered across handlers and easy to break. The reducer makes every legal transition explicit in one pure, **unit-testable without rendering anything** function (`expect(reducer(s, a)).toEqual(...)`). Actions are a discriminated union, so TS verifies each case handles the right payload. Heuristic: next state depends on previous state + event rules → reducer; independent simple values → `useState`.

### Use case 2: reducer + context = lightweight global store

```tsx
const CartContext = createContext<{ state: CartState; dispatch: Dispatch<CartAction> } | null>(null);

function CartProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(cartReducer, { items: [] });
  const value = useMemo(() => ({ state, dispatch }), [state]);
  return <CartContext.Provider value={value}>{children}</CartContext.Provider>;
}

// Any component, any depth:
const { state, dispatch } = useCart();
dispatch({ type: "item_added", product });
```

**Explanation:** This combination (Topics 53 + 101) is "Redux without Redux" — a shared store with centralized update logic, in ~20 lines, sufficient for a great many apps. `dispatch` is stable across renders (no `useCallback` needed), and the memoized value prevents needless consumer re-renders (Topic 53's caveat). Knowing when this suffices — and when update frequency or middleware needs justify Zustand/Redux — is exactly the judgment interviews look for.

---

## 102. Code Splitting, `React.lazy` & Performance Work

### Definition

Performance work in React has two fronts: **load time** — code splitting with `React.lazy`/`Suspense` so users download only the route they're on — and **runtime** — finding wasted re-renders with the Profiler and fixing the measured ones (Topic 55's tools), plus **virtualization** for huge lists. The senior trait isn't knowing the APIs; it's *measuring before optimizing*.

### Use case 1: route-level code splitting

```tsx
import { lazy, Suspense } from "react";

const AdminDashboard = lazy(() => import("./pages/AdminDashboard"));   // Topic 18's
const ReportBuilder  = lazy(() => import("./pages/ReportBuilder"));    // dynamic import

function App() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Routes>
        <Route path="/" element={<Home />} />              {/* in the main bundle */}
        <Route path="/admin" element={<AdminDashboard />} />  {/* own chunk, loaded on demand */}
        <Route path="/reports" element={<ReportBuilder />} />
      </Routes>
    </Suspense>
  );
}
```

**Explanation:** Without splitting, the admin dashboard's charting library ships to every visitor who only wanted the homepage. `lazy` + dynamic `import()` makes the bundler emit separate chunks; `Suspense` shows the fallback during the chunk fetch. Route boundaries are the natural split points — do this before any micro-optimization; shipping less code beats rendering it faster. Heavy below-the-fold widgets (editors, charts, maps) are the second-tier candidates.

### Use case 2: the runtime workflow — profile, then virtualize or memoize

```text
React DevTools → Profiler tab:
1. Record while performing the slow interaction.
2. Read the flame graph: which components rendered, how long, and WHY
   ("props changed: onSelect" — there's your unstable callback, Topic 55).
3. Fix what's measurably hot. Don't memoize on vibes.
```

```tsx
// 10,000 rows? The fix isn't memoization — it's not rendering them:
import { useVirtualizer } from "@tanstack/react-virtual";

function BigList({ items }: { items: Item[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const v = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40,
  });
  return (
    <div ref={parentRef} style={{ height: 600, overflow: "auto" }}>
      <div style={{ height: v.getTotalSize(), position: "relative" }}>
        {v.getVirtualItems().map(row => (        // renders ~20 visible rows, not 10,000
          <Row key={items[row.index].id} item={items[row.index]}
               style={{ position: "absolute", top: 0, transform: `translateY(${row.start}px)`, height: 40 }} />
        ))}
      </div>
    </div>
  );
}
```

**Explanation:** Virtualization renders only the rows in (and near) the viewport, recycling them as the user scrolls — 10,000 DOM nodes become ~25, and the list scrolls smoothly regardless of data size. It's the correct answer to "the table is slow with lots of rows" (memoizing 10,000 components still mounts 10,000 components). The interview-ready hierarchy: ship less (splitting) → render less (virtualization, moving state down) → re-render less (memo, Topic 55) — in that order, guided by the Profiler.

---

## 103. Error Boundaries & Portals

### Definition

Two "beyond the happy path" mechanisms. An **error boundary** is a component that catches render-time errors in its subtree and shows a fallback instead of unmounting the whole app (still class-based — the one remaining class use; or use `react-error-boundary`). A **portal** renders children into a DOM node *outside* the parent hierarchy — modals, toasts, tooltips — while keeping React context and events intact.

### Use case 1: error boundaries — contain the blast radius

```tsx
class ErrorBoundary extends React.Component<
  { fallback: ReactNode; children: ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(error: Error, info: ErrorInfo) {
    reportToErrorTracker(error, info.componentStack);    // observability hook
  }
  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}

// Place boundaries around independent regions, not just the root:
<Page>
  <ErrorBoundary fallback={<WidgetError name="Chart" />}><RevenueChart /></ErrorBoundary>
  <ErrorBoundary fallback={<WidgetError name="Feed" />}><ActivityFeed /></ErrorBoundary>
</Page>
```

**Explanation:** An uncaught render error unmounts the *entire* React tree — one bad widget white-screens the app. Granular boundaries make failures partial: the chart dies, the feed lives. Know the limits (frequent interview probe): boundaries catch errors in **rendering and lifecycles** — *not* in event handlers (use try/catch, Topic 20), async code (Topic 23's patterns), or the server. `componentDidCatch` is where production error reporting hooks in.

### Use case 2: portals — escaping the parent's CSS

```tsx
import { createPortal } from "react-dom";

function Modal({ onClose, children }: ModalProps) {
  useEffect(() => {                                      // Escape key (Topic 25)
    const onKey = (e: KeyboardEvent) => e.key === "Escape" && onClose();
    document.addEventListener("keydown", onKey);
    return () => document.removeEventListener("keydown", onKey);
  }, [onClose]);

  return createPortal(
    <div className="overlay" onClick={onClose}>
      <div className="modal" onClick={(e) => e.stopPropagation()}>{children}</div>
    </div>,
    document.body                       // rendered HERE, not inside the parent div
  );
}
```

**Explanation:** A modal rendered in place is at the mercy of every ancestor's `overflow: hidden`, `z-index` stacking context, and `transform` — the perennial "my modal is clipped" bug. The portal mounts the DOM under `document.body` while the component stays *logically* in the React tree: context (Topic 53) still reaches it, and events still bubble to React parents. The inner `stopPropagation` implements click-outside-to-close; the effect's add/remove listener pair is Topic 51's cleanup discipline.

---

## 104. Server State with React Query

### Definition

Server data isn't really "state" — it's a **cache** of someone else's truth, with concerns `useState`+`useEffect` don't address: deduplication, staleness, refetching, retries, and cache updates after mutations. **React Query** (TanStack Query) — or SWR — is the standard answer: `useQuery` for reads keyed by a cache key, `useMutation` for writes + invalidation. Most React jobs use one of these; interviews expect you to know *why*.

### Use case 1: useQuery replaces the fetch-effect boilerplate

```tsx
import { useQuery } from "@tanstack/react-query";

function UserProfile({ userId }: { userId: number }) {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ["user", userId],               // cache identity — like deps (Topic 51)
    queryFn: () => getJson(`/api/users/${userId}`),
    staleTime: 60_000,                        // fresh for 1 min — no refetch spam
  });

  if (isPending) return <Spinner />;
  if (isError) return <p>{error.message}</p>;
  return <h1>{data.name}</h1>;
}
```

**Explanation:** Compare with Topic 51's hand-rolled version — the AbortController, the race guards, the status object: all gone. The `queryKey` does the heavy lifting: two components asking for `["user", 42]` share one request and one cached result (deduplication, Topic 87); a new `userId` is a new key, so switching users "just works." Stale data is shown instantly while revalidating in the background — the UX upgrade hand-rolled effects rarely get around to.

### Use case 2: mutations and cache invalidation

```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";

function AddTodo() {
  const qc = useQueryClient();
  const mutation = useMutation({
    mutationFn: (todo: NewTodo) => postJson("/api/todos", todo),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["todos"] }),  // refetch lists
    // optimistic variant: onMutate updates the cache immediately,
    // onError rolls back — the UI feels instant, errors self-correct
  });

  return (
    <button disabled={mutation.isPending}
            onClick={() => mutation.mutate({ title: "Learn RQ" })}>
      {mutation.isPending ? "Adding…" : "Add"}
    </button>
  );
}
```

**Explanation:** The write-then-update-reads cycle is where ad-hoc data fetching falls apart ("the list doesn't show my new item until refresh"). Invalidation expresses it declaratively: after a successful write, every query under the `["todos"]` key refetches — components don't coordinate; the cache does. The architectural takeaway interviewers want: **server cache** (React Query) and **client state** (useState/useReducer — modals, forms, filters) are different problems; most apps that "need Redux" actually needed this split.

---

## 105. Testing React

### Definition

The modern standard is **React Testing Library** (RTL) + **user-event**: render real components, find elements the way users do (by role and accessible name), simulate realistic interaction, and assert visible outcomes. The philosophy — *test behavior, not implementation* — means no asserting on state variables or internals, so refactors don't break tests that matter.

### Use case 1: testing what the user experiences

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("adds a todo to the list", async () => {
  const user = userEvent.setup();
  render(<TodoApp />);

  await user.type(screen.getByRole("textbox", { name: /new todo/i }), "Buy milk");
  await user.click(screen.getByRole("button", { name: /add/i }));

  expect(screen.getByRole("listitem")).toHaveTextContent("Buy milk");
  expect(screen.getByRole("textbox", { name: /new todo/i })).toHaveValue("");
});

test("submit is disabled until the form is valid", async () => {
  const user = userEvent.setup();
  render(<SignupForm />);

  expect(screen.getByRole("button", { name: /sign up/i })).toBeDisabled();
  await user.type(screen.getByRole("textbox", { name: /email/i }), "ada@example.com");
  expect(screen.getByRole("button", { name: /sign up/i })).toBeEnabled();
});
```

**Explanation:** Queries-by-role mirror how assistive tech (and users) perceive the page — if `getByRole("button", { name: /add/i })` can't find it, that's an accessibility bug surfaced for free. Nothing here references component internals: rename hooks, swap `useState` for `useReducer` (Topic 101), and these tests still pass — they pin down *behavior*. The query priority to remember: `getByRole` > `getByLabelText` > `getByText` > `getByTestId` (last resort).

### Use case 2: async UI and mocking the network

```tsx
// Mock at the NETWORK level with MSW — components run their real fetch code:
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";

const server = setupServer(
  http.get("/api/users/:id", ({ params }) =>
    HttpResponse.json({ id: Number(params.id), name: "Ada" })
  )
);
beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test("shows the user after loading", async () => {
  render(<UserProfile userId={42} />, { wrapper: QueryProvider });

  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  expect(await screen.findByRole("heading", { name: "Ada" })).toBeInTheDocument();
});                                    // findBy* = waits for async appearance

test("shows an error state on failure", async () => {
  server.use(http.get("/api/users/:id", () => HttpResponse.json({}, { status: 500 })));
  render(<UserProfile userId={42} />, { wrapper: QueryProvider });
  expect(await screen.findByText(/error/i)).toBeInTheDocument();
});
```

**Explanation:** MSW intercepts at the network boundary, so the component's entire data path — fetch wrapper, React Query, error handling — runs for real; mocking `fetch` or the API module skips exactly the code most likely to be wrong (the same "mock the boundary, not your own layers" principle as Topic 95). `findBy*` queries await appearance, handling loading→data transitions without arbitrary sleeps. Per-test `server.use` overrides make error paths — the states nobody manually tests — one line each.

---

**Next:** [Part 18 — Advanced SQL](18-advanced-sql.md) · **Back to:** [Table of Contents](README.md)
