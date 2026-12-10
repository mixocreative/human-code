---
name: human-code
description: Use when writing, refactoring, reviewing or finishing code that people must be able to read, edit, audit and maintain - "make it modular", "human readable", "human editable", "maintainable", "clean up the codebase", "split this file", "where is this screen in the code", "I can't find which step does X", "make the steps traceable", "name the screens", "build a stylebook", "style guide from the app", "modular components", "reusable components", "onboarding", "start here", "glossary", "decision log", "handoff", or at the end of any coding task (the done check). Covers module boundaries (jobs, not hubs), comments that name traps, size debt, docs that move with code, guard tests, reviewable commits, and making every screen, mode and step of an app findable and traceable by a human, in the code, on screen and in logs.
---

# human-code

Code is read far more often than it is written, and more and more of it is written by agents for people who must
still own it. This skill keeps a codebase one a **person** can open, find their way in, change safely and audit.

**The last step of every task:** the code is modular and readable, the comments are written, every affected doc
is updated, the guards pass, and the work is committed in reviewable pieces (and pushed, where the project pushes).
That is part of the task, not a polish pass for later.

## 1. The ten rules, in the order the decisions come up

1. **A module is clean when its output is narrower than its input.** Before extracting, count what must be handed
   in against what comes back. A module that needs nearly as much as it returns is a *hub*, not a job; moving it
   makes the code worse while looking like progress. Extract jobs, not hubs.
2. **Pure before stateful.** Derived values and rules that need no framework go in a plain module and get a plain
   test. An extraction that buys a test for an untested rule beats one that only shortens a file.
3. **One job per module, said in its first line.** A folder gets a README map once it passes ~20 files.
4. **Comments say WHY and name the trap.** Never restate the code. Put the comment where the mistake would be
   made, so the next person meets it before making it. Keep and update comments that are still true.
5. **Size makes you look; it is never the reason.** Past ~600 lines, record the file as debt with its next cut
   written down. Take the cut when a **second consumer** appears, or when a routine change makes you read
   unrelated code. A line-count rule produces hubs and counts comments and tables as if they were logic.
6. **Docs move with the code, in the same commit** - the folder README, the design doc, the handoff.
7. **Guard tests, not good intentions.** A rule worth keeping gets a check that fails when it is broken, and that
   check is shown to fail once with the rule removed (otherwise it may pass vacuously).
8. **Debt not taken is written down with the reason.** Silence about a known rough edge is how it stops being known.
9. **Commit by explicit path, in pieces a person can review.** A new pure module and the rewiring that uses it are
   two commits. Each commit builds on its own.
10. **Layers, names, surgical edits, no leftovers.** UI, logic/state and engine/data in separate files, grouped by
    feature or screen. Verb-noun names. A short header on any complex function: inputs, outputs, side effects.
    Patch the lines that change; never rewrite a file without need. Delete dead code, unused imports and debug
    logs before finishing.

## 2. Screens, modes and steps a human can target and trace

Apps with screens, modes, wizards or steps are where people get lost: "which code draws Step 3?", "why did it jump
back?", "what was the app doing when it broke?". Make every stage **named once and findable everywhere**:

1. **One registry of stages.** Every screen, mode and step has a stable id (`edit.supports`, `wizard.step3.area`)
   declared in ONE file, with its human title and the folder that owns it. Code, tests, logs and docs use the id,
   never a copy of the title.
2. **One folder per stage** once it has more than one file, named by its id. Its README says: what the person does
   here, the doors in, the ways out, and what each way out does to their work.
3. **Stable handles on screen.** Every stage root and every control carries a stable attribute
   (`data-ui="edit.supports.next"`), unique and never reused. Tests, automation, bug reports and humans in devtools
   all target the same name. Changing a label never breaks a test.
4. **Transitions are data, not scattered calls.** Moves between stages go through one function or state machine
   (`goTo(stage, reason)`), so the allowed paths can be listed, tested and drawn.
5. **Every transition leaves a trace.** One structured log line per move: from, to, reason, and the work carried or
   dropped. A person can read the last N moves after a failure without a debugger.
6. **A visible "where am I".** A debug toggle (query flag or key) shows the current stage id and its `data-ui` names
   on screen, so a person can point at a thing and say its name.
7. **A test walks every stage.** A browser walk enters each stage by its door and leaves by each exit, asserts on
   the screen, and counts its checks so one that silently stops running fails the run.

`references/traceable-stages.md` has the details, a registry shape, the log line format and the walk's count guard.

**A stylebook falls out of this.** With every stage registered and every part named, a generator can enter each
stage, screenshot it in each state, crop each `data-ui` part, and read its computed styles against the design tokens:
one page per stage, a parts index across stages, and a count of stray values that are not tokens. It cannot drift,
because it is built from the app. `references/stylebook.md` says how.

## 2b. Components: modular wherever a part repeats

Every visible part that appears in more than one place is ONE component, in one file, used everywhere it appears.
This is the UI form of rule 1, and it has the same limit: a component is worth extracting when it is a **job**
(a button, a step header, a field with its label and error, a panel) whose props are fewer than what it hides.

1. **Shared parts live in one place** (`src/ui/` or `components/shared/`), one component per file, the file named
   after the component, its first line saying what it draws and when to use it.
2. **Stage-only parts stay in the stage folder.** Promote one to shared when a **second stage** uses it - not before.
3. **Looks come from tokens, never literals.** A component reads colours, sizes and spacing from the design tokens;
   a guard test fails on a colour literal or inline style in a view file.
4. **Logic out of views.** A component draws; rules it needs live in a plain module with a test; state lives in a
   hook or store. A view file that does arithmetic or talks to an engine has two jobs.
5. **Each component has a `data-ui` root and its states** (default, hover, disabled, busy, error) so the stylebook
   shows them all and a test can reach each.
6. **The stylebook's parts index is the extraction list.** The same part drawn three ways across stages is three
   components that should be one; the stray-token count says which one drifted.
7. **Do not wrap for the sake of it.** A wrapper that only renames a library component, or a component with a prop
   for every case of every caller (a hub), is worse than the plain markup. Record a refused extraction as debt.

Done check addition: no new repeated markup that should be a shared component, and no shared component with a
literal style.

## 2c. Easy to own: what a newcomer needs on day one

Sixteen small habits that turn "only its author can change it" into "anyone can". Templates for the starred ones
are in `references/templates.md`; `references/ownership.md` has the rest in detail.

**Finding your way**
1. **START-HERE page\*** at the root: what the app does, the stage list with owner folders, how to run it, how to
   check a change. A newcomer is useful in ten minutes.
2. **Glossary\*:** one word per act and per object, the same in UI, code and docs; engine words never on screen.
   One act with three names (Paint / Mark / Draw) costs every reader a guess.
3. **How-to-change-X recipes\*:** add a stage, a setting, a translated string, a test - each naming every file the
   change must touch. Most breakage is a change that missed one place.
4. **Decision log\*:** what was decided, why, by whom, when, and what was rejected. Stops people "fixing" a choice
   that was deliberate.
5. **Handoff note\*:** current state, in-progress item, exact next step, open questions - kept current at each
   milestone, so a person or agent can pick up mid-task.

**Trusting what you read**
6. **Numbers live in code, not prose.** A doc points at where a count is defined; a copied number goes stale.
7. **Units in names:** `gapMm`, `timeoutMs`, never bare `gap`. Every tunable setting in one documented place.
8. **Generated files say so:** a header naming the source and the regenerate command, so nobody hand-edits output.
9. **Dependency rationale:** why each unusual dependency is here and what would replace it.

**Changing safely**
10. **Actionable messages:** every error or refusal says what happened, what was kept or lost, and what to do
    next - naming only controls that are on that screen.
11. **State ownership map\*:** for each piece of mutable state, who owns it, where it persists, when it resets. Most
    lost work is state nobody knew was shared.
12. **Boundary contracts:** for each API, worker and storage format: inputs, outputs, errors, version rules.
13. **Saved-data fixtures:** keep files saved by older versions and test they still open; a format change must never
    strand a user's work.
14. **Workflow fixtures:** small realistic inputs with expected results, so behaviour is checked, not just screens.
15. **Recovery contracts:** what retry, cancel and resume do for long work, and what each does to the user's data.
16. **Feature flags with an owner and an end:** each flag names who removes it and when; a flag past its end is debt.

## 3. Procedure

1. **Before changing code:** find the stage or module by its id or map; read the folder README first.
2. **Before extracting:** apply rule 1 (count in vs out). Record a refused cut in the size-debt file with why.
3. **While changing:** surgical edits; comments at the traps; stage ids and `data-ui` names for anything new.
4. **Done check** (all must be true before you say done):
   - [ ] each touched module still has one job, stated in its first line
   - [ ] new rules have a guard, seen failing once without the rule
   - [ ] new stages are in the registry, with a folder README and `data-ui` names
   - [ ] every doc that describes the changed behaviour is updated in the same commit
   - [ ] no dead code, unused imports or debug logs left
   - [ ] each commit builds and tests on its own (`scripts/commits-check.mjs`)
   - [ ] large files touched are in the size-debt file with their next cut
   - [ ] no new repeated markup that should be a shared component, no literal style in a shared component
   - [ ] new words are in the glossary; new settings carry their unit and live with the others
   - [ ] a decision that looks wrong but is deliberate is in the decision log
   - [ ] no number copied into prose that the code defines (point at the code instead)
   - [ ] the handoff note says the current state and the exact next step

## 4. Tools in this skill

- `scripts/commits-check.mjs` - runs a command (default `npm run build`) on every unpushed commit in a scratch
  worktree, so no commit in a push is broken on its own.
- `scripts/folder-maps.mjs` - lists source folders past N files (default 20) that have no README.
- `references/ownership.md` - glossary, settings, state map, contracts, fixtures, flags in detail.
- `references/stylebook.md` - a stylebook generated from the stage registry and `data-ui` parts.
- `references/templates.md` - size-debt entry, folder README, stage README, commit message.
- `references/traceable-stages.md` - the stage method in full.

## 5. With other skills

A companion of `cia` (integrity audits) and `cia-ux` (UX flow cells): they find what is broken; this keeps the code
a person can fix. On a Mixo app, UI follows `mixo-app-style`.
