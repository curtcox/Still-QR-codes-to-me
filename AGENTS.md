# Still QR

An offline TypeScript toolkit, CLI and Vite playground for distinctive QR codes that are checked by
real decoders. README.md describes the styles, CLI and library; docs/EXTENDING.md the recipe
contract and custom renderers; docs/ROADMAP.md the collection strategy.

Requires Node.js 22+. A push to `main` runs the `check` workflow, and `Deploy GitHub Pages` builds
`web-dist/`, tests it in Chromium and deploys it to https://curtcox.github.io/Still-QR-codes-to-me/.

| Command | What it does |
|---|---|
| `npm run check` | typecheck, unit tests and build |
| `npm test` | unit tests |
| `npm run test:browser` | Playwright tests of the playground |
| `npm run gallery` | regenerates `examples/generated/` with scan reports |
| `npm run assess` | compares jsQR and ZXing-C++ on every preset |

## Work tracking

Work is tracked in [TASKS.md](TASKS.md), a
[Tasklines](https://github.com/curtcox/todo/blob/v0.2.0/docs/formats/tasklines.md) list:
the only record of what is done, in progress and left.
docs/ROADMAP.md and the research notes in docs/ hold the design; their tasks link to them.
Run the command line as `npx tasklines` (below as `tl`).
Use it instead of editing the list by hand when it can make the change: its edits are read back and refused if anything else would change.

1. At the start, `tl next --who claude` lists what you can do (a hook prints it).
   `tl show REF` explains a task.
2. Before working on a listed task, claim it: `tl start REF --who claude`. Commit
   the claim on its own.
3. Add a note for the next session only when there is something it needs:
   `tl note REF "…"`, one line.
4. Finish with evidence, in the commit with the work: `tl done REF --note "…"`.
   Or give it back with a reason: `tl release REF --who claude --note "…"`. Name
   the task's `^id` in the commit message.
5. New work found along the way: `tl add "Title" [fields]`, with `after:` or
   `needs:` if it waits on something. Don't start it unless asked.

- When the owner answers a decision task in a session, tick it and quote the answer. "Not now"
  is an answer too: `tl defer REF --until DATE`, or `--after NAME` for what it waits for.
- `[/]` means someone is working on it now. When work stops, release it and say what is left.
- Put notes in single quotes, or the shell replaces `$` and backquotes.
- Never tick a task assigned to someone else, or tagged `#external`; add a note
  instead. Tasks needing secrets, dashboards, payment or legal decisions are
  `who:curt`: prepare what can be prepared in code, then say what is left.
- Never use `--force` to get past a refusal without saying why in a note.
- Steps within one session stay in the session's own todo list, not here.
- Never put secrets in the list. Name what is needed: `needs:"npm token"`.
- CI runs `tl check --strict`, so the list must stay free of warnings.
