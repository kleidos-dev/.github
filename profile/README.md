<!--
SPDX-FileCopyrightText: 2026 José M. Requena Plens
SPDX-License-Identifier: GPL-3.0-or-later
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Kleidos, hardware password manager: Your passwords, on a board you already own. Nine boards stand on one shelf at one scale, each showing its real Kleidos screen, first the PIN screen and then the password list: M5StickS3, M5StickC Plus2, M5StickC Plus 1.1 and M5StickC Plus SE (two buttons), M5Stack CoreInk (a wheel, e-paper screen), M5Stack CoreS3 SE and M5Stack Core2 v1.3 (touchscreen), M5Cardputer ADV (keyboard) and LILYGO T-Deck Plus (keyboard, trackball and touchscreen).">
</picture>

**Free firmware that turns one of ten small ESP32 boards from M5Stack and LILYGO into a hardware password manager.** It keeps your passwords encrypted on the board and types the one you pick into your computer or phone over Bluetooth, only after you unlock the board itself. No app, no cloud.

**[Not released yet](https://kleidos.dev/roadmap/).** The firmware's source is private while the first release is prepared.

**Public now:** [boards](https://github.com/kleidos-dev/boards) (drawings, schematics and 3D models of the boards) · [brand](https://github.com/kleidos-dev/brand) (logo, type, colors and press kit, and the profile images and preview cards of its `social/` pack, which moved there from the social repository).

<sub>**ESP32-S3:** [M5StickS3](https://kleidos.dev/overview/sticks3/) · [M5Cardputer&nbsp;ADV](https://kleidos.dev/overview/cardputer/) · [M5Cardputer&nbsp;v1.1](https://kleidos.dev/overview/cardputer/) · [LILYGO&nbsp;T&#8209;Deck&nbsp;Plus](https://kleidos.dev/overview/tdeck-plus/) · [M5Stack&nbsp;CoreS3&nbsp;SE](https://kleidos.dev/overview/cores3-se/)<br>**ESP32:** [M5StickC&nbsp;Plus2](https://kleidos.dev/overview/m5stickc-plus2/) · [M5StickC&nbsp;Plus&nbsp;1.1](https://kleidos.dev/overview/m5stickc-plus1/) · [M5StickC&nbsp;Plus&nbsp;SE](https://kleidos.dev/overview/m5stickc-plus-se/) · [M5Stack&nbsp;CoreInk](https://kleidos.dev/overview/coreink/) · [M5Stack&nbsp;Core2&nbsp;v1.3](https://kleidos.dev/overview/m5stack-core2-v13/)<br>Want another board? Ask in [New board requests](https://github.com/orgs/kleidos-dev/discussions/categories/new-board-requests).</sub>

**Read more on [kleidos.dev](https://kleidos.dev/):**

- [Overview](https://kleidos.dev/overview/): how Kleidos works, the ten boards it runs on, how each one unlocks, and what it does not do yet.
- [Compared](https://kleidos.dev/overview/compared/): Kleidos beside an OnlyKey, a YubiKey 5 and the other password managers built on a small board, row by row, each cell with the source it is read from.
- [Security](https://kleidos.dev/security/): the threat model, the controls that answer each threat, the CVE register and the accepted risks.
- [Measurements](https://kleidos.dev/measurements/): the current each board draws from its own battery, state by state, and what is not measured yet.
- [Firmware reference](https://api.kleidos.dev/firmware/): the firmware's reference documentation, without its source.
- [Recordings](https://kleidos.dev/recordings/): one board of each kind on its own screen, a walk through the admin panel, and how each was made. Also on [YouTube](https://www.youtube.com/@kleidos) and [MakerTube](https://makertube.net/c/kleidos).
- [En español](https://kleidos.dev/es/): the site in Spanish.

**[kleidos.dev](https://kleidos.dev)** · [Discussions](https://github.com/orgs/kleidos-dev/discussions) · [Contributing](https://github.com/kleidos-dev/.github/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/kleidos-dev/.github/blob/main/CODE_OF_CONDUCT.md) · [Donate](https://github.com/kleidos-dev/.github/blob/main/CONTRIBUTING.md#helping-with-a-board)

> **Found a vulnerability?** Never report it in Discussions, in an issue, or in a pull request. Report it privately, as the [security policy](https://github.com/kleidos-dev/.github/blob/main/SECURITY.md) describes.

[![Ecosystem report: what is broken across the public repositories](https://github.com/kleidos-dev/.github/actions/workflows/ecosystem.yml/badge.svg)](https://github.com/kleidos-dev/.github/actions/workflows/ecosystem.yml)

<sub>Kleidos is licensed under [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html); each repository states its own license in its `LICENSE` file.</sub>
