# Big Picture

Year chapters, a few priorities with one small step each, and a look back. Single-file PWA at the repo root.

Live: https://bengalebg23.github.io/BigPicture/

## How Ben works
- Ben works from his phone. He asks for changes in chat and Claude pushes them straight to `main`. No local build, no pull-request review.
- Pushing to `main` deploys via GitHub Pages within a minute or two.
- The repo is **public**. Never commit secrets or personal data (his plan, job search, family details). The app starts empty; data lives in Firebase behind sign-in.

## Every release
- Bump `VERSION` in `index.html` and `CACHE` in `sw.js` together.
- Keep `HANDOFF.md` up to date (version, what changed, open threads).
- After pushing, give Ben the live URL and the new version number.

## Code rules
- Keep HTML, CSS and JS in `index.html`. No build step, bundler or npm packages.
- Pin exact CDN versions.
- Self-review before pushing: duplicate `const`/`let` in one scope, shadowing in loops, unclosed template literals, undefined references.
- Defer re-renders triggered inside click handlers with `setTimeout(..., 0)`.
- Surface Firebase errors (toast + menu), never swallow them.
- UK English in user-facing text.
- Never let a fresh or cleared device overwrite cloud data on first load.

See `HANDOFF.md` for the data model and sync rules.
