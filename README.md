# Zyra Browser

A custom Android browser for **aarch64** phones, built **on top of Chromium — not from scratch**.
Base engine: [Cromite](https://github.com/uazo/cromite) (an actively maintained, debloated Chromium/Android fork).

> **Status: baseline stage.** The current published APK is the **upstream Cromite arm64 build**,
> used as the working starting point. Our own patches (extensions, further debloat, bottom URL bar)
> are not applied yet. This is deliberately honest — see [Roadmap](#roadmap).

## Target device

- **Samsung Galaxy A26 5G**
- SoC: **Exynos 1380** (Cortex-A78 + Cortex-A55, ARMv8-A / aarch64)
- Android 15 (One UI 7)
- Build target: `target_cpu = "arm64"` — stock ARM64, no special SoC flags needed.

## Why "not from scratch"

Writing a browser engine (HTML/CSS layout, a JS engine, networking, sandboxing) is thousands of
person-years. Every practical "custom browser" is a shell over an existing engine. We fork Chromium
via Cromite and apply a small, maintainable patch set on top.

## Goals

| # | Feature | How | Priority |
|---|---------|-----|----------|
| 1 | **Chrome Web Store extensions** (incl. MV2 for uBlock Origin) | Port the [Kiwi Browser](https://github.com/kiwibrowser) extensions patch set onto Cromite — **not written from scratch** | High |
| 2 | Finish debloat (Google phone-home, sign-in, Discover feed) | Extend Cromite's existing patches | Medium |
| 3 | Bottom address bar + swipe gestures (back / tab switch) | UI patches | Medium |
| 4 | AI sidebar (page summary / chat) | v2 — later | Low |

## Extensions: the plan (not from scratch)

Chromium's extension subsystem is disabled in Android builds via `enable_extensions` and has no
`chrome://extensions` UI or CRX loader. Kiwi Browser re-enabled and adapted all of this for Android
and **open-sourced the patches**. We port that patch set onto Cromite and keep **Manifest V2**
support so full uBlock Origin keeps working.

## Build

Chromium is far too large to build on a phone or on free GitHub-hosted runners
(~100 GB disk, hours on many cores). See [.github/workflows/build.yml](.github/workflows/build.yml)
— the workflow is structured to run on a **self-hosted runner** (or a large paid runner), based on
Cromite's own build tooling.

## Roadmap

- [x] Pick base engine (Cromite) and target (Exynos 1380 / arm64)
- [x] Publish upstream Cromite arm64 baseline APK (GitHub Release)
- [ ] Stand up a self-hosted build runner
- [ ] Reproduce a clean Cromite build from source
- [ ] Port Kiwi extensions patch set → working Chrome Web Store extensions
- [ ] Keep MV2 alive (uBlock Origin)
- [ ] Finish debloat
- [ ] Bottom URL bar + gestures
- [ ] AI sidebar (v2)

## Install the baseline

Grab `arm64_ChromePublic.apk` from the [latest Release](../../releases/latest) and sideload it on the A26.

## Credits

- [Cromite](https://github.com/uazo/cromite) — base fork
- [Kiwi Browser](https://github.com/kiwibrowser) — extensions patch set
- The Chromium project
