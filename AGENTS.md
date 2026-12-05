# AGENTS.md

## Assignment requirements

After changing implementation code or tests, review the test results and verify that the diff complies with the applicable requirements.

### Project-wide requirements

- Target an LTS release of Node.js v22 or later. Ensure the browser app works in the latest version of Chrome or Firefox.
- Use ES modules exclusively and set `"type": "module"` in `package.json`. Do not use `require`.
- Do not use external packages, bundlers, or transpilers. Omit `dependencies` and `devDependencies` from `package.json`.
- Do not use `var`, `==`, `!=`, global variables, or module-level `let` bindings that are reassigned.
- Limit each function to 30 lines.
- Catch input-related errors to prevent uncaught exceptions from terminating the program.
- Keep the required submission files at their designated paths. Exclude the local static file server from the submission.

## Directory-specific requirements

Before editing, read the `AGENTS.md` that applies to each path you will change, even when starting from the repository root. If you are changing multiple directories, review the requirements for each one.

- [Core requirements](src/core/AGENTS.md)
- [CLI requirements](bin/AGENTS.md)
- [Web requirements](web/AGENTS.md)
- [Test requirements](test/AGENTS.md)
