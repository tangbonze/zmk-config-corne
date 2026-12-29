# zmk-config-corne

**English** · [简体中文](./README.zh-CN.md)

> **Current branch:** **`zmk-vial`** — Official ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial)

Unified ZMK firmware repository for the **Corne** split keyboard, maintained across three branches: **`zmk-studio`** (default), **`DYA`**, and **`zmk-vial`**.

> **Common across all branches:** **BLE-preferred output** by default via [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) (automatic USB fallback whenever BLE is disconnected; `&out OUT_TOG` switches at runtime), plus **USB Raw HID (`0xFF69`)** via [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid) for automatic detection, version checking, and one-click DFU in **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**.

## Firmware Branches & Comparison

| Branch | ZMK Base | Configurator | Connection | Key Features | Variants |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (default)`](https://github.com/tangbonze/zmk-config-corne/tree/zmk-studio) | Official ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB (unlocked by default) | Stable official ZMK release, visual keymap & layer editing, minimal footprint | OLED + nice!view |
| [`DYA`](https://github.com/tangbonze/zmk-config-corne/tree/DYA) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB & Web Bluetooth | Runtime macros/combos/tap dance, BLE profile manager, OS detection & auto default layer, chatter diagnostics, watchdog, battery history, ZMK KeyTester (WebHID) | OLED + nice!view |
| **`zmk-vial`** (current) | Official ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial desktop | USB + BLE (Vial desktop) | QMK/Vial-compatible keymap, 16 macros, 8 tap dances, 8 combos, 8 key overrides, matrix tester, QMK settings | OLED + nice!view |

## About Corne

[Corne](https://github.com/foostan/crkbd) (crkbd) is a 42-key (3×6 column-staggered + 3 thumb keys per half) open-source split ergonomic keyboard designed by foostan.

This repo targets the **[Corne V4 Pro-Micro Edition](https://github.com/klouderone/CorneV4ProMicroEdition)** (MX matrix, wireless nice!nano v2).

| Item | Detail |
| --- | --- |
| Microcontroller | nice!nano v2 / Pro Micro footprint nRF52840 |
| Layout | 42 keys (3×6 + 3 thumb keys per half, MX matrix) |
| Display | Onboard 0.91" SSD1306 OLED **or** nice!view adapter |
| Split Role | **Left = Central** (USB/BLE/configurator), **Right = Peripheral** |
| Underglow | Disabled (`CONFIG_ZMK_RGB_UNDERGLOW=n`) |
| USB / BLE Name | Product: **`Corne by Keebnerd`** · Manufacturer: **`Keebnerd`** · BLE: **`Corne`** |

> **Hardware warning:** Official foostan Corne V4 has an onboard RP2040 and cannot use nice!nano firmware. Also never connect TRRS while a battery is attached.

## Firmware Variants (`zmk-vial`)

Download from **[GitHub Releases (`zmk-vial-v1.1.5`)](https://github.com/tangbonze/zmk-config-corne/releases/tag/zmk-vial-v1.1.5)**, **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**, or **GitHub Actions → latest run → Artifacts → `zmk-firmware`**:

| Artifact | Half | Description |
| --- | --- | --- |
| `corne_left_oled.uf2` | Left (central) | Onboard SSD1306 OLED |
| `corne_right_oled.uf2` | Right (peripheral) | Onboard SSD1306 OLED |
| `corne_left_niceview.uf2` | Left (central) | nice!view adapter (SSD1306 disabled) |
| `corne_right_niceview.uf2` | Right (peripheral) | nice!view adapter (SSD1306 disabled) |
| `settings_reset.uf2` | Either half | Clear saved pairing & runtime settings |

### Flashing Steps
1. Connect one half over USB and double-tap the Reset button to enter UF2 bootloader mode.
2. Drag the matching `.uf2` file onto the mounted USB drive (left = central, right = peripheral).
3. If the halves fail to pair after switching firmware branches, flash `settings_reset.uf2` on both halves first, then re-flash the normal firmware.

> ⚠️ Always flash each half's matching file (left = central, right = peripheral). Swapping central/peripheral firmware leaves the keyboard unresponsive.

## Using Vial (ZMK-Vial)

1. Flash both halves (left = central, right = peripheral).
2. Connect the **left half** (`Corne by Keebnerd`) over **USB** and open [Vial](https://vial.rocks/) or the Vial desktop app. For wireless editing, pair over Bluetooth and click **Connect Bluetooth** in a BLE-capable Vial desktop build (`CONFIG_FT_VIAL_BLE=y`).
- **Keyboard name:** `Corne by Keebnerd` (BLE: `Corne`, USB manufacturer: `Keebnerd`; definition: `config/ft_vial/corne_ft/ft_vial_keyboard.h`)
- **Unlock combo:** Hold the two top-left keys on the left half (default `TAB` and `Q`) when Vial asks to unlock

### Vial Features
- Real-time keymap & layer editing (persisted on-keyboard via ZMK runtime keymap settings)
- **16 Macros** (1024 B), **8 Tap Dances**, **8 Combos**, **8 Key Overrides**
- Built-in **Matrix tester**, Bluetooth keys (under **User**), and partial QMK settings

## Keymap Layout

Generated by [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) and automatically updated by `.github/workflows/keymap_drawer.yml`.
Full combined diagram: [`keymap-drawer/corne.svg`](keymap-drawer/corne.svg).

| Index | Layer | Contents | Activation |
| --- | --- | --- | --- |
| 0 | `default` | Base QWERTY (`&mo 1` left thumb, `&lt 2 BACKSPACE` right thumb) | Base layer |
| 1 | `lower` | Numbers, arrows, volume controls, `&mo 0` escape | Hold left thumb #2 (`&mo 1`) |
| 2 | `raise` | Symbols, BT profiles 0–2, `&out OUT_TOG`, `&mo 3` / `&mo 0` | Hold right thumb #2 (`&lt 2 BACKSPACE`) |
| 3 | `adjust` | `F1`–`F12`, brightness, media, volume, `&bootloader`, `&out OUT_TOG` | Hold `LOWER` + `RAISE` or `&mo 3` on `raise` |

**Default layer (`default`)**

![default layer](keymap-drawer/layers/default.svg)

**LOWER layer (`lower`)**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE layer (`raise`)**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST layer (`adjust`)**

![adjust layer](keymap-drawer/layers/adjust.svg)

## Firmware Build

Prebuilt `.uf2` files are available under [GitHub Releases (`zmk-vial-v1.1.5`)](https://github.com/tangbonze/zmk-config-corne/releases/tag/zmk-vial-v1.1.5), [KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/), or **Actions → latest `zmk-vial` run → Artifacts → `zmk-firmware`**.

To build locally with ZMK `main` + `tangbonze/zmk-vial`:
```bash
west init -l config
west update
west zephyr-export
# Build entries match build.yaml (board: nice_nano//zmk)
```

## Dependencies

- [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk) (`main`)
- [tangbonze/zmk-vial](https://github.com/tangbonze/zmk-vial)
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid) (`0xFF69` USB Raw HID)
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority) (BLE-preferred output)

## License

MIT
