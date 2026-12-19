# calculator-html

A small browser calculator built with plain HTML, CSS (written in SCSS) and JavaScript. It has a draggable window, an animated background, button sounds and a welcome sound. There is no build step and no server code.

## Who made it and when

- Author: **asifulmamun** (Al Mamun), the repository owner.
- Started: 17 March 2019 (first commit).
- Calculation logic finished: 20 October 2019.
- Design and audio added: 21 October 2019.
- Last change: 6 December 2019 (CSS converted to SCSS).
- 7 commits in total, all by the author.

## What it does

- Buttons for digits 0 to 9, decimal point, `+ - * /`, `%`, `=`, `AC` (clear) and `<` (backspace).
- The display can also be typed into directly.
- `=` evaluates the expression with JavaScript `eval()`.
- `%` divides the current result by 100.
- The calculator window can be dragged by its header bar.
- Each button plays a short sound from `media/`.
- An **About** button plays the welcome sound.
- A Facebook page widget is embedded at the bottom left.

## How to open and run

You need only a web browser. No install, no Node, no PHP.

1. Get the code:
   ```bash
   git clone https://github.com/asifulmamun/calculator-html.git
   cd calculator-html
   ```
   Or download the ZIP from GitHub and unzip it.
2. Open `index.html` in a browser (double-click it, or drag it into a browser window).
3. Optional, to avoid browser limits on local files and audio, serve the folder:
   ```bash
   python3 -m http.server 8000
   ```
   Then open http://localhost:8000 in the browser.
4. Click any button to calculate. Drag the "Calculator" title bar to move the window.

Note: the background images and the Facebook widget load from the internet, so they only show when you are online. Browsers usually block sound until you click on the page once.

## Editing the styles

`css/style.css` is compiled from `css/style.scss`. If you change the SCSS, recompile it, for example:

```bash
npx sass css/style.scss css/style.css
```

## Project docs

- [docs/analysis.md](docs/analysis.md): what the code does and known issues.
- [docs/architecture.md](docs/architecture.md): how the parts fit together.
- [docs/structure.md](docs/structure.md): every file and folder.
- [AGENTS.md](AGENTS.md): guide for AI coding agents.
