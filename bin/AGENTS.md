# AGENTS.md

## CLI requirements

- Use `node:fs` and `node:process` only in the CLI layer. Use the shared logic in `src/core/` for CSV parsing and aggregation.
- Treat missing files, unknown column names, and invalid options as errors. On error, write a message to standard error and exit with status `1`.
