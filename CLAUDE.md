# Cozé Coffee Club: web demo (OneDrive copy)

Client: Cozé Coffee Club, Maafannu, Malé. Agency: Dheemi Studio LLP. Read `README.md` for what the demo is and `NOTES.md`
for what is real, what is a placeholder, the proposal and the plan for the live build.

## Working here

- Static site, no build step, no server. Open `index.html` or serve the folder with any static server.
- All sample data (menu, prices, hours, members, offers, loyalty rules) lives in `assets/js/store.js`. Bump `VERSION` there
  when the sample data changes.
- Cross-page links name the file (`club/index.html`), because this copy is opened straight from disk. Keep it that way.
- Photos are stand-ins from Tasty Magazine and @cozecoffeeclub (see `CREDITS.md`). Don't add more from outside sources.
- `NOTES.md` and `CREDITS.md` are in the public repo (since 1 Dec 2026) and served on GitHub Pages. Anyone can read them.

## Source of truth

- The git repo is `~/coze-cafe` (GitHub `muaaadh/Coze-Cafe`, GitHub Pages: https://muaaadh.github.io/Coze-Cafe/).
  On a new machine: `gh repo clone muaaadh/Coze-Cafe ~/coze-cafe`. Keep the repo and this OneDrive copy in step;
  a sync from the build machine (`~/.mdm-tools/coze-onedrive-sync.sh --apply`) overwrites this copy.
- Tests live in the repo only (`tests/`), not in this copy.

## Client documents

- Proposals go in the client folder (`../`), never inside `Web`.
- Current proposal: `../CozeCoffeeClub_Proposal.pdf` and `.docx`. Made with the `dheemi-proposal` skill. Details in `NOTES.md`.
- Dheemi logo: `Dheemi/Designs/Logo/` (PNG and SVG, Color / Black / White).
