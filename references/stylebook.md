# Stylebook - generated from the stages, not drawn beside them

Once every screen, mode and step has a registry id and every part a `data-ui` name, a stylebook falls out of the
app itself. A hand-drawn stylebook drifts from the app within weeks; one built from the registry cannot, because a
stage missing from the book is a stage missing from the registry, and the guard says so.

## What it is

One page (or folder of pages) with, for each stage in the registry:

1. **The stage card**: id, title, owner folder, and the stage README's "what the person does / doors / ways out".
2. **Screenshots in each state** the stage README names: first entry, filled, empty, error, busy. Taken by the same
   browser walk that tests the stage, at each supported window size, in light and dark if the app has both.
3. **Its parts**: every `data-ui` element in the stage, cropped by its box, with its name, so a designer and a
   developer point at the same thing by the same word.
4. **Tokens used**: colours, type sizes and spacing read from the computed styles of those parts, checked against
   the design tokens file (on a Mixo app, `mixo-app-style`'s `tokens.css`). A value that is not a token is listed
   as a stray - that list is the style debt.

Then one **parts index** across all stages: each shared component (button, panel, field, step header) with every
stage it appears in. That is where inconsistency shows: the same button drawn three ways.

## How to build it

1. Add a `--stylebook` mode to the browser walk (or a small script on the same driver): for each registry stage,
   enter it by its first door, wait for the settled view, screenshot the stage root, then each `data-ui` element.
2. Read `getComputedStyle` for colour, background, font-size, font-weight, padding, radius, border on each part;
   map each value to a token name or mark it stray.
3. Write `stylebook/index.html` (or Markdown) from that data: stage cards, part crops, token table, strays.
4. Commit the generator, not the images (they are rebuilt); or publish the output where the team reads it.

## Guards

- Every registry stage appears in the book; a stage the walk cannot enter fails the build of the book.
- Stray count is printed, and a stray budget can be set (it may only go down).
- The same `data-ui` name never appears in two stages with different looks unless the README says why.

## What it gives people

- Designers review every screen in one place, in every state, without running the app.
- Developers find the code for a picture: the card names the owner folder.
- Reviewers see style drift as a number (strays) and as side-by-side parts, not as a feeling.
