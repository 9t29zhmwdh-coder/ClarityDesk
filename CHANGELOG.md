# Changelog

All notable changes to ClarityDesk are documented here.

## [1.3.11] - 2026-12-06

### Changed

Dependency and CI updates merged since v1.3.10, each with green checks:

- ci(dependabot): monatlich und gruppiert (#110)
- chore(ci): bump the actions group across 1 directory with 6 updates (#111)
- chore(deps): bump the cargo group with 7 updates (#112)
- fix(deps): Tauri-Pakete in Cargo.lock auf dem Release-Stand halten (#113)
- chore(deps): bump the npm group across 1 directory with 11 updates (#103)

---

## [1.3.10] - 2026-12-05

### Fixed

The v1.3.9 tag produced no installers: a lockfile update moved the Tauri Rust crates to a newer minor than the npm packages, so the release build failed. This version restores the Tauri versions of the last published release and keeps the security updates.

### Changed

Dependency and CI updates merged since v1.3.9, each with green checks:

- fix(deps): Tauri-Stand des letzten Releases wiederherstellen, Sicherheitsupdates behalten (#108)

---

## [1.3.9] - 2026-12-05

### Changed

Dependency and CI updates merged since v1.3.8, each with green checks:

- security(deps): Lockfile auf kompatiblen Stand heben (Dependabot-Warnungen, cargo audit) (#106)

---

## [1.3.8] - 2026-10-12

### Changed

Dependency and CI updates merged since v1.3.7, each with green checks:

- chore(deps): bump the cargo group across 1 directory with 4 updates (#85)
- chore(deps): bump the npm group across 1 directory with 5 updates (#86)
- chore(ci): bump the actions group with 5 updates (#87)
- chore(deps): bump source-map-js from 1.2.1 to 1.2.2 in /frontend (#89)

---

## [1.3.7] - 2026-10-11

### Fixed

- The OpenSSF Scorecard badge in the README showed a broken image on GitHub. The live badge is fetched through GitHub's image proxy, which gives up after four seconds, and the Scorecard lookup behind it often takes longer. The badge is now a small image stored in `docs/badges/` with the score of the last release, so it always loads.

---

## [1.3.6] - 2026-10-11

### Fixed

- The OpenSSF Scorecard badge in the README (English and German) showed a broken image on GitHub. The Scorecard API answers with a redirect to shields.io, which GitHub's image proxy does not follow reliably. The badge now points at shields.io directly.

---

## [1.3.5] - 2026-10-11

### Removed

- The coverage badge, the CI jobs behind it and the `badges` branch. The measured line coverage of `cd-core` and `cd-cli` was 40 percent, and a badge for a number the project does not want to chase only adds noise.

---

## [1.3.4] - 2026-10-11

### Added

- A coverage badge in the README. The CI job measures line coverage of `cd-core` and `cd-cli` with `cargo tarpaulin` and, on pushes to `main` only, writes the number to a small JSON file on the `badges` branch, which the badge reads. No third-party service and no token beyond the workflow's own are involved.

### Removed

- The upload to Codecov. The repository was never activated there, so the upload went nowhere.

---

## [1.3.3] - 2026-09-30

### Changed

- Dependabot no longer raises minor and major updates of the Tauri stack, neither for the Rust crates (`tauri`, `tauri-*`) nor for the npm packages (`@tauri-apps/api`, `@tauri-apps/plugin-*`). The Tauri CLI refuses to build when a crate and its npm package differ in major or minor version, Dependabot raises the two sides in separate pull requests, and the regular CI never runs `tauri build`, which is how the failed 1.3.2 build came about. Patch updates still arrive on both sides. Minor and major updates of the Tauri stack are now made by hand, both sides in one change.

### Fixed

- The release build of 1.3.2 failed on all three platforms. The npm group merged into 1.3.2 raised `@tauri-apps/api` to 2.12.0, while the Rust crate `tauri` stayed on 2.11.6, and the Tauri CLI refuses to build when the two are on different minor versions. The tag v1.3.2 exists, but no binaries were published for it. The Rust side now matches: `tauri` 2.12.0 with `tauri-build` 2.7.0 and `tauri-plugin-global-shortcut` 2.4.0, together with the crates they pull in. 1.3.3 contains everything that 1.3.2 was meant to ship.

---

## [1.3.2] - 2026-09-30

### Changed

Dependency and CI updates merged since v1.3.1, each with green checks:

- chore(deps): bump typescript from 5.9.3 to 7.0.2 in /frontend (#59)
- chore(deps): bump the npm group across 1 directory with 3 updates (#79)

---

## [1.3.1] - 2026-09-27

### Changed

Dependency and CI updates merged since v1.3.0, each with green checks:

- chore(ci): bump the actions group across 1 directory with 5 updates (#73)
- chore(deps): bump the npm group across 1 directory with 9 updates (#75)
- chore(deps): bump the cargo group across 1 directory with 6 updates (#76)

---

## [1.3.0] - 2026-09-24

A review found that ClarityDesk could not do what its README promised. This release makes it work and trims the README to what was tested.

### Fixed

- OCR never found any text with Tesseract 5 (released 2021): the parser expected single quotes where Tesseract writes double ones, so every capture came back empty. It now reads both, keeps line breaks instead of gluing a paragraph into one line, and decodes `&lt;`, `&gt;` and `&amp;`. Tested against real Tesseract 5.5 output kept in `crates/cd-core/tests/fixtures`.
- The capture button photographed ClarityDesk itself. The window now hides, the screen is captured, and the window comes back.
- An app started from Finder did not find Tesseract, because macOS gives it a PATH without Homebrew. The usual install locations on macOS and Windows are searched.
- With Homebrew's `tesseract` (English only) the default `eng+deu` made Tesseract fail and the app showed an empty result without a word. Missing languages are now dropped with a warning, and if none is left the error says to install `tesseract-lang`. OCR errors are shown instead of being swallowed.
- Settings were kept in memory only and lost on every restart. They are saved now, and the consent is asked once.
- After a failed analysis, every later one was refused with "Analysis already running" until the app was restarted.
- Every OCR paragraph went to the model on its own, one after the other, so a full screen took minutes and a compiler error was explained piece by piece. Blocks are merged into at most six prompts; in Dev mode the whole screen is one story. A real run on a Rust compiler error: one correct answer in about 5 seconds.
- Explanations always came in English; they now come in the target language.
- The release profile sat in `src-tauri/Cargo.toml`, where cargo ignores it, so releases were never built optimized. It now applies from the workspace root, without stripping build-time libraries.
- The macOS app could never be granted Screen Recording. The bundle was only linker-signed, under a random identity (`claritydesk_app-<hash>`) instead of `ch.raystudio.claritydesk`, so the switch in System Settings never applied to the running app; the published 1.2.2 DMG has the same defect. The bundle is now ad-hoc signed as a whole (`signingIdentity: "-"`), under its bundle id and with its resources sealed.
- Without the permission macOS returns a blank picture, which showed as "no text found". ClarityDesk now asks macOS first, which also lists it in System Settings, and reports the missing permission; an all-one-colour capture is reported the same way.
- The analysis view crashed to an empty window as soon as a result had a block: the page tested `"code" in blockType`, but simple block types arrive as a string (`"terminal"`). This was never noticed because OCR had never returned a block. One or two answers now open right away.
- The dashboard showed fixed hotkeys instead of the configured ones, the interface ignored the system language, and `frontend/package.json` still said 1.0.8.

### Added

- System-wide hotkeys that work: capture the window in front, from any app, analyze it and bring ClarityDesk forward with the result. The settings show which shortcuts the system refused.
- Region: drag a rectangle over a capture to read only that part.
- App profiles that are read: browsers translate, terminals and code editors explain, and JSON files in the `profiles` folder add or override apps.
- `claritydesk image <file>` in the CLI to explain a screenshot you already have.
- The dashboard says when the configured model is not installed and how to pull it.

### Changed

- Default model `qwen3.5:4b-mlx` on a Mac and `qwen3.5:4b` elsewhere, the model LifeSort measured, instead of `llama3.2`. Requests set a fixed 8k context (4.5 GB instead of the model's full window), turn off thinking and use a low temperature.
- Screen capture moved from the unmaintained `screenshots` crate to `xcap`, which also captures single windows.
- Tesseract reads the image from a pipe; no capture is written to disk any more.
- The page gets only `core:default` permissions and a Content Security Policy; the unused `fs` and `notification` plugins are gone.
- Default target language English; the CLI defaults match the app.

### Security

- `rustls` 0.23.43 to 0.23.45, closing RUSTSEC-2026-0285, TLS 1.3 handshake messages accepted across encryption level boundaries. It arrives through `reqwest`; `aws-lc-rs`, `aws-lc-sys` and `rustls-webpki` moved with it, nothing else in the lockfile changed. ClarityDesk talks plain HTTP to a local Ollama, so the TLS code is only reached with an HTTPS Ollama address.

### Removed

- Settings that did nothing: store captures, store results, app whitelist, capture scale, include cursor.
- `config/model-config.toml`, which nothing read, and the scaffolding files `SKELETON.md`, `TEMPLATE_NOTES.md`, `docs/scan-report.json`.
- README and privacy claims for features that did not exist.

---

## [1.2.2] - 2026-08-27

### Changed

- **Eigenes App-Icon.** Bis hierher trug jedes Werkzeug des Portfolios dasselbe RayStudio-Logo, byteweise identisch, was im Dock und in der Titelleiste nicht auseinanderzuhalten war. ClarityDesk bekommt jetzt sein eigenes Zeichen im bestehenden Hausstil: runder Rahmen mit Goldkante, tiefdunkler Grund, die Initialen in einer Didone-Serife, der goldene Strahl mit Funkeln darueber.

  Zwei Fassungen, wie es Apple und Microsoft ebenfalls halten: ab 128 Punkten die feine mit dem Schriftzug, darunter eine ohne. Gesperrte Versalien werden bei 32 Punkten zu einem grauen Streifen und nehmen den Initialen nur den Platz weg, den sie dort brauchen.

  Die Farbwerte stammen aus `RegistrarCheck.png`, nicht aus einer Schaetzung: Grund `#010d22`, Gold von `#a7782f` ueber `#e2c47e` nach `#ca9f4d`. Die SVG-Quellen liegen unter `src-tauri/icons/source/`, damit sich das Zeichen spaeter aendern laesst, ohne es nachbauen zu muessen.

### Security

- `h2` 0.4.15 auf 0.4.19, schliesst RUSTSEC-2026-0258, unbegrenzte leere DATA-Frames. Die Meldung erschien am 2026-08-17, nach dem letzten Durchlauf dieses Projekts, und fiel deshalb beim naechsten Build auf, nicht durch eine Aenderung hier. `h2` kommt ueber `reqwest` und `hyper` herein; gehoben wurde gezielt nur dieses eine Paket.

- Nebenbei zieht `Cargo.lock` die Versionen der eigenen Crates nach. Sie standen dort noch auf einem aelteren Stand als in `Cargo.toml`, waren also seit mehreren Releases nicht mehr synchron.

---

## [1.2.1] - 2026-08-05

### Added

- A smoke test in CI: the application is built, started, and checked to still be running five seconds later. Until now the pipeline only ever established that the code compiles. A program that builds cleanly and dies on launch would have passed every check and been discovered by whoever downloaded it.
- It runs on Linux and macOS. The Linux job needs `xvfb`, since a GTK window closes immediately without an X server, and that would produce a failure the runner invents rather than one the code has.
- The test also fails on a panic in the output even when the process survives, because a background task that dies quietly leaves the window open and useless.

---

## [1.2.0] - 2026-08-04

### Changed

- `lucide-react` 0.468 to 1.28, the first stable major. All thirteen icons this frontend imports were checked against the package under both versions and all thirteen are present in both.
- `github/codeql-action` 4.37.3 to 4.37.4 and `actions/attest` 4.2.0 to 4.2.1, merged separately and carried by this version.

---

## [1.1.1] - 2026-08-03

### Fixed

- Corrects a claim in the 1.1.0 entry. It said that leaving `rounded` in place would have halved every corner radius, because version 4 shifted the scale. That is wrong. Measured directly under Tailwind 4.3.3: `rounded` is still 0.25rem and is kept as an alias. The scale did shift, but under the name `rounded-sm`, which now means 0.25rem where it meant 0.125rem before. The dangerous case is source that already used `rounded-sm`, and this repository never did, so the rename changed nothing visually. The migration itself was correct; the reason given for it was not.

---

## [1.1.0] - 2026-08-03

### Changed

- Vite 6 to 8 and @vitejs/plugin-react 4 to 6. Vite 8 replaces Rollup with Rolldown and no longer ships esbuild, so the build config had to stop naming that minifier: it now takes whatever Vite brings, which is oxc. Output went from 228 kB of JavaScript to 221 kB and the build from 1.02s to 0.23s.
- Tailwind CSS 3 to 4. `tailwind.config.ts` is gone; the eleven custom colours and the mono stack are theme variables in the stylesheet now, and the four button classes moved from a components layer to `@utility`. autoprefixer is no longer a dependency because version 4 prefixes itself.
- Three occurrences of `rounded` became `rounded-sm`. Version 4 shifted the radius scale by one step, so the old name would have halved those corners without any error appearing.

---

## [1.0.14] - 2026-08-02

### Changed

- React 18 to 19, together with `react-dom` and both type packages. Dependabot had split these across separate pull requests and neither could be merged alone: `@types/react-dom` 18 requires `@types/react` 18, so raising either one left npm unable to resolve the peer dependency. All four move together here.
- No code changes were needed, checked against the list of things React 19 removes rather than assumed: `createRoot` is already in use, and there are no string refs, no `propTypes`, no argument-less `useRef`, no `forwardRef`, no `defaultProps` and no callback refs. Typecheck and production build both clean.

---

## [1.0.13] - 2026-08-01

### Changed

- `reqwest` 0.12.28 to 0.13.4, plus `thiserror` 1.0.69 to 2.0.19 and `base64` 0.22.1 to 0.23.0, all merged since 1.0.12 and carried by this one version rather than a release each.
- The `reqwest` step replaces the TLS stack rather than merely raising a number: `native-tls`, `openssl`, `openssl-sys` and `openssl-macros` leave the tree, and `rustls-platform-verifier`, `rustls-native-certs` and `aws-lc-rs` take their place. It costs this application nothing, because it only ever talks to `http://localhost:11434`, so no certificate is verified at any point. What it buys is the removal of OpenSSL: only `openssl-probe` remains, and that crate merely locates the system certificate directory.

---

## [1.0.12] - 2026-08-01

### Changed

- Dependabot no longer retries the `glib` update it cannot perform. GHSA-wrw7-89jp-8q8g is fixed in 0.20, and this project cannot reach it: `tauri` 2.x pins `gtk ^0.18`, `gtk` 0.18 requires `glib ^0.18`, and no patched 0.18.x exists, so cargo rejects the upgrade rather than resolving it. Three attempts had already failed identically, each one a red run on `main` that carried no information. Only the unreachable versions are ignored, so a backported 0.18.x fix would still arrive, and the advisory itself stays visible in the Security tab. The block goes away when Tauri moves to gtk-rs 0.20, the condition already recorded in `SECURITY.md`.

---

## [1.0.11] - 2026-07-31

### Fixed

- CI checked only macOS while the release builds for macOS, Linux and Windows. The AppImage and the Windows installer went out without ever having been compile-checked, so a fault appearing only on those platforms would have surfaced in a user's download rather than in a pull request. `check` now runs as a matrix over all three. The Linux runner installs the same GTK and WebKit packages the release workflow installs, since Tauri does not build without them.
- The `solo-main-protection` ruleset now requires `Check (ubuntu-latest)`, `(macos-latest)` and `(windows-latest)` instead of the old single `Check`. Renaming a job without moving the required context leaves every later pull request permanently unmergeable while looking green.

---

## [1.0.10] - 2026-07-31

### Added

- `SECURITY.md` records GHSA-wrw7-89jp-8q8g against `glib` 0.18.5, which cannot be fixed from this repository because Tauri 2.11.5 pins `gtk ^0.18` and no patched 0.18.x exists. The entry states the dependency path, the failed upgrade attempt, the exposure, and what would end it.

### Fixed

- The supported-versions table still listed `0.1.x`, a line that no longer exists.

---

## [1.0.9] - 2026-07-31

### Changed

- Both READMEs now open with the three situations the tool exists for, all variants of text that sits in front of you and cannot be selected, rather than with the category "universal display interpreter". A short paragraph says the obvious thing: if the text is selectable, copy it and skip the OCR.

---

## [1.0.8] - 2026-07-30

### Added

- `Cargo.lock` is committed. It was listed in `.gitignore`, so every build resolved dependencies afresh and no two builds were guaranteed to use the same versions. For an application rather than a library the lock file belongs in the repository: it is what makes a release reproducible and what lets a security advisory be checked against what actually shipped.

---

## [1.0.7] - 2026-07-29

### Added

- `frontend/src/vite-env.d.ts`, referencing `vite/client`. Vite has always declared modules for `*.css` and the other asset types it handles, but nothing in this project pulled that declaration in. TypeScript 5 accepts the untyped side-effect import of `index.css` regardless, so the gap stayed invisible; TypeScript 7 rejects it with `TS2882`. The file belongs to Vite's own project scaffold and was simply missing, so this closes an existing hole rather than preparing for a specific upgrade.
### Security

- The release workflow no longer grants `contents: write` for its whole run. The permission moves to the one job that publishes the release, and everything else runs with `contents: read`. OpenSSF Scorecard scores the Token-Permissions check 0 out of 10 whenever any workflow holds a top-level write permission, regardless of how little of the run needs it, so this single line was what held the check at zero.

---

## [1.0.6] - 2026-07-29

### Changed

Dependency and workflow updates merged since 1.0.5:

- chore(ci): bump the actions group across 1 directory with 3 updates
- chore(deps): bump autoprefixer

---

## [1.0.5] - 2026-07-28

### Fixed

- The CodeQL job requested `packages: read`, `actions: read` and `contents: read` at job level, repeating grants the workflow level already provides. OpenSSF Scorecard counts that as excessive token permissions and scores `Token-Permissions` at 0 out of 10 for it. The job now requests only `security-events: write`, which is the one grant that genuinely exceeds the workflow default.

## [1.0.4] - 2026-07-28

### Changed

- CodeQL moved from GitHub's default setup to an advanced setup with a committed `.github/workflows/codeql.yml`. The default setup skips pull requests that touch no code of a given language, so a dependency pull request changing only a lock file reported `skipping` on the required `Analyze (...)` checks forever and could never be merged. The workflow runs on every pull request regardless of what changed. It also uses the `security-extended` query suite, which the default setup does not allow choosing. Required checks are unchanged: verified on `BugRadar` that all eight, the generic `CodeQL` check included, turn green under this setup.
- Dependabot now groups only minor and patch updates per ecosystem; majors arrive as individual pull requests. The previous grouping put React 18 to 19, Tailwind 3 to 4 and similar breaking changes into one pull request together with urgently needed security patches, which made the whole batch unreviewable and unmergeable. Actions stay grouped wholesale. Follows `engineering-standards` v0.11.0.

## [1.0.3] - 2026-07-28

### Security

- `postcss` updated to 8.5.24, closing a high-severity path traversal in the source map auto-loading via `sourceMappingURL` that affects all versions up to and including 8.5.17.

Applied as a normal pull request rather than by merging Dependabot's, because Dependabot pull requests cannot currently pass this repository's required checks: CodeQL runs through GitHub's default setup, which does not trigger on a pull request that only touches a lock file, so its checks report `skipping` and never turn green. Bypassing a required check is not an option per `standards/ci-cd.md` section 7, so the fix takes the route that runs the full pipeline.

## [1.0.2] - 2026-07-28

### Added

- `.github/dependabot.yml`, covering GitHub Actions, the Cargo workspace and the frontend npm packages, with grouped weekly updates. The file was missing, and without it a repository receives no version updates at all: security alerts only fire for disclosed vulnerabilities. Follows `engineering-standards` v0.10.0.

### Fixed

- `actions/checkout` was pinned to two different SHAs: v6 in `ci.yml` and `release.yml`, v7 in `scorecard.yml`. All three now use v7.0.1 with the full version in the comment, per `engineering-standards` `standards/ci-cd.md` section 2. Drift like this is what happens when one workflow is updated by a PR that does not touch the others.

## [1.0.1] - 2026-07-20

### Changed

- OpenSSF Scorecard workflow and badge.
- `copilot-instructions.md` for consistent AI-assisted contributions.
- Coverage reporting in CI (cargo-tarpaulin, scoped to the non-GUI crates).
- Split the README's security/CI badges onto their own line, separate from the platform/tech/AI badges (they were rendering as a single merged line).

## [1.0.0] - 2026-07-17

First stable release: a real, packaged, installable distribution exists
for end users. Real macOS/Windows/Linux installers (DMG, NSIS, AppImage/deb/rpm).

## [0.2.9] - 2026-07-17

### Changed
- CI: added an explicit `permissions: contents: read` block to the workflow(s) that were missing one (CodeQL `actions/missing-workflow-permissions`), narrowing the default GITHUB_TOKEN scope.

## [0.2.8] - 2026-07-13

### Added

- Documented the EN/DE language toggle in README.md/README.de.md; it was already implemented and working but not mentioned.

## [0.2.7] - 2026-07-12

### Fixed

- `.cargo/config.toml` had an unscoped `[build]` section applying macOS-only linker flags (`-C link-arg=-undefined -C link-arg=dynamic_lookup`) to every target, including Windows and Linux. This broke the very first cross-platform release build (v0.2.6): the Windows build failed with `LINK1181: cannot open input file 'dynamic_lookup.obj'` because that flag is meaningless to MSVC's linker. Removed the unscoped entry; the target-scoped `[target.aarch64-apple-darwin]`/`[target.x86_64-apple-darwin]` entries (which are correct) are unchanged.

## [0.2.6] - 2026-07-12

### Added

- Release workflow (`.github/workflows/release.yml`): builds and attaches macOS (DMG), Windows (NSIS installer), and Linux (AppImage) bundles to a GitHub Release on every tag push. Previously, no release ever had an installer attached.
- README/README.de.md: Download section linking to the latest release's installers.

### Fixed

- All GitHub Actions in `ci.yml` pinned to a commit SHA, matching the portfolio's Action Pinning standard.

## [0.2.5] - 2026-07-11

### Fixed

- Removed an eszett and em-dashes from TEMPLATE_NOTES.md, ARCHITECTURE.md, CONTRIBUTING.md, SKELETON.md, docs/scan-report.json, and three Rust source files. The project uses Swiss German orthography (ss, not ß).

## [0.2.4] - 2026-07-11

### Fixed

- SemVer correction: v0.1.1 added a genuine new feature (full English/German UI translation) but was versioned as a patch. Renumbered v0.1.1 through v0.1.4 to v0.2.0 through v0.2.3 (same commits, tags and releases recreated at identical SHAs), per the portfolio's SemVer discipline (patch = fix, minor = feature, major = finished product).

## [0.2.3] - 2026-07-11

### Added

- Documented Dual-Licensing assessment (Community-only) in ROADMAP.md.

### Fixed

- Removed em-dashes from ROADMAP.md and SECURITY.md headings and body text.

## [0.2.2] - 2026-07-11

### Fixed

- Updated actions/setup-node to its latest major version in CI, since GitHub is deprecating the Node.js 20 runtime and the previous version was being forced onto Node 24 and crashing during post-run cleanup.

## [0.2.1] - 2026-07-10

### Added

- Added the "New here?" beginner guide callout to README.md (moved above Features) and README.de.md (was missing)

## [0.2.0] - 2026-07-08

### Fixed

- Missing `src-tauri/capabilities/` permissions were blocking core Tauri APIs at runtime
- Wrong notification permission identifiers (`allow-notify`, `allow-check-permissions`)
- `tauri.conf.json` used an inline `infoPlist` object where a file path was expected; replaced with a proper `src-tauri/Info.plist`
- Invalid `plugins.shell` config caused a startup panic; the shell plugin was unused dead code and has been removed entirely
- Missing `thiserror` and `tracing-subscriber` (`env-filter`) dependencies
- A local `Result<T>` alias was shadowing `std::result::Result` in the `Serialize` impl for `AppError`
- Main window did not reliably appear on launch; added explicit activation policy and `show()`/`set_focus()` in the setup hook
- CI previously excluded the Tauri app crate from checks, hiding all of the above

### Added

- Full English/German UI translation (`useLangStore`, language toggle)
- README onboarding sections: how it runs, screenshot, in practice, uninstall/cleanup

## [0.1.0] - 2026-06-14

### Added

- Initial release, framework preview
- Screen capture: full screen, active window, custom region
- Tesseract OCR integration with HOCR block parsing
- Block classifier: Code, Terminal, Log, Paragraph, Table, UI
- Ollama REST client with mode-specific prompt templates
- Modes: Language (translation), Dev (code/log/terminal), Smart (auto-detect)
- App profiles: per-application mode presets (VS Code, Browser, Terminal)
- Side-panel view: original vs. analyzed content
- Tauri v2 desktop shell (macOS, Windows, Linux)
- CLI tool: `claritydesk capture|translate|status`
- System-wide hotkeys for capture and mode switching
- Bilingual README (English + German)
- MIT License
