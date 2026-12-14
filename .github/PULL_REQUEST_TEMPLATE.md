## What & Why

<!-- Describe your change and link any related issue (e.g., Closes #4). -->

## Checklist

- [ ] `python -m pytest -q -p no:cacheprovider --cov=devrar --cov-fail-under=100` passes
- [ ] `python -m ruff check src tests` passes
- [ ] `python -m mypy src/devrar --strict` passes
- [ ] `python -m build` succeeds
- [ ] Regression tests added with synthetic fixtures (never private transcripts or personal reports)
- [ ] UI changes checked on desktop/mobile including `prefers-reduced-motion` (if applicable)
- [ ] Public docs & README updated if CLI flags, sources, or schema changed
