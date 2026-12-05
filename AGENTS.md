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
