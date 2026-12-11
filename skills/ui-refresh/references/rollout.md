# Rollout and final check

## Split the screens

After the foundation is approved, group the remaining screens so that **no
two groups touch the same file**. Group by area of the app (entry and frame,
account, lists, preferences…), and give shared non-`ui/` components to exactly one
group. Write the groups down with their file lists before starting.

Each group's worker:

1. Replaces hand-styled cards, buttons, inputs and empty states with the
   shared pieces from the foundation.
2. Removes hard-coded colours in favour of tokens.
3. Reworks spacing and layout only as far as the chosen style asks
   (see the style file), keeping the guardrails.
4. Runs the tests that cover its files and the typecheck.
5. Does not commit; the main session reviews and commits each group.

If the tooling can run workers in parallel, run the groups at once and pass
each worker: the style file, the guardrails reference, the foundation's token and component names, and its
own file list. Without one, do the groups one after another.

## Whole-branch check

1. Run every check recorded in recon (tests, typecheck, lint, build). Compare
   against the starting results: no new failures.
2. Search the app source folders for leftovers: the old brand hex values,
   the old shadow classes, `bg-white` and `text-black`. Each remaining hit
   is either justified (print, a QR code) or fixed.
3. Start the app and look at the main screens in light and dark, at 375px and
   desktop width for web, and in a simulator or device for mobile when one is
   available. Tab through one form to see focus. Turn on reduced motion once.
4. Print preview one printable page if the app has any.
5. Commit on the branch with a message that names the style.

## Final report

- The style and palette, and the branch name.
- What changed: tokens, shared pieces, screen groups.
- Screenshots of 3–5 main screens, light and dark.
- Anything not verified (for example, no simulator available) and any check
  that failed before the work started.
