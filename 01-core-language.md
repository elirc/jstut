# Part 1 — Core Language

---

## 1. Variables & Declarations (`var`, `let`, `const`)

### Definition

JavaScript has three ways to declare a variable. `var` is the legacy form: function-scoped and hoisted. `let` and `const` (ES2015+) are block-scoped. `const` prevents *reassignment* of the binding — it does **not** make the value immutable.

**Modern rule of thumb:** use `const` by default, `let` when you must reassign, and never `var`.

### Use case 1: `const` by default signals intent

```js
const TAX_RATE = 0.08;
const user = { name: "Ada" };

user.name = "Grace";   // ✅ allowed — we mutated the object, not the binding
// user = {};          // ❌ TypeError — can't reassign a const binding
```

**Explanation:** `const` locks the *variable* to one value, but if that value is an object, its contents can still change. Reading code where everything is `const` tells you instantly which few variables actually get reassigned — that's why teams default to it.

### Use case 2: `let` for values that genuinely change

```js
let retries = 0;
const MAX_RETRIES = 3;

while (retries < MAX_RETRIES) {
  const ok = attemptConnection(); // fresh const each loop iteration
  if (ok) break;
  retries++;
}
```

**Explanation:** `retries` is a counter, so it needs `let`. Note that `ok` inside the loop body can still be `const` — each iteration creates a new block scope with a fresh binding.

### Use case 3: why `var` causes bugs

```js
function demo() {
  for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log("var:", i), 10);
  }
  for (let j = 0; j < 3; j++) {
    setTimeout(() => console.log("let:", j), 10);
  }
}
demo();
// var: 3, var: 3, var: 3   ← all three callbacks share ONE i
// let: 0, let: 1, let: 2   ← each iteration gets its OWN j
```

**Explanation:** `var i` is function-scoped, so all three timeout callbacks close over the *same* variable, which is `3` by the time they run. `let j` is block-scoped per iteration, so each callback captures its own copy. This is one of the most famous JS interview questions for a reason — it used to be a real, common bug.

---

## 2. Data Types & Type Coercion (`==` vs `===`)

### Definition

JavaScript has 7 primitive types — `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint` — plus `object` (which includes arrays and functions). It is **dynamically and weakly typed**: variables have no fixed type, and the language will silently convert ("coerce") values between types in many operations. `==` compares *with* coercion; `===` compares *without* it.

**Rule of thumb:** always use `===` and `!==`.

### Use case 1: `typeof` for runtime type checks

```js
typeof "hello"    // "string"
typeof 42         // "number"
typeof undefined  // "undefined"
typeof null       // "object"  ← famous historical bug, kept for compatibility
typeof []         // "object"  ← arrays are objects!
Array.isArray([]) // true      ← the correct way to detect an array
```

**Explanation:** `typeof` works for primitives but lies about `null` and can't distinguish arrays from plain objects. Use `value === null` to check for null and `Array.isArray()` for arrays.

### Use case 2: why `===` is the default

```js
0 == ""        // true   (both coerce to 0)
0 == "0"       // true
"" == "0"      // false  (?!) — coercion isn't even transitive
null == undefined // true
[] == false    // true   ([] → "" → 0, false → 0)

0 === ""       // false  — different types, no surprises
null === undefined // false
```

**Explanation:** The `==` coercion rules are arcane and produce non-intuitive results (note `0 == ""` and `"" == "0"` disagree about transitivity). `===` simply asks "same type AND same value", which is what you almost always mean. The one idiomatic exception some codebases allow: `value == null` checks for both `null` and `undefined` in one expression.

### Use case 3: explicit conversion beats implicit coercion

```js
const input = "42";              // e.g. from a form field or URL param

const n1 = Number(input);        // 42 — explicit, clear intent
const n2 = parseInt(input, 10);  // 42 — parses leading digits, ignores trailing text
const n3 = +input;               // 42 — terse unary plus (common but cryptic)

Number("42px")    // NaN
parseInt("42px", 10) // 42 — stops at the first non-digit

Number.isNaN(Number("oops")) // true — the safe NaN check
```

**Explanation:** Data from forms, URLs, and many APIs arrives as strings. Convert it explicitly at the boundary instead of letting `"5" + 1 === "51"` surprise you deep in your logic. Note `NaN !== NaN` is true (NaN never equals anything), so use `Number.isNaN()` to test for it.

---

## 3. Truthy/Falsy & Logical Operators (`&&`, `||`, `??`)

### Definition

Every JavaScript value is either **truthy** or **falsy** when used in a boolean context. There are exactly **8 falsy values**: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. Everything else — including `[]`, `{}`, and `"false"` — is truthy. The logical operators `&&` and `||` don't return booleans; they **return one of their operands** (short-circuit evaluation). `??` (nullish coalescing) is like `||` but only treats `null`/`undefined` as "missing".

### Use case 1: concise guards and defaults

```js
function greet(user) {
  if (!user) return "Hello, stranger";       // catches null, undefined, etc.
  return `Hello, ${user.name || "anonymous"}`; // fallback for "" or missing name
}

greet(null)               // "Hello, stranger"
greet({ name: "" })       // "Hello, anonymous"
greet({ name: "Ada" })    // "Hello, Ada"
```

**Explanation:** `!user` is true for any falsy value, making it a one-line guard clause. `a || b` evaluates to `a` if `a` is truthy, otherwise `b` — a compact "default value" idiom.

### Use case 2: `??` when `0` or `""` are valid values

```js
const settings = { volume: 0, theme: "" };

const volA = settings.volume || 50;  // 50 — WRONG! 0 is falsy, got overwritten
const volB = settings.volume ?? 50;  // 0  — correct: 0 is not null/undefined

const timeout = config.timeout ?? 3000; // only defaults when truly missing
```

**Explanation:** This is a classic real-world bug: a user sets volume to `0` and `||` "helpfully" replaces it with the default. `??` only falls back when the left side is `null` or `undefined`, which is almost always what "use a default" should mean.

### Use case 3: optional chaining `?.` for safe deep access

```js
const order = { customer: { address: null } };

// Old defensive style:
const city1 = order && order.customer && order.customer.address
  && order.customer.address.city;

// Modern:
const city2 = order?.customer?.address?.city;       // undefined — no crash
const total = order?.items?.[0]?.price ?? 0;         // works on arrays too
order?.refresh?.();                                  // safe method call
```

**Explanation:** `?.` stops evaluating and returns `undefined` the moment it hits `null`/`undefined`, replacing chains of `&&` guards. Pairing `?.` with `??` ("reach safely, then default") is one of the most common patterns in modern JS.

---

## 4. Template Literals

### Definition

Template literals are strings delimited by backticks (`` ` ``) instead of quotes. They support **interpolation** of any expression via `${...}`, span **multiple lines** without escape characters, and enable **tagged templates** for advanced string processing.

### Use case 1: interpolation instead of concatenation

```js
const name = "Ada";
const items = 3;

// Old:
const msg1 = "Hi " + name + ", you have " + items + " item" + (items === 1 ? "" : "s");

// Modern:
const msg2 = `Hi ${name}, you have ${items} item${items === 1 ? "" : "s"}`;
```

**Explanation:** Anything inside `${}` is a full JavaScript expression — variables, function calls, ternaries. The template version reads like the final output, which makes mistakes (missing spaces, wrong order) far easier to spot.

### Use case 2: multi-line strings (HTML, SQL, emails)

```js
function card(user) {
  return `
    <div class="card">
      <h2>${user.name}</h2>
      <p>${user.bio ?? "No bio yet."}</p>
    </div>
  `;
}
```

**Explanation:** Before template literals, multi-line strings required `\n` and `+` on every line. Generating HTML snippets, SQL queries, or email bodies is now readable. (Caution: interpolating raw user input into HTML like this is an XSS risk — sanitize first or use `textContent`; see Topic 25.)

### Use case 3: tagged templates

```js
function highlight(strings, ...values) {
  return strings.reduce(
    (out, str, i) => out + str + (i < values.length ? `<mark>${values[i]}</mark>` : ""),
    ""
  );
}

const term = "closure";
highlight`Search results for ${term}:`
// "Search results for <mark>closure</mark>:"
```

**Explanation:** A *tag* is a function placed before a template literal. It receives the static string parts and the interpolated values separately, letting it process each. Libraries use this for SQL parameterization (`` sql`SELECT * FROM users WHERE id = ${id}` `` escapes safely) and CSS-in-JS (`styled.div`). You'll *use* tags more often than you write them, but knowing the mechanism demystifies those libraries.

---

## 5. Value vs Reference (Primitives vs Objects)

### Definition

**Primitives** (strings, numbers, booleans, etc.) are copied **by value**: assignment creates an independent copy. **Objects** (including arrays and functions) are copied **by reference**: assignment copies a *pointer* to the same underlying object. Understanding this distinction explains most "my data changed unexpectedly" bugs in JavaScript.

### Use case 1: the shared-reference surprise

```js
const a = { count: 1 };
const b = a;          // b points to the SAME object
b.count = 99;
console.log(a.count); // 99 — "a" changed too!

let x = 1;
let y = x;            // y is an independent copy
y = 99;
console.log(x);       // 1 — primitives are safe
```

**Explanation:** `b = a` doesn't copy the object; both names refer to one object in memory. Mutating through either name is visible through both. This also applies to function arguments: passing an object to a function passes the reference, so the function can mutate your data.

### Use case 2: shallow copies with spread

```js
const original = { name: "Ada", tags: ["math", "computing"] };

const copy = { ...original };          // shallow copy
copy.name = "Grace";                   // ✅ independent — top-level primitive
copy.tags.push("pioneer");             // ⚠️ original.tags ALSO got "pioneer"!

console.log(original.tags); // ["math", "computing", "pioneer"]
```

**Explanation:** Spread (`...`) copies one level deep. Top-level primitives become independent, but nested objects/arrays are still *shared references*. This bites everyone at least once. The same applies to `Object.assign({}, obj)` and `arr.slice()`.

### Use case 3: deep copies and immutable updates

```js
// True deep copy (modern, handles nested structures, Dates, Maps...):
const deep = structuredClone(original);
deep.tags.push("safe");                // original untouched

// Immutable update pattern (common in React/Redux):
const state = { user: { name: "Ada" }, count: 0 };
const next = {
  ...state,
  user: { ...state.user, name: "Grace" }, // new object at EACH changed level
};

console.log(state.user.name); // "Ada" — old state preserved
console.log(state === next);  // false — change is detectable by identity
```

**Explanation:** `structuredClone` is the built-in deep-copy (avoid the old `JSON.parse(JSON.stringify(x))` hack, which drops functions, `undefined`, and Dates). The immutable update pattern — spreading and replacing only the changed path — is fundamental to React: frameworks detect changes by comparing references (`state === next`), so you must create *new* objects rather than mutate old ones.

---

**Next:** [Part 2 — Functions & Scope](02-functions-and-scope.md)
