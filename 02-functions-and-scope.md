# Part 2 — Functions & Scope

---

## 6. Functions (Declarations, Expressions, Arrow Functions)

### Definition

Functions are **first-class values** in JavaScript: they can be assigned to variables, passed as arguments, returned from other functions, and stored in data structures. There are three main syntaxes — function declarations, function expressions, and arrow functions — which differ in hoisting behavior and how they treat `this`.

### Use case 1: the three forms

```js
// 1. Function declaration — hoisted, callable before its definition
function add(a, b) {
  return a + b;
}

// 2. Function expression — a function assigned to a variable
const subtract = function (a, b) {
  return a - b;
};

// 3. Arrow function — terse, no own `this`
const multiply = (a, b) => a * b;          // implicit return (no braces)
const divide = (a, b) => {
  if (b === 0) throw new Error("÷0");
  return a / b;                             // explicit return needed with braces
};
```

**Explanation:** Declarations are hoisted (usable anywhere in their scope); expressions and arrows are not. Arrow functions with a single expression body return it implicitly — `(a, b) => a * b` — but once you add `{ }` you need an explicit `return`. Gotcha: to implicitly return an object literal, wrap it in parens: `() => ({ id: 1 })`.

### Use case 2: default, rest parameters, and arrows as callbacks

```js
function connect(host, port = 5432, ...flags) {
  console.log(host, port, flags);
}
connect("db.local");                  // "db.local" 5432 []
connect("db.local", 6543, "-v", "-x"); // "db.local" 6543 ["-v", "-x"]

// Arrows shine as inline callbacks:
const nums = [1, 2, 3, 4];
const doubled = nums.map(n => n * 2);          // [2, 4, 6, 8]
const evens = nums.filter(n => n % 2 === 0);   // [2, 4]
```

**Explanation:** Default parameters (`port = 5432`) apply when the argument is `undefined`. Rest parameters (`...flags`) gather remaining arguments into a real array. Arrow functions make inline callbacks readable — this is their primary day-to-day use.

### Use case 3: when NOT to use an arrow function

```js
const counter = {
  count: 0,
  // ❌ arrow: `this` is NOT counter — arrows have no own `this`
  brokenIncrement: () => { this.count++; },
  // ✅ method shorthand: `this` is counter when called as counter.increment()
  increment() { this.count++; },
};

counter.increment();
console.log(counter.count); // 1
```

**Explanation:** Arrow functions don't get their own `this` — they inherit it from the surrounding scope (here, the module, not the object). Use regular methods for object behavior and arrows for callbacks. This is covered in depth in Topic 10.

---

## 7. Scope & Hoisting

### Definition

**Scope** determines where a variable is visible. JavaScript has global scope, **function scope**, and (since ES2015) **block scope** (`{ }`). Scopes nest: inner scopes can read outer variables (lexical scoping). **Hoisting** is the engine's behavior of registering declarations before executing code — function declarations are fully hoisted; `let`/`const` are hoisted but unusable until their declaration line (the "temporal dead zone"); `var` is hoisted and initialized to `undefined`.

### Use case 1: lexical (nested) scope

```js
const appName = "Inventory";          // module/global scope

function makeReport() {
  const date = "2026-06-11";          // function scope

  if (true) {
    const status = "OK";              // block scope
    console.log(appName, date, status); // ✅ inner sees ALL outer scopes
  }

  // console.log(status);             // ❌ ReferenceError — block-scoped
}
```

**Explanation:** Variable lookup walks outward: block → function → module/global, stopping at the first match. This "lexical" structure is fixed by where code is *written*, not where it's *called* — which is the foundation closures (Topic 8) build on.

### Use case 2: hoisting in action

```js
sayHi();                       // ✅ "Hi!" — declarations are fully hoisted
function sayHi() { console.log("Hi!"); }

console.log(a);                // undefined — var hoisted, initialized to undefined
var a = 1;

console.log(b);                // ❌ ReferenceError — temporal dead zone
let b = 2;
```

**Explanation:** Function declarations can be called before they appear — handy for organizing files with the main logic at top and helpers below. `var`'s silent `undefined` hides bugs; `let`/`const` throwing instead is a *feature*: you find the mistake immediately.

### Use case 3: shadowing and the case for small scopes

```js
const config = { mode: "prod" };

function load(config) {        // parameter SHADOWS the outer config
  console.log(config.mode);    // refers to the parameter, not the outer one
}
load({ mode: "dev" });         // "dev"

// IIFE — old-school scope isolation you'll still see in legacy code:
(function () {
  var private = "hidden from global scope";
})();
```

**Explanation:** An inner declaration with the same name *shadows* the outer one — legal, but a common source of confusion; most linters warn about it. The IIFE ("immediately invoked function expression") was how pre-2015 code created private scope; today ES modules and block scope have replaced it, but you'll recognize it in older codebases.

---

## 8. Closures

### Definition

A **closure** is a function that retains access to the variables of the scope where it was *created*, even after that scope has finished executing. Every function in JavaScript forms a closure. It's the language's most powerful feature: it enables private state, factories, callbacks that "remember" context, and most async patterns.

### Use case 1: private state

```js
function createCounter() {
  let count = 0;                       // private — unreachable from outside
  return {
    increment: () => ++count,
    decrement: () => --count,
    value: () => count,
  };
}

const counter = createCounter();
counter.increment();
counter.increment();
console.log(counter.value());  // 2
console.log(counter.count);    // undefined — no way to touch count directly

const other = createCounter(); // completely independent state
console.log(other.value());    // 0
```

**Explanation:** `count` lives in `createCounter`'s scope, which "should" be gone after the function returns — but the three returned functions close over it, keeping it alive. Nothing outside can read or write `count` except through those functions: true encapsulation without classes. Each call to `createCounter()` creates a fresh, independent scope.

### Use case 2: function factories / partial application

```js
function makeUrlBuilder(baseUrl) {
  return (path) => `${baseUrl}/${path}`;
}

const api = makeUrlBuilder("https://api.example.com/v2");
const cdn = makeUrlBuilder("https://cdn.example.com");

api("users/42");   // "https://api.example.com/v2/users/42"
cdn("logo.png");   // "https://cdn.example.com/logo.png"
```

**Explanation:** The returned arrow function remembers *its own* `baseUrl` forever. Factories like this let you configure behavior once and reuse it everywhere — a lightweight alternative to classes for single-method objects.

### Use case 3: debounce — a real production utility

```js
function debounce(fn, delayMs) {
  let timerId;                          // shared across all calls via closure
  return (...args) => {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn(...args), delayMs);
  };
}

const onSearchInput = debounce((text) => {
  console.log("Searching for:", text); // expensive API call goes here
}, 300);

// User types "cat" quickly: 3 calls, but only ONE search fires, 300ms after the last keystroke
onSearchInput("c");
onSearchInput("ca");
onSearchInput("cat");
```

**Explanation:** `timerId` persists between calls because the returned function closes over it. Each new call cancels the pending timer and starts a new one, so `fn` only runs after the calls stop. Debouncing search boxes, resize handlers, and autosave is an everyday frontend task — and it's pure closure.

---

## 9. Higher-Order Functions & Callbacks

### Definition

A **higher-order function** (HOF) is a function that takes a function as an argument, returns a function, or both. A **callback** is the function you pass in. This is JavaScript's dominant style for customizing behavior — array methods, event handlers, timers, and middleware are all HOFs.

### Use case 1: the array method trio (preview of Topic 12)

```js
const orders = [
  { id: 1, total: 50, status: "paid" },
  { id: 2, total: 30, status: "pending" },
  { id: 3, total: 120, status: "paid" },
];

const paidTotals = orders
  .filter(o => o.status === "paid")   // HOF: filter decides WHICH, callback decides HOW
  .map(o => o.total);                  // [50, 120]
```

**Explanation:** `filter` owns the looping machinery; your callback supplies only the decision logic. This separation — "the HOF handles the *how*, the callback handles the *what*" — is the core idea. Compare to writing the `for` loop, the `if`, and the `push` by hand every time.

### Use case 2: callbacks for "run this later" (events & timers)

```js
setTimeout(() => console.log("3 seconds passed"), 3000);

document.querySelector("#save")?.addEventListener("click", (event) => {
  console.log("Save clicked", event.target);
});
```

**Explanation:** You can't *call* code at a future moment — but you can hand the runtime a function and let *it* call you back when the time comes or the event fires. This inversion ("don't call us, we'll call you") is the basis of all asynchronous JavaScript (Part 5).

### Use case 3: writing your own HOF — a timing wrapper

```js
function withTiming(fn) {
  return (...args) => {
    const start = performance.now();
    const result = fn(...args);
    console.log(`${fn.name} took ${(performance.now() - start).toFixed(1)}ms`);
    return result;
  };
}

const slowSum = (n) => {
  let s = 0;
  for (let i = 0; i < n; i++) s += i;
  return s;
};

const timedSum = withTiming(slowSum);
timedSum(10_000_000);   // logs "slowSum took 8.2ms", returns the sum
```

**Explanation:** `withTiming` takes a function and returns an enhanced version with identical behavior plus logging — without touching the original. This wrapper/decorator pattern powers logging, caching (memoization), retries, and authorization checks in real codebases. Express middleware and React higher-order components are the same idea at framework scale.

---

## 10. The `this` Keyword

### Definition

`this` is a special value determined by **how a function is called**, not where it's defined (with one exception: arrow functions, which inherit `this` from their enclosing scope). The four binding rules, in order of precedence: (1) `new` — `this` is the newly created object; (2) explicit — `call`/`apply`/`bind` set it directly; (3) implicit — `obj.method()` sets it to `obj`; (4) default — `undefined` in strict mode, the global object otherwise.

### Use case 1: method calls — the common case

```js
const account = {
  owner: "Ada",
  balance: 100,
  deposit(amount) {
    this.balance += amount;        // `this` === account, because of HOW it's called
    return this.balance;
  },
};

account.deposit(50);               // 150 — called AS a method: this = account
```

**Explanation:** In `account.deposit(50)`, the object left of the dot becomes `this`. This is rule 3 (implicit binding) and covers most everyday code.

### Use case 2: losing `this` — and fixing it

```js
const detached = account.deposit;
// detached(50);                   // ❌ TypeError — this is undefined (strict mode)

// Fix 1: bind creates a permanently-bound copy
const boundDeposit = account.deposit.bind(account);
boundDeposit(50);                  // ✅ works anywhere

// Fix 2: wrap in an arrow so the call stays a method call
setTimeout(() => account.deposit(10), 100);  // ✅
// setTimeout(account.deposit, 100);          // ❌ classic bug — detached again
```

**Explanation:** Assigning a method to a variable (or passing it as a callback) *detaches* it — the call site no longer has `obj.` before it, so `this` is lost. This is the #1 `this` bug in real code, especially with event handlers and timers. `bind` or an arrow wrapper restores the connection.

### Use case 3: arrows inherit `this` — the modern solution

```js
class Ticker {
  constructor() {
    this.seconds = 0;
  }
  start() {
    // ❌ a regular function here would get its own (wrong) `this`
    setInterval(() => {
      this.seconds++;              // ✅ arrow inherits `this` from start() → the Ticker
      console.log(this.seconds);
    }, 1000);
  }
}
new Ticker().start();              // 1, 2, 3, ...
```

**Explanation:** Arrow functions have no `this` of their own; they use the `this` of the scope where they were written — here, the `start` method, where `this` is the Ticker instance. This is why arrows are the default choice for callbacks *inside* methods, and why they're wrong *as* methods (Topic 6, use case 3). The two facts are the same fact.

---

**Next:** [Part 3 — Data Structures](03-data-structures.md)
