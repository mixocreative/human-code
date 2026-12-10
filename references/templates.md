# Templates

## Size-debt entry (docs/size-debt.md)

```md
## `src/App.tsx` - 1,240 lines. Not cut.
Why not now: the remaining blocks share 30+ bindings; moving one would be a hub (rule 1).
Next cut: when a second screen needs the build queue, `useBuildQueue` moves out first.
Last checked: 2026-12-10.
```

## Folder README

```md
# src/plate/ - arranging models on the build plate
Start here: `arrange.ts` (pure, tested), then `usePlate.ts` (state).
| File | Job |
|---|---|
| arrange.ts | where each model goes; no React |
| usePlate.ts | holds the plate, calls arrange on change |
Traps: positions are in millimetres; the viewer works in metres.
```

## Complex function header

```ts
/**
 * Picks the print angle with the fewest supports that still passes every rule.
 * Inputs: mesh, rules. Output: angle in degrees, or null if none passes.
 * Side effects: none. Slow (~1 s on a full arch): call from a worker.
 */
```

## Commit message

```
<type>(<area>): what changed, in the reader's words

Why it changed, and the trap it avoids.
- what moved where
- what guards it (test id), seen failing without the fix
Docs updated: <files>. Not done: <what, and why>.
```
