# Axial (adammck's fork)

This is a personal fork of [consi/axial](https://github.com/consi/axial), the
open-source 3Dconnexion SpaceMouse driver for macOS. Unless you need one of the
changes below, use upstream. Its
[README](https://github.com/consi/axial#readme) covers the supported devices,
building, installing and the APIs, and all of it applies here.

## What this fork changes

- **SpaceMouse Wireless Bluetooth Edition (`256f:c63a`), over USB and
  Bluetooth.** Proposed upstream in
  [consi/axial#18](https://github.com/consi/axial/pull/18). Branch: `bluetooth`.
- **The Command menu under Buttons is sorted by label.** Not yet proposed
  upstream. Branch: `sorted-commands`.

Everything else is upstream as of commit `b6b391a` (30 October 2026).
