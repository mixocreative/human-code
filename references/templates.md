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

## START-HERE.md (repo root)

```md
# Start here
What this is: <one sentence a user would say>.
Run it: `npm install && npm run dev`, then open http://localhost:5173
Check a change: `npm test && npm run build`, then the browser walk (see MAINTAINING.md)
Stages (from `src/stages.ts`):
| Id | What the person does | Folder |
|---|---|---|
Words: docs/glossary.md. Decisions: docs/decisions.md. State: docs/state.md. Recipes: docs/recipes.md.
```

## Recipe (docs/recipes.md)

```md
## Add a stage
1. `src/stages.ts` - add the id, title, owner folder.
2. `src/stages/<id>/` - README (doors, ways out), view, rules + test.
3. `goTo` callers - the doors in.
4. Translations - every new string, every language.
5. The walk - enter by each door, leave by each exit; raise the expected check count.
6. START-HERE stage table.
```

## Decision (docs/decisions.md)

```md
## 2026-11-02 - CI runs on milestones only
Decided by: owner. Why: every push is checked locally with the full set; CI is the milestone receipt.
Rejected: CI on every push (slow, duplicated). Do not change without the owner.
```

## Handoff note

```md
State: <what works now>. In progress: <item>. Next step: <exact command or file>.
Open questions: <each with a recommended answer>. Last check: <date, result>.
```
