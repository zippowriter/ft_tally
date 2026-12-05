# AGENTS.md

## Core requirements

- Do not use `for`, `for...in`, `for...of`, `while`, or `do...while`. Use array methods such as `map`, `filter`, `reduce`, and `forEach` for iteration.
- Use only standard ECMAScript APIs. Do not reference environment-specific APIs such as `process`, `fs`, `document`, or `window`. Use the same core in Node.js and in the browser.
- Avoid implicit type coercion in type inference.
- Keep internal query state in closures. Do not use `class`. Each method must return a new query without mutating the original query or `rows`.
