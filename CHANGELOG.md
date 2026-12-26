# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- The README and the manual say how to install the plugin with Homebrew on macOS.

## [1.0.0] - 2026-12-24

The first public, stable release, made for OxiGuitar 1.0. The versions before it were for testers and aren't supported.

### Changed

- Built on OxiGuitar's v1.0.0 SDK.

## [0.7.3] - 2026-12-20

### Changed

- **OxiGuitar's SDK v0.29.3** (from v0.29.0), and the manifest asks for plugin interface 3.3 (from 3.0). The README and the manual's Requirements say OxiGuitar 0.29 or later, without the notes on what older releases of the plugin needed; the Cargo.toml comments no longer tell the SDK's history. Dependencies updated in Cargo.lock.
- Screenshots retaken in the dark theme, with the current window: the sections with their arrows (track-order.png).
- Screenshots retaken in the dark theme, with the current window: the Mode list and the Basic equalizer.
- Fewer needless copies: clones the compiler doesn't need, and conversions that only cloned, are gone.

### Security

- **serde_json 1.0.157** (RUSTSEC-2026-0649, RUSTSEC-2026-0650): a JSON value from untrusted input could overflow the stack, and a `RawValue` read from a map skipped validation.
- **serde 1.0.230**: the version we used (serde 1.0.229, with serde_core and serde_derive) was yanked from crates.io.

## [0.7.2] - 2026-12-07

### Added

- **The manifest names the manual** (mateusrdp/oxiguitar-ai#29): its new `manual` key gives the address of this plugin's manual, https://mateusrdp.github.io/oxiguitar-eq/, where OxiGuitar's AI assistant reads how to use the plugin. Older versions of OxiGuitar ignore the key. The SDK is at its tag, `v0.29.0` (plugin interface 3.3), whose manifest check knows the key; the plugin still asks for interface 3.0.

## [0.7.1] - 2026-11-30

### Changed

- **Vertical sliders** (mateusrdp/oxiguitar#353): the Equalizer section draws its bands as a row of thin vertical sliders, closer together, the gain on top and the band below in smaller type, as a graphic equalizer's faders: "+3.5" over "125" or "1k" (every gain is in dB, every band in Hz). The faders take 20 to 40 px each, so ten fit a narrow Track tab, and the section takes much less height.

## [0.7.0] - 2026-11-29

### Changed

- **Plugin interface 3.0** (mateusrdp/oxiguitar#358): the manifest asks for `"3.0"` and the SDK is at its tag, `v0.25.0`. Interface 3.0 keeps one version of every message and nothing for older plugins. Its track section is a view of place `track` in the manifest; nothing else changes. It needs OxiGuitar 0.25 or later, which no longer loads plugins built for interface 2.

## [0.6.0] - 2026-11-29

### Changed

- **Plugin interface 2.0** (mateusrdp/oxiguitar#346): the manifest asks for `"2.0"` and the SDK is at the tag `v0.24.0`. Interface 2.0 is 1.16 without the plugin UI OxiGuitar drew itself; nothing else changes for this plugin. It needs OxiGuitar 0.24 or later, which no longer loads plugins built for interface 1.

## [0.5.0] - 2026-11-25

### Changed

- **The Equalizer section is drawn in Slint** (mateusrdp/oxiguitar#346, plugin interface 1.16): `ui/eq.slint`, packed in the plugin file, which OxiGuitar runs with its own widgets, fonts and colours. Same mode picker, band sliders and Flat as before. The plugin needs OxiGuitar 0.23.0 or later (it already did, since its plugin file is an archive); the README and the manual now say so.

## [0.4.0] - 2026-11-25

### Changed

- **The plugin file is a tar archive** (mateusrdp/oxiguitar#347): `build-oxp.sh` packs `manifest.json` first and the library second (`plugin.so`, `plugin.dll` or `plugin.dylib`), as OxiGuitar 0.23 and later read plugin files, which older OxiGuitars can't load. The SDK is at OxiGuitar v0.23.0 (interface 1.16); its contract test names no display system (`NO_DISPLAY`), as the SDK now has it. `scripts/test-all.py` 1.1.0, as in every repository.

### Added

- **Every test with one command** (mateusrdp/oxiguitar#273): `scripts/test-all.py` builds and runs all of this repository's tests, and tests the plugin against the newest OxiGuitar release, with a progress bar, a summary to paste into an issue and a log to diagnose from. The manual has a Features page naming the tests of every feature (CI checks it) and a Testing page.

### Changed

- **CI outlasts a slow Ubuntu mirror**: it installs packages with `scripts/apt-install.sh`, the same file as in every OxiGuitar repository. apt is stopped only when its downloads have not grown for 2 minutes, then tried again on the next mirror; while they grow, it may take as long as it needs (24 Nov 2026: fixed 5-minute tries failed jobs on mirrors at 80 to 185 kB/s).
- **The manual explains the ideas behind the plugin** (its overview, with pictures), shows how to use it with screenshots, says in Architecture and strategy what it can't do yet, what is left out on purpose and where help is wanted, and has a Credits page listing every project it uses, with links and thanks. The README has a plain-words introduction and a Credits section.

## [0.3.0] - 2026-11-16

### Changed

- **The equalizer says where it goes in a track's chain**
  (mateusrdp/oxiguitar#293): `"order": 300` on the effect, plugin interface
  1.8. OxiGuitar no longer keeps a list of plugin ids for the default order
  of a track's effects; each effect's manifest says it (pedals 100, amp
  models 200, equalizers 300), and the Track tab's arrows still change it
  for a track. The plugin now needs OxiGuitar 0.20.0 or later (interface
  1.8), whose tag the SDK comes from.

### Added

- **Knowledge graph analysis** (Understand Anything): the `.ua/knowledge-graph.json` captures the project's architecture — 40 nodes, 53 edges across 6 layers and a 9-step guided tour — for navigation and documentation. Generated by the `/understand` command.

## [0.1.0] - 2026-11-04

### Added

- The effect `eq` (mateusrdp/oxiguitar#152): an equalizer after a track's
  instrument, for every class of instrument, with or without an amp model.
  Off (the default), **Basic** (Bass, a low shelf at 120 Hz; Middle, a peak
  at 700 Hz, Q 0.8; Treble, a high shelf at 3.2 kHz) or **Graphic** (ten
  peaks one octave apart, 31 Hz to 16 kHz, Q 1.41); every band −12 to
  +12 dB in half-decibel steps. Both modes keep their values; only the one
  picked plays. Kept per track in the song's `.oxg` file under
  `oxiguitar.eq`. Robert Bristow-Johnson's cookbook biquads, our own code;
  no latency.
- The track dialog's section **Equalizer**, for every track: the mode (Off,
  Basic, Graphic), a slider per band of the mode picked, and **Flat**,
  which sets that mode's bands to 0 dB.
- `build-oxp.sh`, the contract test and the real-time checks through
  OxiGuitar's plugin host (`tests/contract.rs`), and the release and publish
  workflows (oxiguitar's at v0.12.1).
