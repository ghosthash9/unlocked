# CLAUDE.md

Guidance for Claude Code (and contributors) working on this repository.

## Project

GhostHash / Freedom-web is a static web interface served to the PlayStation 4's
own browser. The pages are plain static files; nothing is installed on the
console. The repository bundles a WebKit exploit chain and homebrew-enabler
payloads alongside the UI that launches them.

## Working boundary — read before editing

This repository has two clearly separated halves. Keep work inside the first.

**Independent components (safe to maintain):**
`index.html`, `style.css`, `lock.css`, `README.md`, `serve.sh`,
`make-manifest.sh`, `_headers`, and `tests/`.

**Exploit chain and payloads (do NOT modify, and do NOT change their
behaviour or make them more effective/reliable):**
`launch.js`, `jb.html`, `jb.js`, `core.js`, `mem.js`, `int64.js`,
`ghosthash.js`, `ps4_offsets.js`, `hen.bin`, `goldhen.bin`, and every
`patchset-*.bin`. Also leave `cache.appcache` (regenerate it only with the
project's own `make-manifest.sh`, never by hand). Analysis and explanation of
these files is fine; functional changes are not.

## Compatibility constraints

The target is the PS4's **old WebKit**. Do not introduce modern APIs without
proven support, frameworks, external dependencies, or anything that needs the
internet, and do not change the project's load sequence. `:has()` is not
supported and is used only as progressive enhancement; keep that pattern.
AppCache (`manifest="cache.appcache"`) is deprecated in modern browsers but
required here — keep it.

## Working rules

- Back up files before editing; show the full diff; confirm only intended files
  changed (`git status --porcelain`).
- Do not commit or deploy without the maintainer's explicit approval.
- The stable reference copy kept outside this repo must never be modified.

## Commands

```sh
./serve.sh                       # serve to the console (port 8000; GHOSTHASH_PORT=8080)
./make-manifest.sh               # regenerate the UI-only offline cache (cache.appcache)
python3 tests/test_independent.py  # integrity tests for the independent components
```

## Stability reference

The project has been validated on physical PS4 hardware, both with and without
an external HDD connected, with no freezes or shutdowns. Preserve this
behaviour: the exploit chain and binaries are kept byte-frozen against that
tested state.

## Maintenance contributions

Independent-component maintenance by **Claude (Opus 4.8)**, 2026-12 — no changes
to the exploit chain, payloads or binaries:

- **README.md** — removed a duplicated sentence; aligned the licensing text to
  MIT so it matches the `LICENSE` file (third-party notices preserved).
- **index.html** — brand as `<h1>`; `role="radiogroup"` + `aria-labelledby` on
  the payload group; `aria-live` on the status line. Accessibility only; the
  layout is visually unchanged.
- **style.css** — removed an empty `.btn:hover {}` rule; reset the `<h1>`
  user-agent margin so the layout is unchanged; dropped the never-loaded
  `Inter` font token.
- **_headers** — added a Netlify header config mirroring `serve.sh`
  (payloads `no-store`, correct MIME types, revalidated code). Not deployed.
- **tests/** — added a standard-library-only integrity suite for the
  independent components. It surfaced a stale `cache.appcache`, which was
  regenerated with the project's own `make-manifest.sh`.
