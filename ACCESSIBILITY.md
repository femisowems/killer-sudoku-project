# Accessibility

Killer Sudoku should be playable and understandable by as many people as
possible, including players who use a keyboard, a screen reader, zoom, or
reduced-motion settings. This document describes what we aim for, what we
know is imperfect, and how to report a barrier.

## Our aim

We aim to follow the Web Content Accessibility Guidelines (WCAG) 2.2 at
level AA as a design target. **This project has not been formally audited
and we do not claim WCAG conformance.** Accessibility here is ongoing work,
not a finished state.

## What we try to do

- **Keyboard play:** the board and controls should be reachable and operable
  by keyboard, with a visible focus indicator, so a puzzle can be played
  without a pointer.
- **Readable cages:** cage borders and cage-sum labels should stay legible at
  small sizes and under browser zoom, and colour should not be the only way
  conflicts, selections, or cage boundaries are communicated.
- **Text alternatives:** meaningful images and icons should have text
  alternatives; purely decorative elements should be hidden from assistive
  technology.
- **Motion:** animations should respect `prefers-reduced-motion` where
  practical.
- **Contrast:** text, numbers, notes (candidates), and cage sums should meet
  AA contrast against their backgrounds in every theme.

## Known limitations

We are honest about the gaps rather than claiming they are solved:

- A 9×9 Killer Sudoku grid with dashed cages, small cage-sum labels, and
  candidate notes is inherently dense. Screen-reader play of the full board
  is likely to be cumbersome today, and cage structure may not be announced
  as clearly as it should be.
- Some themes and highlight states may not meet AA contrast in every state
  (selected, conflict, notes mode).
- Touch targets for individual cells are small on narrow screens.
- Not every modal and menu has been verified for focus trapping, focus
  return, and screen-reader announcements.

If any of these block you from playing, that is a bug we want to hear about.

## Reporting an accessibility barrier

Open a GitHub issue describing:

- What you were trying to do (for example, enter a number, read a cage sum,
  start a new game).
- What happened instead.
- Your browser, device, and any assistive technology you use.

Please do not include passwords, tokens, or private account data in reports.
Accessibility fixes are welcome as pull requests — see
[CONTRIBUTING.md](CONTRIBUTING.md).
