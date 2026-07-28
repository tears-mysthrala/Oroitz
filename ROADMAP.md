# Oroitz Roadmap

Oroitz is an **educational wrapper around Volatility 3** (<https://www.volatilityfoundation.org/>) for teaching memory-forensics fundamentals. This roadmap replaces the earlier phase plan, which targeted a "production-ready platform" — a scope the project has explicitly stepped back from.

- **Purpose**: reduce the initial friction of Volatility 3 for students, without hiding what the tool actually does.
- **Users**: students and instructors in memory-forensics courses and self-paced labs.
- **Current state (observed 2026-07-28)**: working CLI, TUI, and GUI over a shared core; real Volatility 3 execution (Python API with CLI fallback); JSON/CSV export; sessions and cache. Full test suite: 60 passed, 7 failed, 10 errors — all failures are in `tests/ui/test_tui.py`, caused by invalid `linear-gradient(...)` declarations in `oroitz/ui/tui/styles/base.css` (pre-existing, reproduced with Textual 6.2.1 / 7.5.0 / 8.2.8).
- **Real problems**: broken TUI stylesheet; only `quick_triage` and `account_enumeration` workflows are wired to the CLI and output normalization; mock-data fallback can confuse learners if not surfaced in the UI; `yara-python` is declared as a dependency but unused; exported results do not record tool/plugin versions.

## Now

1. **Honest documentation** — reposition README/docs as an educational tool; document telemetry as local-only logging; fix the memory-samples contradiction. (Done 2026-07-28.)
2. **Fix the TUI stylesheet** — remove/replace the unsupported `linear-gradient()` declarations in `oroitz/ui/tui/styles/base.css` so `tests/ui/test_tui.py` passes.
3. **Input validation and error handling** — validate image paths, plugin names, and workflow parameters with clear, student-friendly error messages instead of raw tracebacks.
4. **Surface mock fallback in the UI** — make `used_mock` results visually unmistakable in CLI/TUI/GUI output.
5. **Documented reproducible lab** — a step-by-step guide (sample fetch → quick triage → export → interpretation questions) that an instructor can run end to end.

**Acceptance criteria**: `poetry run pytest` passes with 0 failures/errors; the lab guide is reproducible from a clean checkout; mock results are visibly flagged in every interface.

## Later

1. **Analysis profiles** — wire the already-registered workflow specs (`process_deepdive`, `network_focus`, `malware_hunt`, `timeline_overview`) into the CLI with normalized output, or remove the unused ones.
2. **Educational report export** — per-analysis report containing the executed command, result tables, an explanation of what each plugin shows, and its known limitations; include Volatility 3/plugin versions for traceability.
3. **Tests with synthetic samples** — integration tests that run against tiny synthetic or explicitly licensed memory samples, fetched in CI via `scripts/fetch_samples.py`.
4. Resolve `yara-python`: either use it in a teaching workflow (e.g., rule-matching exercise) or drop the dependency.

## Optional

- Guided UI mode that explains each step for first-time users.
- Jupyter notebook examples replicating the CLI workflows.
- Exercise/worksheet templates for instructors.

## Out of scope

- Automatically deciding whether a system is compromised (no verdicts, no scoring).
- Replacing forensic analyst judgment or methodology.
- Enterprise incident-response features (multi-user, case management, chain of custody).
- Processing third-party memory images without authorization.
- Remote telemetry or usage analytics of any kind.
- Commercial support tiers or premium features.

## Risks and dependencies

- Volatility 3 API/CLI changes between `>=2.26.2, <3.0.0` may break the executor; CI should test against the pinned range.
- Sample downloads depend on third-party hosts; the lab guide must tolerate missing samples.
- PyInstaller packaging is untested on all three platforms in CI.

## Archive / abandonment condition

If Volatility 3 ships an official beginner-oriented interface that covers the same teaching use cases, or the maintainer stops teaching with the tool, archive the repository with a note in the README rather than letting it drift.
