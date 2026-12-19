# Analysis

## Summary

`calculator-html` is a learning project from 2019: a basic four-function calculator that runs in the browser. It is static (HTML, CSS, JavaScript), has no dependencies and no build step apart from optional SCSS compilation.

## History

| Date | Commit | Change |
|---|---|---|
| 2019-03-17 | e901882, 375e2ce | Repo created, first commit |
| 2019-10-20 | f6913d2, c415c5c | Calculation logic working, `calculator.html` renamed to `index.html` |
| 2019-10-21 | ebd669e, 8fc215c | Design and audio added, design completed |
| 2019-12-06 | 912abc8 | Styles converted to SCSS |

All commits are by asifulmamun (two were made through the GitHub web UI).

## Features

Digits, decimal point, `+ - * /`, percent, equals, clear, backspace, draggable window, click sounds, welcome sound, About button, Facebook page widget, animated background.

## Known issues

Recorded only. No fixes were made.

1. **`eval()` on the display**: `equal()` and `parcent()` run `eval()` on whatever is in the input, which can be typed into freely. It only affects the user's own browser, but any JavaScript typed there runs, and invalid input throws an uncaught error with no message shown.
2. **No error handling**: `5+` then `=` throws a `SyntaxError` in the console; division by zero shows `Infinity`.
3. **Floating point**: results like `0.1+0.2` show `0.30000000000000004`.
4. **Percent**: the `%` button divides the whole expression's result by 100; the `per` argument is unused.
5. **`welcomeStop()` typo**: calls `.puse()` instead of `.pause()`. It is never called, so it has no effect now.
6. **Autoplay**: `onload="welcome()"` is usually blocked by browsers until the user interacts with the page.
7. **No keyboard input** for operators or Enter; only the mouse works for the buttons.
8. **Drag on touch devices**: dragging uses mouse events only, so it does not work on phones.
9. **Remote assets**: background images are hotlinked from Pexels and Pixabay and may break if those URLs change; the page is plain black offline.
10. **Facebook iframe**: loads a third-party widget (and its tracking) on every visit.
11. **CSS typo**: `.width90` sets `font-family: Aril` (should be Arial) and has no closing semicolon.
12. **Unused markup**: `#notice` div is empty and unused.
13. **README** was a two-line stub before this docs pass.

## Secrets and sensitive data

None found. No keys, passwords or personal data are committed. The only personal links are the author's Facebook page and favicon.
