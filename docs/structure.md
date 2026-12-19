# Project structure

```
calculator-html/
├── index.html              Page markup, calculator buttons (inline onclick), <audio> tags, Facebook widget
├── css/
│   ├── style.scss          Source styles (edit this)
│   ├── style.css           Compiled from style.scss, loaded by index.html
│   └── style.css.map       Source map for style.css
├── js/
│   └── theme.js            Calculator logic, drag-to-move, sound helpers
├── media/
│   ├── click.mp3           Digit and operator buttons
│   ├── back.mp3            "<" backspace button
│   ├── delete.mp3          "AC" and "X" buttons
│   ├── equal.mp3           "=" button
│   ├── welcome.mp3         Page load and "About" button
│   └── fav-asifulmamun.png Favicon
├── docs/
│   ├── analysis.md         Behaviour and known issues
│   ├── architecture.md     How the parts fit together
│   ├── structure.md        This file
│   ├── tasks/index.md      Task table
│   ├── plans/index.md      Plan table
│   └── logs/index.md       Work logs (do not read by default)
├── skills/
│   └── task-log-manage/SKILL.md  How to manage tasks and logs
├── AGENTS.md               Main guide for AI agents
├── CLAUDE.md               Points to AGENTS.md
└── README.md               Overview and run steps
```

Not a monorepo: there is one app at the repo root.
