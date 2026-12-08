# HP Printer

> Monitor compatible HP printers and multifunction devices locally in Home Assistant through HP Embedded Web Server (EWS) and LEDM endpoints.

<p align="center">

[![GitHub Release](https://img.shields.io/github/v/release/minimicro34/ha-hpprinter)](https://github.com/minimicro34/ha-hpprinter/releases)
[![Validate](https://github.com/minimicro34/ha-hpprinter/actions/workflows/validate.yml/badge.svg)](https://github.com/minimicro34/ha-hpprinter/actions/workflows/validate.yml)
[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://www.hacs.xyz/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.11%2B-41BDF5.svg)](https://www.home-assistant.io/)
[![Compatibility report](https://img.shields.io/badge/Compatibility-Report-41BDF5.svg)](https://github.com/minimicro34/ha-hpprinter/blob/compatibility-report/COMPATIBILITY.md)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-☕-FFDD00?logo=buymeacoffee&logoColor=000000)](https://buymeacoffee.com/minimicro34)
[![License](https://img.shields.io/badge/License-Fork%20contributions%20GPL--3.0-blue.svg)](#licensing-and-upstream-attribution)

</p>

<p align="center">
  🖨️ Printer status • 📄 Usage counters • 🖋️ Ink and toner • 📡 Network diagnostics • 📊 Lovelace dashboard
</p>

---

HP Printer provides native Home Assistant entities for compatible printers using local HTTP/HTTPS requests. It supports multiple printer configuration entries, retains previously collected counters when a printer is offline, and includes a bundled dashboard card.

This repository is a maintenance fork of the original [HP Printer integration by @elad-bar](https://github.com/elad-bar/ha-hpprinter), maintained by [@minimicro34](https://github.com/minimicro34). The fork retains the existing `hpprinter` integration domain. Home Assistant's separate IPP integration remains independent.

## Contents

- [Features](#features)
- [Supported devices and compatibility](#supported-devices-and-compatibility)
  - [Home Assistant compatibility testing](#home-assistant-compatibility-testing)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
  - [Validation errors](#validation-errors)
- [Polling control](#polling-control)
- [HP Printer dashboard card](#hp-printer-dashboard-card)
- [Devices and entities](#devices-and-entities)
- [Troubleshooting](#troubleshooting)
  - [Logs](#logs)
  - [Diagnostic details](#diagnostic-details)
- [Translations](#translations)
- [Development](#development)
- [Contributing](#contributing)
- [Release history](#release-history)
- [Credits](#credits)
- [Licensing and upstream attribution](#licensing-and-upstream-attribution)

---

## Features

- Local printer monitoring using HP EWS and LEDM.
- Printer status, print, scan, copy and fax counters, depending on hardware.
- Ink, toner and other supported consumable information.
- Wi-Fi, network packet statistics, memory, paper tray, power-saving and latest-event diagnostics where available.
- Persistent last-known readings and a last successful synchronization timestamp.
- Offline retry backoff and automatic HTTP session recovery.
- Optional suspend and resume actions for smart-plug automations.
- Bundled Lovelace card with per-printer entity discovery.

## Supported devices and compatibility

Real-printer testing is documented for the **HP ENVY 4500**. Other HP models may expose different EWS and LEDM endpoints; not every entity or diagnostic is available on every printer.

| Component | Availability |
| --- | --- |
| Home Assistant | See automated compatibility report below |
| HACS | Custom repository (this fork) |
| HP Embedded Web Server (EWS) | Required |
| LEDM diagnostics | Model-dependent |
| Printer, scanner, copier and fax data | Model-dependent |
| Multiple printers | Supported |
| Bundled Lovelace card | Included |
| Home Assistant IPP | Separate integration |

### Home Assistant compatibility testing

The supported Home Assistant minimum is **2026.11.0**, validated by the fixed Minimum channel. Older versions may still work but are outside the current tested support policy. Automated compatibility checks run daily against available Home Assistant environments. See the [Home Assistant compatibility report](https://github.com/minimicro34/ha-hpprinter/blob/compatibility-report/COMPATIBILITY.md) for tested commits, versions, results, test counts and coverage. Automated results do not replace real-hardware validation.

## Requirements

- Home Assistant 2026.11.0 or newer (supported minimum).
- An HP printer with a supported Embedded Web Server (EWS).
- Network access from Home Assistant to the printer over HTTP or HTTPS.

## Installation

### HACS (custom repository)

This maintenance fork is not included in the default HACS catalog. The original `elad-bar/ha-hpprinter` repository is listed separately.

1. Open **HACS** in Home Assistant.
2. Open **⋮ → Custom repositories**.
3. Add `https://github.com/minimicro34/ha-hpprinter` with category **Integration**.
4. Install HP Printer from this repository.
5. Restart Home Assistant.
6. Open **Settings → Devices & services → Add integration** and search for **HP Printer**.

> Both the original integration and this fork use the `hpprinter` domain. Do not install both implementations at the same time. Verify the repository before installing or updating.

## Configuration

Add a configuration entry for each printer. Enter the printer's IP address or hostname and configure HTTP/HTTPS as appropriate.

| Field | Default | Description |
| --- | --- | --- |
| Host | — | Printer hostname or IP address |
| Port | 80 | EWS HTTP/HTTPS port |
| Is SSL | False | Enable HTTPS |

Existing settings can be changed through the integration's configuration options.

### Validation errors

| Error | What to check |
| --- | --- |
| Invalid server details | Verify the hostname, port and HTTP/HTTPS settings. Check whether the printer's `/DevMgmt/ProductStatusDyn.xml` endpoint is accessible. |
| Unsupported API | The expected EWS endpoint may not be available on this model. |

## Polling control

HP Printer supports two Home Assistant actions under the `hpprinter` domain:

- `hpprinter.suspend_polling`: stop HTTP requests immediately, mark the printer offline and keep the integration and previously cached counter/consumable values loaded. Repeated calls are safe.
- `hpprinter.force_update`: resume polling if suspended, clear the offline retry backoff and refresh the printer and its endpoints without waiting for normal polling intervals.

Both actions accept an optional `entry_id`. Without it, they target **all** loaded HP Printer configuration entries. For example, in a Home Assistant automation:

```yaml
actions:
  - action: hpprinter.suspend_polling
```

When the printer's HTTP port becomes reachable again:

```yaml
actions:
  - action: hpprinter.force_update
```

For printers controlled by a smart plug, keep the HP Printer integration enabled and call `suspend_polling` when power is cut (or port 80 is unavailable); call `force_update` after port 80 becomes reachable. This avoids removing entities from Home Assistant. The IPP integration, if used separately, does not need to change.

Without an automation, a failed status request marks the printer offline and starts exponential retry backoff (10, 20, 40, 80, 160, then up to 300 seconds). A warning is emitted only if the failure persists for 10 seconds; recovery is logged once if that warning was emitted. Previously fetched counter values are retained.

Normal status polling uses a 10-second interval, while the shared usage endpoint (`ProductUsageDyn.xml`) is refreshed every 60 seconds. Successful non-status responses are cached and restored across restarts without implying that the printer is online.

## HP Printer dashboard card

The integration bundles a Lovelace card showing printer status, print/copy/scan counters, ink levels and an expandable diagnostic section (Wi-Fi signal, channel and SSID, network packet statistics, memory, power-saving settings and paper tray information when supported by the printer).

Add a **Manual** card to a Home Assistant dashboard with:

```yaml
type: custom:hpprinter-card
title: HP Printer
```

The card discovers HP Printer entities automatically. If you have multiple HP Printer integrations, specify the relevant configuration entry:

```yaml
type: custom:hpprinter-card
title: Office printer
entry_id: YOUR_HPPRINTER_CONFIG_ENTRY_ID
```

In dashboards using storage-managed resources, the integration registers its versioned card resource automatically. If your dashboard uses YAML-managed resources, register `/hpprinter/hpprinter-card.js` as a JavaScript module in the Lovelace resources configuration. Refresh the browser after upgrading if it still shows the previous card version.

The diagnostic rows depend on the printer model and its LEDM endpoints; unavailable values may appear as a dash. SSIDs supplied in hexadecimal are decoded for display. The card's display labels are currently in French. Cached network diagnostics are marked as last-known values when the printer is offline or its status is unavailable.

## Devices and entities

Devices and entities are discovered from supported printer responses. Equipment that is not available is ignored. The following lists describe the main device groups, not an exhaustive list of every model-dependent diagnostic.

### Main device

The main device contains integration-wide printer status, synchronization information and links to the discovered sub-devices.

_Binary Sensor_

- ePrint Registered
- ePrint Status

_Sensor_

- Manufacture Date
- Printer status
- Last successful synchronization
- Model-dependent network, memory, power and paper tray diagnostics

### Printer

Print usage counters and associated consumable devices.

_Sensor_

- Total pages printed
- Total black-and-white pages printed
- Total color pages printed
- Total single-sided pages printed
- Total double-sided pages printed
- Total jams
- Total miss picks

### Scanner

Scanner usage counters.

_Sensor_

- Total scanned pages
- Total scanned pages from ADF
- Total double-sided pages scanned
- Total pages from scanner glass
- Total jams
- Total miss picks

### Copy

Copy usage counters. Printed copies and flatbed acquisitions are distinct measurements.

_Sensor_

- Total copies
- Total copies from ADF
- Total pages from scanner glass
- Total black-and-white copies
- Total color copies

### Fax

Fax usage counters.

_Sensor_

- Total faxed

### Consumable

One device per discovered consumable (ink, toner or printhead).

_Binary Sensor_

- Status

_Sensor_

- Station
- Type
- Installation Date
- Level (will not be available for Printhead)
- Expiration Date (will not be available for Printhead)
- Remaining (will not be available for Printhead)
- Counterfeit Refilled
- Genuine Refilled
- Manufacture Date

## Troubleshooting

Before opening an issue, verify that Home Assistant can reach the printer's EWS interface. Include the printer model, integration version, Home Assistant version, and relevant sanitized logs or diagnostics.

### Logs

Enable debug logging from **Settings → Devices & services → HP Printer → ⋮ → Enable debug logging**. Reproduce the issue, then disable debug logging to retrieve the log.

Alternatively, configure logging in `configuration.yaml`:

```yaml
logger:
  default: warning
  logs:
    custom_components.hpprinter: debug
```

### Diagnostic details

From **Settings → Devices & services → HP Printer → ⋮ → Download diagnostics**, export the integration's diagnostic data.

The `debug_data` section contains:

- `rawData`: data collected from printer endpoints.
- `devicesConfig`: mappings used to expose printer data as Home Assistant entities.
- `devicesData`: extracted device data.

The export also includes device and entity state information.

> [!IMPORTANT]
> Diagnostics and logs may contain sensitive device, network or installation details. Inspect and redact them before sharing publicly; do not assume that every sensitive field is automatically removed.

## Translations

Translations are maintained directly in `custom_components/hpprinter/strings.json` and the language JSON files in `custom_components/hpprinter/translations/`.

When adding or changing translatable strings, update the source and corresponding language files. Preserve translation keys and placeholders, and run `make check` before submitting changes.

## Development

Use Python 3.14 and Node.js 24, following [CONTRIBUTING.md](CONTRIBUTING.md).

```sh
make install-dev
make check
```

The validation workflow includes Python quality checks and tests, JavaScript card tests, HACS validation and Hassfest. Normal CI requires at least 80% Python coverage. Compatibility results are maintained separately on the [compatibility-report branch](https://github.com/minimicro34/ha-hpprinter/blob/compatibility-report/COMPATIBILITY.md).

## Contributing

Bug reports and tested pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for reproduction details, CI checks and compatibility guidelines.

## Release history

See the [GitHub releases](https://github.com/minimicro34/ha-hpprinter/releases) for published versions and [CHANGELOG.md](CHANGELOG.md) for the full release history, including upstream releases and the maintenance fork.

## Credits

Thanks to [@elad-bar](https://github.com/elad-bar) and all contributors to the original [HP Printer integration](https://github.com/elad-bar/ha-hpprinter). This fork is maintained by [@minimicro34](https://github.com/minimicro34).

## Licensing and upstream attribution

The [GNU General Public License v3.0](LICENSE) applies to **new code and original contributions published by this fork starting with v3.0.0**, to the extent that their respective copyright holders have the right to license them under GPL-3.0.

The original upstream code was published without an explicit license. It is **not** retroactively relicensed by this repository's GPL-3.0 file, and its copyright and reuse permissions remain with the original rights holders. The presence of a GPL-3.0 file does not itself resolve permission to redistribute upstream code.
