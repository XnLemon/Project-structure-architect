# CLI and Library Projects

## Common Goals

- Expose stable APIs, commands, documentation-friendly structure, and predictable packaging.

## Recommended Skeleton

```text
src/
  core/
  cli/
  adapters/
tests/
  unit/
  integration/
examples/
```

For libraries, make public API boundaries obvious. For CLIs, keep command parsing separate from behavior.

## Stack Differences

- Python often uses `src/package_name` and `tests`.
- Node libraries often use `src`, `bin`, and package exports.
- Rust uses `src/lib.rs`, `src/main.rs`, and modules.
- Go uses root package, `cmd/`, and `internal/`.

## Testing Strategy

- Unit test core behavior.
- Golden test CLI output where stable.
- Integration test filesystem/network behavior with temp resources.
- Add API compatibility tests for published libraries.

## Configuration Organization

- Keep packaging metadata at root.
- Keep CLI entrypoint thin.
- Keep examples runnable and small.

## Common Antipatterns

- CLI parser directly containing business logic.
- Public API exposing internal file layout.
- Examples that require private setup.
- Global helper modules with broad responsibilities.
