# Architecture

## Overview

A single static page. The browser loads `index.html`, which pulls in `css/style.css` and `js/theme.js`. Nothing is fetched from a backend.

## Parts

### Markup (`index.html`)

- `#notice`: an empty div, unused.
- `#mydiv.calculator`: the calculator window.
  - `#mydivheader`: title bar, used as the drag handle. Its "X" clears the display.
  - `form[name=calculator]` with the `display` input and the button grid.
- `.aboutButton`: plays the welcome sound.
- `.iframe`: Facebook page plugin for the author's page.
- Five `<audio>` elements: `clickSound`, `backSound`, `deleteSound`, `equalSound`, `welcome`.
- `<body onload="welcome()">` tries to play the welcome sound on load.

### Logic (`js/theme.js`)

| Function | Role |
|---|---|
| `insert(x)` | Appends a digit, operator or `.` to the display |
| `back()` | Removes the last character |
| `clean()` | Clears the display |
| `parcent(per)` | `eval(display) / 100` (the `per` argument is ignored) |
| `equal()` | `eval(display)` and shows the result |
| `dragElement(el)` | Makes `#mydiv` draggable from `#mydivheader` (from the W3Schools example) |
| `clickSound()`, `backSound()`, `deleteSound()`, `equalSound()`, `welcome()` | Play the matching `<audio>` |
| `welcomeStop()` | Meant to pause the welcome sound (not called anywhere) |

Data flow: button `onclick` → function in `theme.js` → reads/writes `document.calculator.display.value` → plays a sound.

### Styles (`css/style.scss` → `css/style.css`)

- Body cycles between two remote background photos (Pexels and Pixabay) every 10 seconds with a keyframe animation.
- The calculator is centred with absolute positioning and `transform: translate(-50%, -50%)`, black translucent with green text.
- The header bar has an animated red-to-green gradient.
- The SCSS uses no variables, nesting or mixins; it is plain CSS in a `.scss` file.

## External dependencies

None to install. At runtime the page loads two background images from Pexels and Pixabay and the Facebook page plugin from facebook.com.
