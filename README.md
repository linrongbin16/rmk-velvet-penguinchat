# rmk-velvet-penguinchat

RMK firmware for the **Velvet** split keyboard (Penguinchat), targeting
nice!nano v2 (nRF52840). The keyboard is configured in `keyboard.toml` and can
be edited live through [rmk-gui](https://github.com/liyang8246/rmk-gui) using
RMK's Rynk protocol (0.3).

## Hardware

| Item | Value |
| --- | --- |
| MCU | nRF52840, Adafruit nRF52 UF2 bootloader (nice!nano v2) |
| Halves | left = **central** (USB + BLE), right = **peripheral** (BLE) |
| Matrix | 4 rows x 6 cols per half, col2row (RMK default `row2col = false`), 46 keys total |
| Row pins | `P1_11`, `P0_10`, `P0_09`, `P0_06` (both halves) |
| Left col pins | `P0_08`, `P0_17`, `P0_20`, `P0_22`, `P0_24`, `P1_00` |
| Right col pins | `P1_00`, `P0_24`, `P0_22`, `P0_20`, `P0_17`, `P0_08` |
| Battery | `vddh` on both halves |
| Flash | `0x1000..0xd4000` app, `0xd4000..0xf4000` storage, `0xf4000..0x100000` bootloader |

No display, underglow, or EXT_POWER is configured.

## Configuration

- `keyboard.toml` — hardware, physical layout, 8 keymap layers, macros,
  tap-hold profiles, split and storage settings.
- `src/central.rs` / `src/peripheral.rs` — `rmk_central` / `rmk_peripheral`
  entry points.
- `memory.x` — nRF52840 flash/RAM layout.
- `build.rs` — copies `memory.x` and sets linker arguments.

### Layers

1. `Qwer_Mac`
2. `Qwer_Win`
3. `Fun`
4. `Nav`
5. `Num`
6. `Sym`
7. `Edit_Mac`
8. `Edit_Win`

### Behavior

- **Auto-shift**: `TH(..., AS)` with `normal_mode = true`, 170 ms hold and
  130 ms quick-tap.
- **Home-row mods / layer-taps**: `MT(..., HOLD)` and `LT(..., HOLD)` using
  `permissive_hold + unilateral_tap`, 220 ms hold and 175 ms quick-tap.
- Shared timing (`hold_timeout`, `quick_tap_timeout`, `gap_timeout`,
  `enable_flow_tap`, `prior_idle_time`) lives in `[behavior.morse]`; profiles
  override only what differs.
- **Macros**: 8 static RMK macros (`Macro(0)`..`Macro(7)`) for the Num/Sym
  symbol pairs.
- **Keys**: `User0`..`User4` select BLE profiles, `User7` clears the selected
  profile bond, `User8` toggles preferred USB/BLE output, `Bootloader` enters
  bootloader mode, and `TO(0)` / `TO(1)` switch layers.

### Layout

The `[layout]` map reproduces the Velvet physical layout: column stagger on
rows 0-2 and the splayed 5+5 thumb cluster on row 3. The thumb cluster uses
RMK rotation regions (`[r=deg@(-0.5,-0.78)]`) so both key centers and
orientations match the physical layout. rmk-gui renders the 46-key layout from
this data.

## rmk-gui support

The firmware is built with RMK's `rynk` feature and:

```toml
[host]
vial_enabled = false
rynk_enabled = true
unlock_keys = [[0, 0], [0, 1]]
```

rmk-gui discovers it over:

- **USB** — vendor bulk interface `0xFF/0x52/0x52` (central, left half)
- **BLE** — Rynk GATT service, or BLE HID on a bonded host

The `[layout]` map carries hand markers and the Velvet stagger/thumb-cluster
shapes, so rmk-gui renders the 46-key Velvet physical layout and can edit
keymap, layers, macros, tap-hold profiles and behavior settings live. Hold
`Tab` + `Q` (matrix `(0,0)` and `(0,1)`) to unlock bootloader/storage/matrix
operations.

### Reset / recovery (RMK-native)

- **Forget one host**: `User7` (Fun layer) clears the selected BLE profile bond;
  rmk-gui can also forget individual profiles.
- **Full storage reset**: hold the unlock chord `Tab` + `Q` (matrix `(0,0)` and
  `(0,1)`), then run rmk-gui's storage reset (Rynk `StorageReset`).
- **One-shot reset build**: set `[storage] clear_storage = true` (and
  `clear_layout = true` to reset the layout as well) in `keyboard.toml`, flash,
  then remove the flags.
- **`ClearEeprom` key action**: RMK-native action that clears all storage;
  assign it via rmk-gui or `keyboard.toml` if a physical reset key is desired.

RMK needs no ZMK-style `settings_reset` firmware target.

## Build

Requires Rust (stable), the Cortex-M4F target, and an ARM C toolchain
(`arm-none-eabi-gcc`, used by `p256-cortex-m4-sys`):

```shell
rustup target add thumbv7em-none-eabihf
# Debian/Ubuntu: sudo apt-get install gcc-arm-none-eabi
# Windows:       scoop install gcc-arm-none-eabi
cargo build --release --bin central --bin peripheral
```

The project tracks the **main branch** of `rmk-rs/rmk` (not the crates.io
release) so the Rynk protocol matches the **main branch** of `rmk-gui`.

### UF2 (bootloader flashing)

With `cargo-binutils` and `cargo-hex-to-uf2` installed (or use the GitHub
Actions workflow):

```shell
cargo objcopy --release --bin central -- -O ihex central.hex
cargo objcopy --release --bin peripheral -- -O ihex peripheral.hex
cargo hex-to-uf2 --input-path central.hex --output-path central-left.uf2 --family nrf52840
cargo hex-to-uf2 --input-path peripheral.hex --output-path peripheral-right.uf2 --family nrf52840
```

Flash `central-left.uf2` to the **left** half and `peripheral-right.uf2` to the **right**
half. Put a half into bootloader mode by double-tapping reset, or by holding
`Bootloader` (Fun layer) while connected.

## Migration notes from ZMK

The keymap is ported from `../zmk-velvet-penguinchat` (same 8 layers, key
positions, and macro pairs). Remaining differences are RMK-native constraints:

- **`BT_CLR_ALL`**: RMK's user key `User(N+2)` clears only the selected BLE
  profile bond, not all bonds. Both ZMK clear keys map to `User7`; use rmk-gui
  to forget individual profiles. `ClearEeprom` clears **all** RMK storage
  (settings, keymap, layout), so it is not equivalent to `BT_CLR_ALL`.
- **`OUT_BLE` / `OUT_USB`**: RMK exposes a toggle (`User(N+3)`) instead of
  explicit selection, so both keys map to `User8`.
- **`require-prior-idle-ms`**: RMK has a single global `prior_idle_time`.
  The ZMK values (100 ms for auto-shift, 60 ms for home-row mods) are
  approximated with `60ms`.
- **`hold-trigger-key-positions`**: the ZMK per-behavior opposite-hand key
  lists are approximated with `permissive_hold + unilateral_tap`.
- **32 kHz clock**: RMK's nRF BLE stack uses the internal LFRC; ZMK used the
  external 32.768 kHz crystal (`CONFIG_CLOCK_CONTROL_NRF_K32SRC_XTAL`).
- **No display/underglow/EXT_POWER**: the ZMK config disables display, and has
  none of underglow or EXT_POWER.

## Acknowledgement

- Reference ZMK config: [Penguinchat/zmk-for-velvet-v3](https://github.com/Penguinchat/zmk-for-velvet-v3)
- RMK firmware framework: [rmk-rs/rmk](https://github.com/rmk-rs/rmk)
