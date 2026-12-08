# Technical memory

## Provenance

The original integration is elad-bar/ha-hpprinter. The changelog records upstream releases through 2.0.5 and maintenance of this fork beginning with 3.0.0 on 2026-10-26. Preserve attribution and the README licensing caveat; upstream code had no explicit license.

## Architecture

- managers/rest_api.py: HTTP session, endpoint polling, caching, extraction and recovery.
- managers/ha_coordinator.py: Home Assistant coordination and device discovery.
- managers/ha_config_manager.py and flow_manager.py: configuration management.
- parameters/: endpoint and data definitions.
- __init__.py: integration lifecycle and polling services.
- diagnostics.py: device and integration diagnostic exports.
- frontend.py and www/hpprinter-card.js: bundled Lovelace card.

Local EWS HTTP/HTTPS and LEDM data are separate from Home Assistant's IPP integration.

## Polling and recovery

Status requests normally run every 10 seconds. ProductUsageDyn.xml is shared by usage counters and is refreshed every 60 seconds since 3.0.5. Preserve endpoint-specific intervals rather than polling every endpoint at the status frequency.

Offline status retry delays are 10, 20, 40, 80, 160 and then 300 seconds. Warn once after a persistent 10-second failure; log recovery once if a warning was emitted. Optional endpoint failures must not erase valid cached counters or disrupt core sensors.

Persist successful non-status responses. Restore last-known values across restarts without restoring online status. Invalid or failed responses must not replace valid cache data. Preserve last successful synchronization timestamp and distinguish cached network diagnostics from live connectivity.

Version 3.1.0 recovers HTTP sessions after initialization failures or session closure.

## Power control

hpprinter.suspend_polling stops polling, marks the printer offline and retains cached data and entities. Repeated suspension is safe; successful suspension does not require INFO or WARNING logging. Discard in-flight responses that would override suspension.

hpprinter.force_update resumes polling, clears backoff and refreshes endpoints immediately. Smart-plug automations can suspend when power is cut and resume after EWS becomes reachable. IPP remains independent.

## Device and frontend compatibility

Preserve registry identifiers and entity unique IDs. Retain compatibility with both legacy dictionary and newer attribute-based DeviceInfo where supported.

Use printer-reported copy totals, distinguish flatbed acquisitions from printed copies, select the correct Wi-Fi adapter, decode hexadecimal SSIDs and use the highest event sequence number for latest events.

The bundled card discovers entities by registry unique IDs and respects entry_id. Preserve versioned resource registration, HTML escaping, last-known indicators and graceful handling of missing entities.

## Diagnostics and validation

The current diagnostics exporter includes debug data and entity states without an explicit comprehensive redaction pass. Review and sanitize before sharing. Automatic redaction is a possible separate improvement.

HP ENVY 4500 is the documented real-printer validation model. Do not generalize hardware validation to other models.

Regression suites cover polling, HTTP cache, session recovery, services, LEDM extraction, lifecycle, entities and Lovelace rendering. Run make check with Python 3.14, Node.js 24 and at least 80% global Python coverage.

## Open investigations

- Study official Marketplace/HACS catalog eligibility and coexistence with the original repository.
- Investigate why the original integration is repeatedly offered; the shared domain is a possible factor, not a confirmed cause.
- Preserve the hpprinter domain and existing user history unless a justified migration is approved.
- Establish upstream redistribution permissions before seeking official catalog inclusion.
- Evaluate automatic diagnostic redaction separately.

Preserve existing signed releases, GPG signing and release-note conventions. Wait for all applicable checks before merging.

## Home Assistant compatibility

Use the official `pytest-homeassistant` plugin with Python 3.14.
Polling tests cancel scheduled warning handles before manually invoking callbacks
and clean up remaining timers. INFO logs are distinct from outage warnings.
Automated compatibility does not replace real-printer validation.

## Automated compatibility reporting

Daily compatibility discovery runs at 06:30 UTC for Stable, Previous, Beta, a fixed Minimum and conditional Baseline. The supported minimum is Home Assistant 2026.11.0, validated by the Minimum channel; this is a support policy, not proof that earlier versions are incompatible. Scheduled tests are conditional on available matching environments and previous successful tests for the current commit. Manual and applicable PR runs remain supported.

The automated [COMPATIBILITY.md](https://github.com/minimicro34/ha-hpprinter/blob/compatibility-report/COMPATIBILITY.md) history on the dedicated branch records tested commits, HA/plugin versions, statuses and available JUnit counts. Distinguish PASSED, FAILED, NOT TESTED and SKIPPED. Compatibility reports include non-blocking Python line coverage of the integration. Compare equivalent test suites on the same commit across HA versions. Normal CI coverage thresholds remain authoritative. Consult the corresponding CI runs for current results and coverage; do not duplicate changing figures here.

Maintain this file manually for technical decisions, implementation constraints and hardware validation. Monitoring remains read-only.
