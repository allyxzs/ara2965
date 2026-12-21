# Contributing to ARA 2965 — Host · Moving

Thanks for helping the Host welcome people home. This project is intentionally small, static and local-first.

## Ground rules
- **Local-first:** no accounts, tracking, analytics or network calls for user data. Entries stay in the browser.
- **Trilingual parity (i18n):** every user-facing string must exist in English, Português (PT-BR) and Español (ES). A change that adds a label in one language must add it in all three, with the same meaning and tone.
- **No build step:** `index.html` must keep working opened directly or served by GitHub Pages.
- **Accessible by default:** labels for controls, visible focus, sufficient contrast, keyboard-friendly flows.

## Before you commit
1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

2. Open `index.html`, switch EN → PT → ES, and confirm no label is left untranslated.
3. Check the hosting flows (arrival, comfort, kitchen, safety, departure) on a narrow mobile viewport.
4. Update `CHANGELOG.md` and, when behavior changes, `docs/guide.md` in all three languages.

## Commit style
Small, focused commits with imperative messages, e.g. `Add departure checklist`, `Fix PT-BR welcome label`.

## Pull requests
Describe what changed, which languages were touched, and paste the `node tests/run.mjs` output. Screenshots help for layout changes.
