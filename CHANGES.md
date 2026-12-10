# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### New

### Changed

### Fixed

## 0.5.1 - 2026-12-10

### Changed

- The plugin is now on the Checkmk Exchange (exchange.checkmk.com) as oposs-huawei-ups, and every release reaches it on its own. Checkmk reviews each upload before the Exchange shows it.

## 0.5.0 - 2026-11-12
### Changed
- The plugin now detects a Huawei UPS only when its SNMP card names itself
  "GSE200M" in sysDescr (the card of the UPS2000) or reports a Huawei
  sysObjectID (under .1.3.6.1.4.1.2011.), and the UPS-MIB still names
  HUAWEI as manufacturer and a UPS model. Other SNMP hosts no longer get two
  extra UPS-MIB requests from this plugin.

## 0.4.1 - 2026-11-12
### Fixed
- On a single-phase UPS2000, "Phase B/C Input Voltage" and "Phase B/C
  Output Voltage" were CRIT with 0 V, and the other phase B and C services
  showed 0. A service discovery now creates phase B and C services only when
  the UPS reports three input or output lines, or no line count at all, so
  after the update and a rediscovery a "Disabled services" rule for them is
  no longer needed on a single-phase UPS.
- On a UPS2000 without a battery sensor, "Battery Temperature" was CRIT
  with 214748364.7 °C and "Battery Current" showed 214748364.7 A. The UPS
  sends 2147483647 for a value it does not have: a service discovery no
  longer creates these services, so their "Disabled services" rule is no
  longer needed, and an existing one goes UNKNOWN with "Device has no value
  for this measurement (2147483647)".

## 0.4.0 - 2026-11-11
### Changed
- "Power Supply Method" is now WARN for "bypass mode", "battery mode" and
  "battery ECO mode", and "Battery State" is WARN for "discharging"; all
  four were OK before. A value the UPS sends that the plugin does not know,
  shown as "unknown(N)", now makes either service UNKNOWN instead of OK.

### Fixed
- The performance data of "Phase A/B/C Output Active Power" and "Phase
  A/B/C Output Apparent Power" gave a range of -1200 to 1200 W, although a
  UPS2000 phase delivers several kW. The services now send no range.
- The bar in the Perf-O-Meter column of "Phase A/B/C Output Load" stopped
  at full at 100 %, so an overloaded UPS at 115 % looked the same as one at
  100 %. The bar now keeps growing above 100 %.
- The Perf-O-Meters of "Phase A/B/C Output Load", "Battery Capacity Left"
  and "Ambient Humidity" no longer have the same names as their metrics,
  which collides on Checkmk 3.0. The metrics keep their names and their
  graph history.

## 0.3.0 - 2026-11-07
### New
- The package carries the release version in its check plugin (`__version__`).

### Changed
- Licence is now GNU General Public License v2, matching the headers
  the source files carry. The `LICENSE` file previously held the MIT
  text, which contradicted them.

### Fixed
- When the UPS sent a non-numeric value for a measurement such as
  "Battery Temperature", the service crashed and asked for a crash report.
  It now goes UNKNOWN with "Device sent a non-numeric value: '...'".
- "Battery Capacity Left" showed a tenth of the real charge, so a full
  battery read 10.0 % and was WARN, and 12 % was CRIT. It now shows the
  percentage the UPS reports; the graph values from before the update
  stay 10 times too low.

## 0.2.1 - 2026-04-27
### Changed
- Removed the metric translation for the legacy `output_frequency` check.
  That v1 check read the wrong SNMP OID (`hwUpsInputCurrentC` instead of
  the actual output frequency); merging the bogus historical values into
  the now-correct Output Frequency graph would visually corrupt it. The
  legacy `frequency.rrd` for that service stays on disk but is no longer
  queried.

### Fixed
- Metric translations for legacy `huawei_ups_*` history are now keyed on
  the *new* check commands (`oposs_huawei_ups_*`) so they actually fire.
  Previously they were keyed on the now-uninstalled legacy commands and
  Checkmk's translation lookup (an exact match on the live service's
  current check command) silently missed them — leaving the legacy RRD
  data orphaned in the per-service directories. After upgrading and
  reloading (`cmk -R` / `omd restart apache`), graphs of the new
  `oposs_huawei_*` services on hosts that previously ran the legacy
  oegig plugin will show one continuous line spanning the pre- and
  post-upgrade history.

## 0.2.0 - 2026-04-27
### Changed
- Render zero-anchored single-metric graphs as filled areas instead of thin
  lines for better readability (voltage and frequency graphs remain lines
  because their y-axis baseline is non-zero)

## 0.1.1 - 2026-03-24
### Fixed
- Fix ruleset topic: use `Topic.ENVIRONMENTAL` instead of incorrect `Topic.ENVIRONMENT`

## 0.1.0 - 2026-03-04
### New
- Initial migration from oegig-plugins to Checkmk 2.3.x v2 API
- Data-driven architecture: targets list + closure generates ~34 check plugins
- Graphing definitions for all metric types (temperature, voltage, current,
  frequency, power, load, battery capacity, backup time, humidity)
- Custom WATO rulesets for configurable thresholds
- Metric names prefixed with `oposs_huawei_` for namespace isolation
- MKP packaging via oposs/mkp-builder GitHub Action

### Fixed
- Output Frequency check now fetches from output table (4.100.1.7)
  instead of input table (3.100.1.7) where it was reading input current C


