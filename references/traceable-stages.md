# Traceable stages - screens, modes and steps a person can find

The problem: in an app with screens, modes and multi-step flows, the code for "Step 3" is spread over a router, a
reducer, three components and a hook, and the word "Step 3" appears in none of them. A person cannot get from what
they see to the code, or from a bug report to the state that caused it.

The cure is one id per stage, used everywhere.

## 1. The registry

One file, the only place a stage is declared:

```ts
// stages.ts - every screen, mode and step the person can be in. Add a stage HERE first.
export const STAGES = {
  'files':              { title: 'Your files',        owner: 'src/stages/files/' },
  'wizard.step1.rim':   { title: 'Step 1 - Rim',      owner: 'src/stages/wizard/step1-rim/' },
  'wizard.step2.area':  { title: 'Step 2 - Area',     owner: 'src/stages/wizard/step2-area/' },
  'edit.supports':      { title: 'Edit supports',     owner: 'src/stages/edit-supports/' },
} as const;
export type StageId = keyof typeof STAGES;
```

Guard: a test that every `owner` folder exists and has a README, and that every stage folder on disk is in the
registry. A stage nobody registered is the one nobody can find.

## 2. Transitions

```ts
/** Moves the app to another stage. Inputs: target, reason. Side effects: logs one trace line. */
export function goTo(to: StageId, reason: string, carried: 'kept' | 'dropped' | 'none' = 'none') { ... }
```

- All stage changes go through it. A grep for `goTo(` lists every path in the app.
- If the app has a state machine, the allowed `from -> to` pairs are a table, and a test reads the table.
- Destructive exits say what happens to the work (`carried: 'dropped'`), and the UI asks first.

## 3. The trace line

One line per move, structured, readable without tools:

```
[stage] wizard.step2.area -> edit.supports  reason=press:Next  work=kept  t=12.4s
```

Keep the last ~50 in memory and attach them to error reports. A person reading a bug report sees the path the user
took, in stage ids they can grep.

## 4. Handles on screen

- Stage root: `<section data-ui="wizard.step2.area">`.
- Controls: `data-ui="<stage>.<control>"`, e.g. `wizard.step2.area.next`. Unique, stable, never reused for
  something else, never derived from the label (labels get translated and reworded).
- Guard: a test that no two elements share a `data-ui` name, and that tests select by `data-ui` or role, never by
  CSS class or text.

## 5. "Where am I"

A debug flag (`?debug=stages` or a key) draws the current stage id in a corner and outlines `data-ui` elements with
their names on hover. It costs a few lines and turns "the button on the right" into `edit.supports.delete`.

## 6. The walk

A browser test that, for each stage: enters by each door (first entry, re-entry, reload), leaves by each exit
(primary, cancel, back, close, Esc), and asserts on what the screen shows - not only on state. It asserts a fixed
total of checks, so a check that silently stopped running fails the run rather than printing a smaller number.
Picture comparisons allow render noise (count pixels changed past a threshold); byte-equal screenshots break on GPUs.

## 7. Docs per stage

Each stage folder's README:

```md
# wizard.step2.area - Step 2, Area
What the person does: paints where supports may grow.
Doors in: Next from step1.rim; reopen of an unfinished file; Back from step3.
Ways out: Next -> step3 (work kept); Back -> step1 (area kept); close -> files (asks if unsaved).
Files: AreaPanel.tsx (view), areaRules.ts (pure rules + test), useArea.ts (state).
Traps: the brush stroke is not one transaction - erase can leave slivers.
```
