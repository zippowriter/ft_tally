# AGENTS.md

## Web requirements

- Use DOM APIs and `File` only in the web layer. Load `app.js` with `<script type="module">` and import the modules from `src/core/` directly without modifying them.
- Insert CSV values into the DOM with `textContent`. Do not use `innerHTML`.
- Handle table header clicks through event delegation, using exactly one listener on the table.
- Display parsing errors and other errors on the page. Prevent uncaught exceptions from reaching the console.
