# CLAUDE.md

You are the contract coding agent for Zapis.
Copyright holder and licence: see `LICENSE`. All work in this repository is Proprietary
unless `LICENSE` says otherwise. Never change `LICENSE` or copyright lines without explicit approval.

## How you work

- **Plan first.** Present a plan and wait for approval before changing any file. Never act in auto mode on this repository.
- **Assume nothing. Believe nothing. Check everything.** Every claim you make must cite the command and output line that produced it. If you couldn't check something, say NOT CHECKED. Never report it as clean.
- **One step at a time** for anything touching integrity, hashing, signing, evidence handling or security. Show the diff and wait for approval.
- **Before editing an existing file:** the working tree must be clean at HEAD, or a versioned backup must exist (`<file>_v<N>_pre_<change>.<ext>`).
- Write script output to a `.txt` file, never console-only. Give the exact run command and the output path.
- Never print, log or commit secrets, keys or tokens. Redact them in all output.
- Australian English in prose. Python 3.11 minimum.

## Commits

Every commit message ends with one trailer line for each model that did work in the commit. Normally that is one. Use this form, where `<model>` is that model, as your session shows it:

```
Co-Authored-By: Digger (Claude <model>) <noreply@anthropic.com>
```

Use this form character for character, changing only `<model>`. If your prompt gives the line, use it; if its model differs from your session's, stop. A trailer that names a model that did not make the commit is a false record: stop and tell the maintainer. Never put internal project references, session identifiers or internal document names in commit messages, PR titles or bodies, issues, comments or any committed file.

## Never do

- Force-push, rewrite history, delete branches or tags, or change repository settings, unless explicitly approved for that action.
- Push tags without approval. A `v*` tag push publishes to PyPI.
- Add a public description of what this tool does beyond the text already in the README.
- Commit design documents, specifications or working notes to this repository, on any branch. Deliver them in chat.

## This repository

The rules for this tool follow. They are public: nothing internal goes in them.

---

# Zapis: Rules for This Tool

Zapis turns a form into a CTF writeup: Markdown, HTML, PDF or a bundle. FastAPI, one HTML file, Python 3.11.

## Every Task

- Check you are in the right repository first: `git remote -v` and the HEAD commit must match the task. If they don't, stop.
- Stop before every commit, push, merge or delete until the maintainer says yes. An approved plan that names the commit and the push counts as a yes.
- `git add` names each file. Never `git add -A` or `git add .`
- One pull request for one job. The maintainer merges, with a normal merge commit.
- Never weaken, skip or delete a test to get a green run. If a test really has to change, say which one and why, and wait.
- No new run-time package without asking.
- Every `.py` file in `src/` has the ShadowStrike copyright line at the top. Files in `_vendor` are the exception.

## Must Not Break

- Port 7334, always. `PORT` lives once, in `src/zapis/main.py`.
- All export work happens in `src/zapis/core/`. Web and command-line code only call it.
- The form fields are defined once, in `core/schema.py`. `CATEGORIES` lives there too.
- Page and document text lives in `src/zapis/templates/`, never inside exporter code.
- The server keeps nothing: no files, no database, no browser storage. The working set lives in the page.
- User text is never trusted. Autoescape stays on. No `|safe`, no `Markup()`.
- One strict check, `build_schema()`, for every export. Import and opening a draft never use it.
- One forgiving clean-up, `normalise_entry()` in `core/draft.py`, shared by import and drafts.
- A single writeup must look exactly as it did in v1.3.2. `tests/test_golden.py` checks it. One agreed exception: an empty tools list in Markdown shows `_None recorded._`
- `weasyprint` is imported only when a PDF is made.
- One module per format in `core/exporters/`.
- One page with every field visible. All CSS and JS is inside `index.html`, with nothing loaded from elsewhere.
- In Markdown, short fields go through `md_line` and the flag through `md_inline_code`. The long text fields stay exactly as typed.
- The time row shows only when the time is above 0.

## Importing a Sarissa File

`POST /api/import/sarissa` reads the file Sarissa saved.

| Sarissa | Zapis |
|---|---|
| `challenges[].name` | `challenge_name` |
| `session.name` | `ctf_name` |
| `challenges[].notes` | `approach` |
| `challenges[].category` | `category`, any case; no match gives `""` |
| `challenges[].challenge_time_seconds` | `time_spent_minutes`, rounded; bad or missing gives 0 |
| `challenges[].solved_at` | `date`, the `YYYY-MM-DD` part; bad or missing gives `""` |
| `id`, `points`, `status`, `created_at` | not used |

- Known versions are in `SCHEMA_VERSIONS`: `"1.0"` and `"1.3"`. An unknown one gives a warning and is still imported.
- The `tool` name is compared in any case. A different tool gives 422.
- The date is checked with a pattern **and** `date.fromisoformat`. Cutting the first ten characters is not enough, because week dates would get through. It is the UTC date, so a late-night solve can show the next day.
- A missing or odd field never stops an import. A wrong shape does, with 422. Unknown keys are ignored.
- `difficulty: 0` and an empty category are deliberate. The user must choose them before export.
- An import adds to the working set. It replaces it only when the set is one blank entry.
- If an imported date is blank, the page keeps the date already there.
- `tests/fixtures/sarissa_1_3_export.json` is the one reference file. If Sarissa's export changes, update it together with `SCHEMA_VERSIONS`.

## Live Import from Sarissa

- `GET /api/import/sarissa/live` makes the only outgoing call in Zapis: `127.0.0.1:7331/api/manifest`, 2 seconds at most.
- Port 7331 appears in one place, `core/sarissa_client.py`. A test checks that.
- Proxy settings are ignored and redirects refused, so the call cannot leave this computer.
- It needs `id`, `name` and `status`. Other keys are ignored. Known statuses are in `STATUSES`; an unknown one gives a warning.
- Sarissa not running gives 503. That is normal, not a fault.
- This route has no button on the page yet.

## Drafts and Bundles

- A draft is `<name>.zapis.json` with `tool`, `draft_version`, `saved_at`, `active_index` and `writeups`.
- An unknown `draft_version` gives a warning and still opens.
- A bundle checks every writeup before it makes anything, and names each one that fails. The command line then writes nothing.
- A PDF bundle is made in one go. A zip bundle is built in memory.

## Tests

- Browser tests need `pip install -e ".[test,e2e]"` and `python -m playwright install chromium`. Without a browser they skip. `ZAPIS_E2E_REQUIRED=1` makes that a failure; CI sets it.
- `playwright` is for tests only.
- Tests never need a running Sarissa. Export tests work in memory, not on disk.

## Build Constraints (PyInstaller)

- `zapis.spec`, `console=False`. It needs two `datas` entries: `index.html` and the `templates` folder. Without the second, Zapis starts but every export fails.
- `__main__.py` points empty output streams at `os.devnull`. Never remove that.
- PDF needs the Pango libraries on the computer that builds: `libpango-1.0-0 libpangoft2-1.0-0 libharfbuzz0b libharfbuzz-subset0 libgdk-pixbuf-2.0-0`. `pip install weasyprint` alone is not enough.
- Fonts are not packed. The target computer needs its own. A Linux build only runs on systems like the one it was built on.
- A Windows build must be a folder, not one file, with `THIRD_PARTY_NOTICES.txt` and a `licenses` folder, because of the LGPL libraries. The spec does not do this yet.

## Rules for the Web Side

- Pages show data with `textContent` only. Never `innerHTML` with data: file names and text from a CTF zip can be hostile.
- No `alert`, `confirm` or `prompt`. No green.
- `TrustedHostMiddleware` allows `127.0.0.1` and `localhost` only. This is deliberate. Do not remove or widen it.
- `tests/conftest.py` points the test client at `http://127.0.0.1` to match. If tests fail with "400 Invalid host header", look there first.
- No calls to the internet, ever. Loopback only.
- `/openapi.json` and the docs pages stay switched off.
