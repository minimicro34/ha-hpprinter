# Agent instructions

## Project context

HP Printer is a maintenance fork of elad-bar/ha-hpprinter, using local HP EWS and LEDM endpoints. Read MEMORY.md, README.md, CONTRIBUTING.md and CHANGELOG.md before changing code.

## Development rules

- Preserve device identifiers, entity unique IDs, configuration and existing history.
- Keep cached values distinct from current connectivity.
- Preserve endpoint-specific polling, suspension, backoff and HTTP session recovery.
- Do not let optional endpoint failures disrupt core sensors.
- Preserve printer isolation, translations and asynchronous operation.
- Never send commands to real equipment without explicit authorization.
- Sanitize logs, diagnostic exports and fixtures before publication; do not assume diagnostics are automatically anonymized.

## Frontend

Maintain custom_components/hpprinter/www/hpprinter-card.js. Preserve versioned resource registration, entry-scoped discovery, existing card options and HTML escaping. Handle missing and unavailable entities gracefully.

## Validation

Use Python 3.14 and Node.js 24. Follow CONTRIBUTING.md and run make check, including Python and JavaScript regression tests and at least 80% global Python coverage. Distinguish automated tests from real-printer validation.

## Attribution and licensing

Preserve upstream credits and the existing licensing notice. GPL-3.0 applies to original fork contributions from v3.0.0 only to the extent their authors hold the necessary rights. Do not assume upstream code has been relicensed or redistribution permission established.

## GitHub and releases

Target master with dedicated branches and focused pull requests. Wait for all applicable CI, Hassfest and HACS checks before squash merging. Preserve automatic branch deletion, signed release workflow, GPG signing and release-note conventions. Do not publish releases or change repository settings without maintainer approval.

## Knowledge maintenance

Record verified decisions and open investigations in MEMORY.md. Avoid duplicating existing documentation.

Keep the documentation roles distinct:

- `AGENTS.md`: persistent instructions for agents.
- `MEMORY.md`: manually maintained technical decisions, verified observations, constraints and open investigations.
- [`COMPATIBILITY.md`](https://github.com/minimicro34/ha-hpprinter/blob/compatibility-report/COMPATIBILITY.md): automatically generated compatibility history on the dedicated `compatibility-report` branch.

Before claiming automated compatibility with a Home Assistant version, consult the report and corresponding GitHub Actions results, including the tested commit and actual test execution. Distinguish PASSED, FAILED, NOT TESTED and SKIPPED. A skipped run is not a new validation; automated tests do not establish hardware validation. Compatibility reports include non-blocking Python line coverage of the integration. Compare equivalent test suites on the same commit across HA versions. Normal CI coverage thresholds remain authoritative.

Do not duplicate changing compatibility results, test counts or measured coverage in `MEMORY.md` or `AGENTS.md`. Preserve lasting technical findings and required coverage thresholds. Do not manually edit the generated compatibility report. Monitoring remains read-only.
