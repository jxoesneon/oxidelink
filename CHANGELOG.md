# Changelog

All notable changes to OxideLink are documented in this file.

## [0.2.12] - 2026-12-26

Consolidated security remediation and dependency update release resolving all open CRITICAL, HIGH, MODERATE, and LOW advisories across Rust (`src-tauri`), root npm, and `e2e-tests`.

### Security fixes (Rust / `src-tauri`)

- Upgraded `zip` from `4.6.1` to `9.10.1` via `tauri-plugin-updater` `2.14.1` (CVE-2026-115905 CRITICAL, CVE-2026-115909 HIGH, CVE-2026-115906 MEDIUM)
- Upgraded `quinn-proto` from `0.11.16` to `0.11.19` (RUSTSEC-2026-0338..0342 HIGH)
- Upgraded `rustls-webpki` (`0.103.17`), `webpki-roots` (`1.0.12`), and `webpki-root-certs` (`1.0.12`) (CVE-2026-111943 / RUSTSEC-2026-0381..0383)
- Upgraded `rustls` from `0.23.45` to `0.23.49` (RUSTSEC-2026-0346..0349 / GHSA-vp88-798v-h67f, GHSA-c8m5-c952-6cm4, GHSA-w44r-93j7-qv28, GHSA-h2v8-394m-p7vv)
- Upgraded `cookie` from `0.18.1` to `0.18.4` (CVE-2026-140014 MEDIUM)
- Updated `tauri` (`2.13.1`), `tauri-plugin-shell` (`2.6.0`), `tauri-plugin-updater` (`2.14.1`), `serde_json` (`1.0.157`), `tokio` (`1.54.2`), and `log` (`0.4.35`)

### Security fixes (Root npm)

- Upgraded `vite` from `8.3.0` to `8.4.6` (CVE-2026-140097 CRITICAL, CVE-2026-112942 HIGH, CVE-2026-112943..112947)
- Upgraded `vitest`, `@vitest/ui`, `@vitest/coverage-v8`, and `@vitest/mocker` to `5.1.2` (CVE-2026-112948, CVE-2026-112949, CVE-2026-112950)
- Upgraded `undici` to `8.14.1` (CVE-2026-109869, CVE-2026-109383, CVE-2026-87018, CVE-2026-109932)
- Upgraded `source-map-js` to `1.3.0` (CVE-2026-93749 HIGH) and `parse5` to `8.1.1` (CVE-2026-133245 HIGH)
- Updated `@tauri-apps/cli` (`2.13.1`), `@tauri-apps/plugin-shell` (`2.6.0`), and `@tauri-apps/plugin-updater` (`2.14.1`)

### Security fixes (`/e2e-tests` npm)

- Upgraded `@wdio/cli` (`9.31.9`), `@wdio/local-runner` (`9.31.9`), and `@wdio/mocha-framework` (`9.33.1`)
- Resolved transitive advisories via overrides and lockfile updates: `undici` (`8.14.1`), `basic-ftp` (`6.2.8`), `brace-expansion` (`5.1.6`), `cross-spawn` (`7.1.2`), `ip-address` (`10.7.8`), `serialize-javascript` (`7.1.6`), `smol-toml` (`1.9.1`), `ws` (`8.23.4`), `css-what` (`8.1.0`), `domutils` (`4.1.2`), `parse5` (`8.1.1`), `glob` (`15.0.16`), and `minimatch` (`11.0.28`), removing vulnerable `fast-xml-parser`
- `npm audit`: 0 vulnerabilities across root and `e2e-tests`

## [0.2.0] - 2026-09-02

Initial public release of OxideLink, combining core controller support, output emulation, motion features, and the build pipeline.

### Repository governance and public readiness

- SECURITY.md, CONTRIBUTING.md, and CODE_OF_CONDUCT.md (Contributor Covenant 2.1)
- GitHub issue templates (bug report, feature request) and pull request template
- Dependabot configuration for npm, cargo, and github-actions weekly updates
- FUNDING.yml placeholder for future sponsorship
- Repository topics: tauri, rust, windows, nintendo-switch, pro-controller, vigembus, hidhide, gyro-aim,, flick-stick, dsu, cemuhook, amiibo, gamepad, controller, xinput, dualshock
- Branch protection on main requiring the test check
- Vulnerability alerts and automated security fixes enabled
- README polished with CI/release/license/platform badges and table of contents
- Fixed placeholder GitHub URL in docs/community.md
- NSIS bundle README documenting 0-byte driver installer placeholders

### CI improvements

- Rust dependency caching via Swatinem/rust-cache@v2
- npm dependency caching via setup-node
- cargo fmt --check step added
- Switched from npm install to npm ci for reproducible builds
- Concurrency groups to cancel stale runs

### Dependency remediation

- Upgraded Vite 5 to 8 (fixed esbuild and nanoid vulnerabilities)
- Upgraded e2e-tests WebdriverIO packages to 9.30+ and @wdio/tauri-service to 1.3.0
- Vendored extract-zip with symlink path traversal patch (CVE-2026-56876 / GHSA-jmr9-qjv8-65gv)
- npm audit: 0 vulnerabilities across root and e2e-tests
- Dependabot alerts: 0 open

### Code quality

- cargo fmt applied to all Rust source files
- Fixed clippy chunks_exact_to_as_chunks lint (hidhide.rs, subcmd.rs)

### Release pipeline fixes

- Removed hard-coded developer signing path from tauri.conf.json
- Fixed release workflow signing condition (env scoping bug)

### Wave 1 — Core controller support

- Nintendo Switch Pro Controller HID report parsing over USB and Bluetooth
- Bluetooth keep-alive and adaptive power management
- Battery, charging, and connection-quality telemetry
- Stick calibration from SPI flash (factory/user/default)
- IMU calibration from SPI flash
- Player LEDs and Home button LED control
- Connection state and telemetry IPC events over WebSocket

### Wave 2 — Configuration, calibration, and logging

- App config persistence with serde JSON
- Deadzone and response curve support for sticks
- Button remap (A↔B, X↔Y Switch-to-PC layout)
- App log viewer with search, filter, copy, and clear
- Diagnostic rolling averages for signal and battery
- Stick gate calibration sweep collector

### Wave 3 — Output, build pipeline, and updater

- Virtual Xbox 360 and DualShock 4 output through ViGEmBus
- Runtime loading of `ViGEmClient.dll` with graceful fallback
- Windows `SendInput` keyboard and mouse backend
- HidHide integration for hiding the physical Pro Controller
- Auto-updater via `tauri-plugin-updater`
- NSIS installer with optional bundled HidHide/ViGEmBus driver pages
- Code signing with `signtool` and self-signed PFX support
- System tray minimize and Windows Run-key auto-start

### Wave 4 — Advanced motion, macros, and community features

- Gyro-to-mouse and gyro-to-stick mapping with smoothing and deadzone
- Flick Stick right-stick camera mode
- DSU / Cemuhook UDP motion server on port `26760`
- Macro recorder and playback engine (button/key/mouse/stick/trigger steps)
- Profile manager with per-process and per-window auto-switching
- Profile import/export JSON commands
- NFC / amiibo `.bin` emulation (540-byte PowerSaves and 572-byte raw NTAG215)
- Opt-in telemetry with allow-listed events and PII scrubbing
- Opt-in Sentry crash reporting with local test mode
- In-game overlay module (placeholder UI stub)
- Cloud / community profile sharing module (placeholder API stub)

### Known issues and blockers

- The bundled `HidHideInstaller.exe` and `ViGEmBusSetup.exe` are 0-byte placeholders. Replace them with real installer binaries before shipping.
- Self-signed code signing triggers Windows SmartScreen warnings; use a CA-issued certificate for public releases.
- The in-game overlay is not yet wired to a visible window.
- Cloud/community profile sharing returns stub results.

## [0.1.0] - pre-release

- Project scaffolding and initial research prototypes.
