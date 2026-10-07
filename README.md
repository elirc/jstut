# Fullstack Fundamentals: JavaScript, Node, TypeScript, React, SQL, C# & .NET

A tutorial for software engineers who want to build real fullstack fluency. Parts 1–5 cover the 25 fundamental JavaScript topics; Parts 6–9 extend the same format to Node.js, TypeScript, React, and SQL; Parts 10–18 form the **advanced track** — one companion file per part with the mid-senior-level material that comes up in interviews and code reviews. Parts 19–23 add the **C#/.NET track**: language and platform fundamentals, their advanced companions, and a `.NET Plus` ecosystem file (Entity Framework, testing libraries, logging, and the rest of what .NET interviews assume). 150 topics total. Each topic includes a definition, practical use cases, and code snippets with explanations.

## How to use this tutorial

Work through the parts in order — later topics build on earlier ones (React leans on closures and immutability; the SQL part ends by wiring queries into Express routes). Run the snippets in a browser console, Node.js REPL, or a scratch file. Don't just read: type the examples out and break them on purpose.

## Table of Contents

### [Part 1 — Core Language](01-core-language.md)
1. Variables & Declarations (`var`, `let`, `const`)
2. Data Types & Type Coercion (`==` vs `===`)
3. Truthy/Falsy & Logical Operators (`&&`, `||`, `??`)
4. Template Literals
5. Value vs Reference (Primitives vs Objects)

### [Part 2 — Functions & Scope](02-functions-and-scope.md)
6. Functions (Declarations, Expressions, Arrow Functions)
7. Scope & Hoisting
8. Closures
9. Higher-Order Functions & Callbacks
10. The `this` Keyword

### [Part 3 — Data Structures](03-data-structures.md)
11. Objects
12. Arrays & Essential Array Methods (`map`, `filter`, `reduce`)
13. Destructuring
14. Spread & Rest Operators
15. JSON & Serialization

### [Part 4 — OOP & Modern JavaScript](04-oop-and-modern-js.md)
16. Prototypes & Prototypal Inheritance
17. Classes
18. Modules (`import` / `export`)
19. Iterators, Generators & Modern Iteration
20. Error Handling

### [Part 5 — Asynchronous JavaScript & the Browser](05-async-and-browser.md)
21. The Event Loop & Asynchronous Model
22. Promises
23. `async` / `await`
24. The Fetch API & HTTP Requests
25. DOM Manipulation & Events

### [Part 6 — Node.js Fundamentals](06-node-fundamentals.md)
26. The Node Runtime & Module Systems (CommonJS vs ESM)
27. npm, `package.json` & Dependencies
28. `process`, Environment Variables & CLI Arguments
29. The File System (`fs/promises`) & `path`
30. EventEmitter
31. Buffers & Streams
32. Building an HTTP Server (`node:http` → Express)
33. Express Middleware & REST API Structure
34. Async Patterns & Error Handling in Node
35. Scripts, Debugging & the Dev Workflow

### [Part 7 — TypeScript Fundamentals](07-typescript-fundamentals.md)
36. Type Annotations & Inference
37. Object Types: `interface` & `type` Aliases
38. Union Types, Literal Types & Narrowing
39. Discriminated Unions — Modeling States
40. Typing Functions
41. Generics
42. Utility Types
43. `any` vs `unknown` vs `never` & Type Assertions
44. `tsconfig`, Strict Mode & the Toolchain
45. TypeScript Meets the Real World: API Data & Third-Party Types

### [Part 8 — React Fundamentals](08-react-fundamentals.md)
46. Components & JSX
47. Props & Composition
48. State with `useState`
49. Rendering Lists & Conditional Rendering
50. Events & Forms (Controlled Components)
51. `useEffect` & Data Fetching
52. Lifting State Up & One-Way Data Flow
53. Context — Sharing Data Without Prop Drilling
54. Custom Hooks
55. `useRef`, Memoization & Rendering Behavior

### [Part 9 — SQL Fundamentals](09-sql-fundamentals.md)
56. SELECT: Querying Data (`WHERE`, `ORDER BY`, `LIMIT`)
57. Schema Design: Tables, Types & Constraints
58. Keys & Relationships (Primary Keys, Foreign Keys)
59. Writing Data: INSERT, UPDATE, DELETE
60. JOINs — Combining Tables
61. Aggregation: GROUP BY & HAVING
62. NULL Semantics
63. Transactions
64. Indexes & Query Performance
65. SQL from Node: Parameterized Queries & Injection

---

## Advanced Track (Mid-Senior Level)

One companion file per part above — common interview material, no exotica.

### [Part 10 — Advanced Core Language](10-advanced-core-language.md) *(companion to Part 1)*
66. Map, Set & Weak Collections
67. Regular Expressions
68. Numbers, Floating Point & BigInt
69. Property Descriptors, Getters/Setters & `Object.freeze`
70. Proxy & Reflect

### [Part 11 — Advanced Functions & Scope](11-advanced-functions-and-scope.md) *(companion to Part 2)*
71. `call`, `apply`, `bind` — and Implementing `bind`
72. Currying & Partial Application
73. Function Composition & Pure Functions
74. Recursion & Memoization
75. Throttle, Debounce & Scheduling Patterns

### [Part 12 — Advanced Data Structures](12-advanced-data-structures.md) *(companion to Part 3)*
76. Sorting Deep Dive
77. Modern Array Methods & Reshaping
78. Object Transformation Patterns
79. Deep Clone & Deep Equality
80. Dates, Times & `Intl`

### [Part 13 — Advanced OOP & Modern JS](13-advanced-oop-and-modern-js.md) *(companion to Part 4)*
81. Composition over Inheritance & Mixins
82. Symbols & Well-Known Symbols
83. Advanced Error Patterns (`cause`, Result pattern)
84. Module Internals: Circular Dependencies & Tree Shaking
85. Memory Management & Common Leaks

### [Part 14 — Advanced Async & Browser](14-advanced-async-and-browser.md) *(companion to Part 5)*
86. Promise Internals: Implement `Promise.all` & Ordering Puzzles
87. Concurrency Control: Limits, Queues & Latest-Wins
88. Cancellation Patterns with AbortController
89. Real-Time: WebSockets, SSE & Polling
90. Web Workers & Rendering Performance

### [Part 15 — Advanced Node.js](15-advanced-node.md) *(companion to Part 6)*
91. Authentication: Sessions vs JWT
92. API Security Essentials
93. Scaling Node: Cluster, Worker Threads & Statelessness
94. Caching Strategies
95. Testing Node Services

### [Part 16 — Advanced TypeScript](16-advanced-typescript.md) *(companion to Part 7)*
96. Mapped Types & Key Remapping
97. Conditional Types & `infer`
98. Template Literal Types
99. `as const`, `satisfies` & Branded Types
100. Function Overloads & Advanced Generics

### [Part 17 — Advanced React](17-advanced-react.md) *(companion to Part 8)*
101. `useReducer` & Complex State
102. Code Splitting, `React.lazy` & Performance Work
103. Error Boundaries & Portals
104. Server State with React Query
105. Testing React

### [Part 18 — Advanced SQL](18-advanced-sql.md) *(companion to Part 9)*
106. Subqueries & CTEs (including Recursive)
107. Window Functions
108. The N+1 Problem & Query Optimization
109. Concurrency: Isolation Levels & Locking
110. Migrations & Zero-Downtime Schema Changes

---

## C# / .NET Track

The same fundamentals → advanced structure, for the C# language and the .NET platform — plus an ecosystem file for the libraries .NET interviews assume.

### [Part 19 — C# Fundamentals](19-csharp-fundamentals.md)
111. The Type System: Value Types vs Reference Types
112. Properties, Object Initializers & Immutability
113. Methods & Parameters: `ref`, `out`, `params`, Optional, Named
114. Strings: Immutability, Interpolation & StringBuilder
115. Collections: `List<T>`, `Dictionary<K,V>` & the Interface Hierarchy
116. LINQ
117. OOP: Interfaces, Inheritance & Polymorphism
118. Generics & Constraints
119. Exception Handling
120. Nullable Reference Types & Null Handling

### [Part 20 — Advanced C#](20-advanced-csharp.md) *(companion to Part 19)*
121. Delegates, Events & Lambdas
122. Records & Pattern Matching
123. Extension Methods, Iterators (`yield`) & Deferred Execution
124. Equality: `==`, `Equals`, `GetHashCode` & `IEquatable<T>`
125. Reflection & Attributes

### [Part 21 — .NET Fundamentals](21-dotnet-fundamentals.md)
126. The Platform: Runtime, SDK & the `dotnet` CLI
127. Solutions, Projects & Layered Structure
128. `Task` & `async`/`await`
129. Dependency Injection
130. Configuration & the Options Pattern
131. ASP.NET Core: Minimal APIs & Controllers
132. The Middleware Pipeline
133. Logging with `ILogger`
134. Resource Management: `IDisposable` & `using`
135. `HttpClient`, JSON & Calling External APIs

### [Part 22 — Advanced .NET](22-advanced-dotnet.md) *(companion to Part 21)*
136. Advanced Async: Cancellation, `WhenAll`, `ValueTask` & `IAsyncEnumerable`
137. Garbage Collection & Memory
138. Threading & Concurrency: `lock`, Concurrent Collections & Channels
139. ASP.NET Core Security: Authentication, Authorization & Background Services
140. Performance & Diagnostics: Caching, Benchmarks & Profiling

### [Part 23 — .NET Plus: The Ecosystem](23-netplus.md)
141. Entity Framework Core: DbContext, Entities & Migrations
142. EF Core Querying & Performance
143. Dapper & the "EF vs Dapper" Question
144. Testing with xUnit
145. Mocking & Assertions: Moq/NSubstitute + FluentAssertions
146. Integration Testing: `WebApplicationFactory` & Testcontainers
147. Structured Logging with Serilog
148. The Supporting Cast: FluentValidation & AutoMapper
149. MediatR, CQRS & Architecture Vocabulary
150. Production Toolkit: Polly, Health Checks & OpenAPI

---

## Beyond the 150 topics: review, practice and interview files

These files reuse the material above rather than adding numbered topics. Open them once the matching part feels solid.

| Files | What they are |
| --- | --- |
| [24](24-javascript-other-angles.md) · [25](25-typescript-other-angles.md) · [26](26-react-other-angles.md) · [27](27-csharp-other-angles.md) · [28](28-dotnet-other-angles.md) | **Other angles**: the same material again as a story, one analogy per concept, and diagrams. Use them when a part did not click the first time. |
| [29](29-javascript-drills.md) · [31](31-typescript-drills.md) · [33](33-react-drills.md) · [35](35-csharp-drills.md) · [37](37-dotnet-drills.md) | **Drills**: many tiny predict-the-output snippets with the answer underneath. In 29, the 49 stated outputs that run offline were re-run on Node 22.16 (2026-10-06) and all match. The two `fetch` drills need a server. |
| [30](30-javascript-workbook.md) · [32](32-typescript-workbook.md) · [34](34-react-workbook.md) · [36](36-csharp-workbook.md) · [38](38-dotnet-workbook.md) | **Workbooks**: build-it exercises (a cart, `groupBy`, a typed state machine, a minimal CRUD API…). |
| [39](39-interview-prep-dotnet-react-azure.md) · [41](41-interview-prep-jd-round-two.md) | Interview prep for one fullstack .NET/React/Azure job description; 41 is the spoken-answer and flashcard follow-up to 39. |
| [40](40-general-swe-interview-questions.md) | General CRUD-web interview questions: HTTP, databases, security. |
| [42](42-csharp-dotnet-basics.md) | C# and .NET from zero (install, first program, anatomy). Read it *before* Part 19 if you have never run `dotnet`. |
| [dotnet-crud-extension/](dotnet-crud-extension/README.md) | Topics 151–170: CRUD APIs in practice and production .NET CRUD. The extension calls them "Part 24" and "Part 25". Those numbers clash with files 24–25 here, so refer to them by folder name. |

## Suggested path

**Weeks 1–2: JavaScript (Parts 1–5)**
- **Days 1–2:** Part 1. These are the gotchas that bite people coming from other languages.
- **Days 3–4:** Part 2. Closures and `this` are the heart of JavaScript — don't rush these.
- **Day 5:** Part 3. You'll use `map`/`filter`/`reduce` and destructuring daily.
- **Days 6–7:** Part 4. Modern syntax and how JS does OOP differently.
- **Days 8–10:** Part 5. Async is where most production bugs live. Master it.

**Weeks 3–4: The fullstack layers (Parts 6–9)**
- **Days 11–13:** Part 6 (Node). Build the Express API from Topics 32–33 as you read.
- **Days 14–16:** Part 7 (TypeScript). Convert your Part 6 API to TS as the exercise.
- **Days 17–20:** Part 8 (React). Build a small frontend against your own API.
- **Days 21–23:** Part 9 (SQL). Replace your in-memory data with Postgres.

By the end you'll have touched every layer of one real project — the capstone suggested at the end of [Part 9](09-sql-fundamentals.md).

**The advanced track (Parts 10–18)** isn't a third sequential phase — read each advanced part when its fundamentals feel solid, or use the track for targeted interview prep. The implement-it-yourself topics (`bind` 71, `memoize` 74, `deepEqual` 79, `Promise.all` 86) and the explain-the-tradeoff topics (sessions vs JWT 91, N+1 108, isolation levels 109, event-loop ordering 86) are the highest-frequency interview questions in the set.

**The C#/.NET track (Parts 19–23)** assumes the JS track's concepts and constantly maps back to them (LINQ ↔ array methods, `Task.WhenAll` ↔ `Promise.all`, DI lifetimes ↔ module scope, EF's `Include` ↔ the N+1 fix), so it reads fastest *after* Parts 1–9. For .NET-focused interview prep, the highest-frequency questions are: DI lifetimes & the captive dependency (129), sync-over-async deadlocks (128/136), `==` vs `Equals` & the `GetHashCode` contract (124), deferred execution in LINQ/EF (116/142), the GC generations story (137), and the EF vs Dapper trade-off (143).
