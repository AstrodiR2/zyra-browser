# patches/

Our patch set applied **on top of Cromite** (which is itself on top of Chromium).
Nothing here is written from scratch — the extensions work is a **port of the Kiwi Browser
patch set**.

## Planned structure

```
patches/
  extensions/   # ported Kiwi patches: re-enable enable_extensions on Android,
                # chrome://extensions UI, CRX loader by ID, action popups, KEEP MV2
  debloat/      # remove remaining Google phone-home / sign-in / Discover feed
  ui/           # bottom address bar, swipe gestures (back / tab switch)
```

## How to add a patch

1. Make the change inside the Chromium source tree during a build.
2. `git diff > patches/<area>/NNNN-short-description.patch`
3. The build workflow applies these in order after Cromite's own series.

## Source of the extensions patches

Kiwi Browser open-sourced its Android extensions implementation. We rebase those diffs
onto the Chromium revision that Cromite currently pins, resolving conflicts as Chromium moves.
Manifest V2 support is intentionally retained so full uBlock Origin keeps working.
