# NovaStar VX1000 Pro

Bitfocus Companion module for the **NovaStar VX1000 Pro** LED video processor. Controls the device through its embedded Unico HTTP interface on port 19999.

The upstream community implementation has been tested on VX400 Pro (firmware V1.3.0, Unico V2.2.B1). VX1000 Pro is listed as a target but has not been hardware-verified by the upstream author. Validate commands on your unit before relying on them for a live show.

## Setup

1. Add a new **Novastar VX Pro** connection.
2. Fill in **Device IP** (e.g. `10.201.100.80`). Everything else can stay at defaults.
3. Save. The module logs in as `admin` (default password `123456`) and fetches the preset and screen lists automatically.

| Field | Default | Notes |
|---|---|---|
| Device IP | *(required)* | The processor's LAN address |
| Unico port | `19999` | Almost always 19999 |
| Username | `admin` | Default Unico admin |
| Password (base64) | `MTIzNDU2` | Base64 of `123456` (the default) |
| Device SN | *(auto)* | Auto-resolved; only set if you have multiple VX Pro units |

## Actions

- **Recall preset** — dropdown of live presets from the device
- **FTB (Fade to Black)** — On / Off / Toggle, per-screen or all, with fade time
- **Freeze** — On / Off / Toggle, per-screen or all
- **Set brightness** — 0–100%, per-screen or all
- **Adjust brightness** — increase or decrease by 0.1–100%, per-screen or all; default step is 0.1%
- **Refresh preset list** — manual re-fetch

## Feedbacks (button color reflects state)

- **FTB is active** — red when FTB is on
- **Freeze is active** — blue when Freeze is on
- **Preset is active** — green on the button of the last-recalled preset

State is tracked based on commands this module sends. If someone changes state from the Unico UI or a physical console, the feedbacks won't update until you send a new command from Companion.

## Variables

- `device_name`, `device_sn` — from the device
- `preset_count`, `screen_count`
- `ftb_state`, `freeze_state` — `on` / `off`
- `active_preset` — name of the last recalled preset
- `brightness` — last-set brightness percent

For **Adjust brightness**, the module reads the current brightness from the controller over TCP 5200 when it has no value yet (for example after startup). The readback is byte-scaled, so it is rounded to the nearest 0.5%; subsequent 0.1% steps use the precise value tracked from Companion commands. If the initial read fails, the action logs an error and does not change brightness. Values are clamped to 0–100%.

## Built-in preset templates (drag-and-drop)

Pre-built button templates appear under **Presets** in Companion:
- One button per preset defined on the device (with active-state feedback)
- FTB Toggle / On / Off (all screens)
- Freeze Toggle (all screens)
- Brightness 25% / 50% / 75% / 100%

## Known limitations

- **No live device polling.** Feedbacks reflect the last command this module sent, not the device's actual state.
- **Cut / Take, Source select, Layer on-off** are not exposed as single-endpoint actions on the VX Pro Unico API. Achieve them via preset recall.
- **Multi-controller setups** (multiple VX Pro units on one network) are not tested.

## Reporting issues

Please include the Companion log (Log tab) and the exact action + preset / screen involved. Repo: [github.com/colin-cd72/companion-module-novastar-vx-pro](https://github.com/colin-cd72/companion-module-novastar-vx-pro).
