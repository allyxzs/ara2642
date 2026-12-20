# Contributing to ARA 2642 — Earth Cartographer · Earthquakes

Thank you for improving this local-first, trilingual (EN/PT/ES) earth and climate agent. Code, maps, documentation, translations and field examples are welcome.

## Ground rules

- **Local-first:** `index.html` and GitHub Pages must work with no account, server, tracking or required network calls; notes stay in the browser until exported.
- **Trilingual parity (i18n):** every visible string, legend and label must exist in English, Portuguese and Spanish, updated together in the same change.
- **Cartographic honesty:** separate measured data, official reports and estimates; date every layer; never draw false precision for faults, epicentres or damage.
- **Small changes:** one topic per commit or pull request, clearly described.

## Tests

```bash
node tests/run.mjs
```

Run before and after changes; CI runs the same command. Tests check required files, trilingual markers and the Earth Cartographer/Earthquakes identity.

## Workflow

Open `index.html` in all three languages, edit the smallest set of files, keep guide and scenarios consistent, run the tests, and describe verification and translation choices.
