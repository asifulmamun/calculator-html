# AGENTS.md

Main guide for AI coding agents working on **calculator-html**.

## Project in one line

A static browser calculator: `index.html` + `css/style.scss` (compiled to `css/style.css`) + `js/theme.js` + sounds in `media/`. No build tool, no package manager, no backend.

## Read first

- [docs/analysis.md](docs/analysis.md): behaviour and known issues.
- [docs/architecture.md](docs/architecture.md): how the page works.
- [docs/structure.md](docs/structure.md): file map.
- [docs/tasks/index.md](docs/tasks/index.md): open work.

Do not read `docs/logs/` files by default. Open a log only when `docs/logs/index.md` or a task points to it.

## How to run

Open `index.html` in a browser, or run `python3 -m http.server 8000` in the repo root and open http://localhost:8000.

## Rules

- Keep it dependency free: plain HTML, CSS and vanilla JavaScript.
- Edit styles in `css/style.scss`, then recompile to `css/style.css` (for example `npx sass css/style.scss css/style.css`). Do not hand-edit only the CSS.
- Button handlers are inline `onclick` attributes in `index.html` that call functions in `js/theme.js`. Keep names in both files in sync.
- Sound files live in `media/` and are referenced by `<audio>` ids in `index.html`.
- Test by hand in a browser: digits, each operator, `%`, `=`, `AC`, `<`, dragging and sounds.
- Write docs and comments in English.

## Tasks and logs

Use the skill in [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md):

- Plan larger work in `docs/plans/`.
- Track work in `docs/tasks/index.md` with one file per task.
- When a task is done, write a log in `docs/logs/` and add it to `docs/logs/index.md`.
