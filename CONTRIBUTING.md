# Contributing to ARA 4033 · Chronicler

Thank you for helping! Obrigado por ajudar! ¡Gracias por ayudar!

- Keep the app local-first and trilingual (EN/PT/ES).
- When behavior changes, update all three READMEs and `docs/guide.md`.
- Crystal is the primary language: core logic belongs in `src/ara4033.cr`, specs in `spec/ara4033_spec.cr`.
- Run the checks before proposing a change:

```bash
crystal spec
node tests/run.mjs
```

- Prefer small, detailed commits that explain why, not only what.
- Do not add trackers, accounts or network calls to `index.html` without discussion first.
