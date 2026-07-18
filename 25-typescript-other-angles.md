# TypeScript — The Same Material, Other Angles

Everything from Parts 7 and 16, re-taught through a story, analogies, diagrams, flashcards, cheat sheets, and quizzes. Read whichever section clicks; skip the rest or read them all — repetition is the design.

---

## 1. The Story

Imagine JavaScript as a busy restaurant where any plate can hold any food, and you only find out the soup bowl contains a steak when a customer bites in. **TypeScript hires a meticulous expediter** who checks every plate *before* it leaves the kitchen — and then, crucially, **goes home before dinner service**. That's the deepest fact: types exist only at compile time. At runtime, it's plain JavaScript; the expediter's notes are erased.

The expediter is smart, so you rarely have to spell things out. Write `const n = 5` and they note "number" themselves (**inference**). You only write annotations at the **boundaries** — function signatures, exported APIs — because those are *promises to other code*, and promises should be written down.

The expediter thinks in **shapes**, not names (structural typing). An `interface User { id: number; name: string }` isn't a stamp on an object; it's a checklist — anything with those drawers passes. Two tools describe shapes: `interface` and `type`; they're 90% interchangeable (use `type` for unions and functions, either for objects, stop agonizing).

The real power tool is the **union**: `string | number` means "one of these," and a union of *literals* — `"pending" | "paid" | "shipped"` — turns magic strings into a checked vocabulary with autocomplete. But a union is a locked box: you can't use it until you check which thing it is, and TypeScript *watches your checks*. Write `if (typeof x === "string")` and inside that branch the expediter has updated their notes: "in here, it's a string." That's **narrowing** — runtime checks and compile-time types holding hands.

The crown jewel is the **discriminated union**: give every variant a tag (`status: "loading" | "success" | "error"`) and attach each variant's data *only to its tag* — `data` exists only on success, `error` only on error. Now impossible states are *unrepresentable*: you literally cannot construct "loading with an error." Add a `never` check in the default branch and forgetting a case becomes a compile error. This one pattern — model states as tagged variants — is worth more than the rest of the type system combined.

**Generics** are the expediter's pronouns. `function first<T>(arr: T[]): T | undefined` — "whatever flows in, that same thing flows out." Without `<T>` you'd either write one function per type or use `any` and lose track. **Constraints** (`T extends { id: number }`) say "any T, as long as it has an id."

Then comes the *type-level toolbox*, which is just the array methods of the type world: **mapped types** are a `for...of` over keys (`{ [K in keyof T]?: T[K] }` — that's literally `Partial`); **conditional types** are an `if` (`T extends U ? X : Y`); **`infer`** is destructuring (`T extends Promise<infer V> ? V : T` — "pull out whatever's inside"); **template literal types** are string interpolation (`` `${Entity}:${Action}` `` generates the whole event-name vocabulary). When you hover a library type and see hieroglyphics, it's these four primitives composed — nothing else.

Finally, the honesty rules. `any` is the expediter looking away — and it's contagious (anything `any` touches goes unchecked). `unknown` is the honest version: "no idea what this is, so you must check before touching." `as` (assertion) is *you* overruling the expediter — sometimes right (you wrote the HTML, you know `#email` is an input), often a lie that compiles (`{} as User`). And the deepest honesty rule: types are erased, so **data from outside — fetch, env, user input — is untyped no matter what you declare.** Validate it once at the door (Zod gives you the bouncer *and* the type from one schema), then trust types inside. `strict: true` keeps the expediter awake; without it the whole arrangement is theater.

---

## 2. One Analogy Per Concept

| Concept | Analogy |
|---|---|
| Type annotations | Promises written on the box label |
| Inference | The expediter labeling boxes themselves when it's obvious |
| Types erased at runtime | The expediter goes home before dinner service |
| Structural typing | A checklist, not a birth certificate — match the shape, you pass |
| `interface` / `type` | Two brands of label maker, nearly identical output |
| Optional `?` | A drawer that might be empty — check before reaching in |
| `readonly` | A label under glass — look, don't relabel |
| Union `A \| B` | A locked mystery box — must identify before using |
| Literal union | A menu: only these exact dishes exist (typos rejected at the register) |
| Narrowing | The detective eliminating suspects — each `if` removes possibilities |
| Discriminated union | Shipping labels: the tag on the box tells you exactly what's packed with it |
| `never` exhaustiveness | A tripwire in the default branch — new variant added? Alarm at compile time |
| Generics `<T>` | A pronoun: "whatever *it* is, *it* comes back out" |
| Constraint `extends` | "Anyone may apply, but must have a driver's license (`.id`)" |
| `Partial<T>` | The same form, but every field marked "optional" |
| `Pick` / `Omit` | Photocopying just some fields / redacting some fields |
| `Record<K, V>` | A wall of labeled mailboxes — one per key, compiler checks none is missing |
| `keyof` / `typeof` | Reading the labels off a real object to make a type from them |
| Mapped type | A `for...of` over a type's keys, rebuilding each |
| Conditional type | An `if` statement that runs at compile time |
| `infer` | Destructuring for types — "capture whatever sits in this slot" |
| Template literal type | Mad Libs that generate every legal combination as a type |
| `any` | The expediter looking away — and the blindfold spreads by touch |
| `unknown` | A sealed crate: hold it, store it, but open it (check) before using |
| `as` assertion | Overruling the expediter — your signature on the risk |
| `!` non-null | "Trust me, it's there" — a tiny loan against a runtime crash |
| `as const` | Flash-freezing a value at its exact literal shape |
| `satisfies` | A quality check that doesn't re-label the box |
| Branded types | Two identical keys engraved differently so they only fit their own locks (UserId ≠ OrderId) |
| Overloads | One phone number, different menus depending on what you say first |
| Zod at the boundary | A bouncer with the guest list — checks at the door so inside can relax |
| `@types/*` packages | Subtitles for a library that shipped without them |

---

## 3. Diagrams

### Where types live (and die)

```text
   COMPILE TIME                          RUNTIME
┌─────────────────────────┐         ┌──────────────────────┐
│  .ts source             │         │  plain .js           │
│  types, interfaces,     │  tsc /  │  NO types remain     │
│  generics, never, infer │ ─build─▶│  (erased!)           │
│  ← all checking here    │         │  ← all crashing here │
└─────────────────────────┘         └──────────────────────┘
        ▲                                    ▲
        │ trust inside                       │ untyped data enters here:
        └── types are promises ──────────────┘ fetch / env / user input
            ⇒ VALIDATE AT THE BOUNDARY (Zod), then the promises hold
```

### Narrowing as a funnel

```text
            id: string | number
                  │
     typeof id === "string" ?
        ┌─────────┴─────────┐
       yes                  no
        ▼                    ▼
    id: string          id: number
  .toUpperCase() ✓      .toFixed() ✓

Checks TS understands: typeof · === literal · in · instanceof ·
Array.isArray · custom guards (x is T) · the discriminant field
```

### Discriminated union — impossible states removed

```text
 ❌ { loading: boolean; data?: T; error?: string }
    → 2 × maybe × maybe = 8 combinations, ~4 of them nonsense

 ✅ FetchState<T>:
    ┌────────────┬─────────────┬──────────────────┬──────────────────┐
    │ status:    │ "idle"      │ "loading"        │ "success" │"error"│
    │ carries:   │ —           │ —                │ data: T   │error  │
    └────────────┴─────────────┴──────────────────┴──────────────────┘
    switch (s.status) → each branch knows EXACTLY what exists
    default: const x: never = s   ← tripwire for future variants
```

### The type-level toolbox = familiar JS, lifted

```text
   JS (values)                       TS (types)
   ─────────────                     ──────────────────────────
   for (k of keys)        ⇔         { [K in keyof T]: ... }      mapped
   if/else                ⇔         T extends U ? X : Y          conditional
   destructuring          ⇔         T extends Promise<infer V>   infer
   `${a}:${b}`            ⇔         `${Entity}:${Action}`        template literal
   arr.filter             ⇔         remap key to never ⇒ drops   filtering keys
```

---

## 4. Flashcards

**Foundations**

| Q | A |
|---|---|
| Where should you write annotations? | Boundaries: function params, exported returns, API data. Let inference do the middle |
| Do types exist at runtime? | No — fully erased. Runtime checks need real code (typeof, schemas) |
| `interface` vs `type` — the real answer? | Interchangeable for objects; `type` also does unions/functions/primitives; pick a convention and move on |
| What does `strictNullChecks` change? | `null`/`undefined` must be in the type to be in the value — forces handling the missing case |
| `string` vs `string \| undefined` in a return type says...? | "Always returns one" vs "might not find one" — the type *is* the documentation |
| Structural typing means? | Compatibility by shape, not by name — any object with the right members fits |

**Unions & narrowing**

| Q | A |
|---|---|
| Why literal unions over `enum`? | Simpler, just strings at runtime, autocomplete + typo-checking; derive from `as const` arrays when you need runtime values too |
| What narrows a union? | `typeof`, `===` literal, `in`, `instanceof`, discriminant checks, custom `x is T` guards |
| Recipe for a discriminated union? | Shared literal-typed tag (`status`/`kind`) + per-variant payload; switch on the tag |
| How to make the compiler catch a forgotten case? | `default: const _x: never = value` — errors if any variant is unhandled |
| What is `never`? | The empty type: "can't happen." Exhaustiveness checks, always-throw functions, filtered-out keys |

**Generics & utilities**

| Q | A |
|---|---|
| When does a type parameter earn its place? | When it *connects* two positions (arg↔arg or arg↔return). Used once = use `unknown` |
| `Partial<Omit<User, "id">>` reads as? | "Any subset of User's fields, except never id" — the PATCH body type |
| Write `Partial` from scratch | `{ [K in keyof T]?: T[K] }` |
| Write `ReturnType` from scratch | `F extends (...a: any[]) => infer R ? R : never` |
| What does `Record<Role, string[]>` guarantee? | An entry for *every* Role, each a string[] — add a Role, compiler demands its entry |
| `keyof typeof config` gives? | The union of the *actual* config object's keys — value as source of truth |
| Distribution over unions? | A naked `T` in `T extends U ? ...` applies per member, results union back — how `Exclude` filters. Suppress with `[T] extends [U]` |

**Honesty tools**

| Q | A |
|---|---|
| `any` vs `unknown`? | any: unchecked and contagious. unknown: accepts anything, allows nothing until narrowed — use at trust boundaries |
| What type is a `catch (err)` variable? | `unknown` — anything can be thrown; check `instanceof Error` |
| `{} as User` compiles because...? | Assertions overrule the checker — it's a lie that crashes later. Assert only what you know and TS can't |
| `as const` does what three things? | Literal types preserved, arrays → readonly tuples, properties readonly |
| `satisfies` vs `: Type` annotation? | satisfies *checks* without widening — keeps the precise inferred type; annotation replaces it |
| Branded types solve...? | Structurally identical types getting mixed (UserId vs OrderId as numbers) — phantom `__brand` makes them incompatible, zero runtime cost |
| Why is `as User` on `res.json()` a fiction? | Nothing verifies the server's actual shape — validate with a schema (Zod), derive the type via `z.infer` |

---

## 5. Cheat Sheets

### The utility types you actually use

```text
Partial<T>          all optional            PATCH bodies, builders
Required<T>         all required            after defaults applied
Readonly<T>         all readonly            frozen views
Pick<T, "a"|"b">    keep these keys         list-view DTOs
Omit<T, "secret">   drop these keys         strip passwords for clients
Record<K, V>        exhaustive map          permissions per role
ReturnType<F>       function's return       derive types from impl
Parameters<F>       arg tuple               wrappers/decorators
Awaited<T>          unwrap Promise          Awaited<ReturnType<typeof f>>
NonNullable<T>      drop null/undefined     after a filter
Exclude<T, U>       subtract from union     visible statuses
Extract<T, U>       intersect unions        only the string members
```

### Patterns to copy-paste

```ts
// value → type (single source of truth)
const ROLES = ["admin", "editor", "viewer"] as const;
type Role = (typeof ROLES)[number];

// derived response type — maintains itself
type Data = Awaited<ReturnType<typeof fetchDashboard>>;

// exhaustive switch tripwire
default: { const _x: never = value; throw new Error(`Unhandled: ${_x}`); }

// type guard
function isUser(x: unknown): x is User {
  return typeof x === "object" && x !== null && "id" in x;
}

// boundary validation (Zod): one schema → validator + type
const User = z.object({ id: z.number(), name: z.string() });
type User = z.infer<typeof User>;
const user = User.parse(await res.json());

// branded id
type UserId = number & { readonly __brand: "UserId" };

// config: checked AND precise
const cfg = { retries: 3, mode: "fast" } satisfies Config;
```

### tsconfig: the lines that matter

```text
strict: true                    non-negotiable — otherwise it's theater
noUncheckedIndexedAccess: true  arr[i] is T | undefined — honest indexing
module/moduleResolution: NodeNext   correct ESM in Node
tsc --noEmit                    the CI check; let the bundler transpile
allowJs + checkJs               the incremental-migration switch
```

---

## 6. Spot the Bug / Smell

```ts
// ① Compiles. Crashes. Why?
const user = {} as User;
console.log(user.name.length);

// ② Why does the error case sneak through?
type State = { loading: boolean; data?: User; error?: string };

// ③ What's wrong with this "typed" fetch?
const todos = (await res.json()) as Todo[];

// ④ Why did `danger.map(...)` stop compiling?
const palette: Record<string, string | number[]> = {
  primary: "#05f", danger: [255, 0, 0],
};
palette.danger.map(c => c / 255);

// ⑤ Why is this generic pointless?
function log<T>(value: T): void { console.log(value); }

// ⑥ Why no error when someone adds status "archived" later?
switch (status) {
  case "active": return renderActive();
  case "deleted": return renderDeleted();
}

// ⑦ Why does this accept an OrderId where a UserId belongs?
type UserId = number; type OrderId = number;
function getOrders(id: UserId) {}
```

**Answers:**
① Assertions overrule checking — `{}` has no `name`. Build the object honestly or validate it.
② Boolean+optionals allows nonsense combos (loading *and* error; success with no data). Use a discriminated union with a `status` tag.
③ `as` checks nothing at runtime — the server can send anything. Parse with a schema (Zod) at the boundary.
④ The annotation *widened* `danger` to `string | number[]` — `.map` isn't on `string`. Use `satisfies` to validate while keeping the tuple inference.
⑤ `T` is used once — it connects nothing. `unknown` says the same thing simpler.
⑥ No `default` with a `never` assignment — non-exhaustive switches fail silently. Add the tripwire.
⑦ Type *aliases* of `number` are structurally identical. Brand them (`number & { __brand: "UserId" }`).

---

## 7. One-Liners to Keep

- **"Types are promises; runtime is where lies surface."** Validate at the door, trust inside.
- **"Annotate the boundaries, infer the middle."**
- **"A union is a locked box — check before you reach in."**
- **"Tag your states."** Discriminated unions make impossible states unrepresentable.
- **"`never` is a tripwire."** Put it in the default branch.
- **"`any` spreads; `unknown` protects."**
- **"Every `as` and `!` is a loan against a runtime crash."**
- **"Generics are pronouns; constraints are job requirements."**
- **"`Partial` is a mapped type you could write yourself — so write it once."**
- **"`as const` freezes; `satisfies` checks without re-labeling."**
- **"Same shape ≠ same meaning — brand your IDs."**

---

*Pairs with: Parts [7](07-typescript-fundamentals.md) and [16](16-advanced-typescript.md).*
