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

Preserve registry identifiers and entity unique IDs. Preserve existing handling of legacy dictionary and newer attribute-based DeviceInfo where relevant to the supported environments and existing registry data. This does not extend the official HA support policy to older versions; verify the implementation before removing compatibility handling.

Use printer-reported copy totals, distinguish flatbed acquisitions from printed copies, select the correct Wi-Fi adapter, decode hexadecimal SSIDs and use the highest event sequence number for latest events.

The bundled card discovers entities by registry unique IDs and respects entry_id. Preserve versioned resource registration, HTML escaping, last-known indicators and graceful handling of missing entities.

## Diagnostics and validation

The current diagnostics exporter includes debug data and entity states without an explicit comprehensive redaction pass. Review and sanitize before sharing. Automatic redaction is a possible separate improvement.

HP ENVY 4500 is the documented real-printer validation model. Do not generalize hardware validation to other models.

Regression suites cover polling, HTTP cache, session recovery, services, LEDM extraction, lifecycle, entities and Lovelace rendering.

## Open investigations

- Study official Marketplace/HACS catalog eligibility and coexistence with the original repository.
- Investigate why the original integration is repeatedly offered; the shared domain is a possible factor, not a confirmed cause.
- Preserve the hpprinter domain and existing user history unless a justified migration is approved.
- Establish upstream redistribution permissions before seeking official catalog inclusion.
- Evaluate automatic diagnostic redaction separately.

## Home Assistant compatibility

Polling tests cancel scheduled warning handles before manually invoking callbacks
and clean up remaining timers. INFO logs are distinct from outage warnings.
Automated compatibility does not replace real-printer validation.

For permanent validation, support and release rules, see AGENTS.md and CONTRIBUTING.md. Consult the generated [COMPATIBILITY.md](https://github.com/minimicro34/ha-hpprinter/blob/compatibility-report/COMPATIBILITY.md) for automated results rather than recording changing CI metrics here.

### Home Assistant Bluetooth test dependencies

On 2026-12-21, SPC FlexC's unchanged integration failed in the Home Assistant test fixtures after habluetooth 10 removed `habluetooth.util.recover_adapter`. The older official pytest environments patch this symbol even for non-Bluetooth integrations. Following [SPC FlexC PR #69](https://github.com/minimicro34/ha-spc-flexc/pull/69), use `pytest-homeassistant[bluetooth]` so each matching plugin selects its own Bluetooth dependencies instead of a project-wide habluetooth pin. Home Assistant corrected the fixture in [core #199287](https://github.com/home-assistant/core/pull/199287) and moved the session-wide Bluetooth requirements into the plugin's base dependencies in [core #199302](https://github.com/home-assistant/core/pull/199302). Changes to the compatibility workflow, development requirements, any Python file within the integration (including nested modules), or the integration manifest trigger the compatibility matrix on pull requests. Documentation-only and JavaScript-only changes do not trigger it by themselves. Runtime requirements, supported versions and coverage thresholds are unchanged.
