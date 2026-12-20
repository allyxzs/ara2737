# Contributing to ARA 2737 — Wildlife Chronicler · River Fish

Thank you for improving this local-first, trilingual (EN/PT/ES) river-fish chronicling agent.

## Principles
- **Local-first:** no accounts, tracking, or network calls for core features; chronicle entries stay on the device unless explicitly exported.
- **Trilingual parity:** every user-facing string and document section exists in English, Portuguese (pt-BR), and Spanish with equal meaning.
- **Chronicle integrity:** dates, conditions, evidence, inference, and contributor credit must remain distinct; never encourage disturbing spawning fish or publishing sensitive locations.

## Development
1. Open `index.html` directly in a browser; there is no build step.
2. Keep the page usable offline on riverbanks with poor signal.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

All tests must pass. If file layout changes, update `tests/run.mjs` and CI together.

## i18n parity checklist
- [ ] EN/PT/ES strings updated together
- [ ] README.md, README.pt-BR.md, README.es.md in sync
- [ ] docs/guide.md updated in all three languages
- [ ] Seasonal and species terms checked in each language

## Commits and pull requests
Use clear imperative messages, explain the chronicling rationale, and report the `node tests/run.mjs` result.

## Reporting issues
Include browser, language, entry type, steps to reproduce, and expected versus actual behaviour. Never post exact locations of vulnerable species publicly.
