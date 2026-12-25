# rmk-velvet-penguinchat

[RMK](https://github.com/rmk-rs/rmk) firmware for Penguinchat's 46-key Velvet
split keyboard with nice!nano v2 controllers (nRF52840). The left half connects
to your computer over USB or Bluetooth LE (BLE). The right half connects to the
left over BLE.

## Flash the keyboard

If you're switching from [Velvet ZMK](https://github.com/Penguinchat/zmk-for-velvet-v3),
RMK can erase saved ZMK pairings on first boot because both use the same storage area.

1. Download and unzip the `rmk-velvet-penguinchat` artifact from a successful
   [GitHub Actions build](https://github.com/linrongbin16/rmk-velvet-penguinchat/actions/workflows/build.yml).
2. Connect the **left half** by USB, double-tap its reset button, and copy
   `central.uf2` to the USB drive that appears.
3. Repeat with the **right half** and `peripheral.uf2`. Each half restarts
   after the copy finishes.

## Default shortcuts

Hold **Esc** for the Fun layer. Wait 220 ms before tapping a left-hand key.

| Key on the Fun layer | Action |
| --- | --- |
| `Q`, `W`, `E`, `R`, `T` | Select BLE profile 0, 1, 2, 3, or 4 |
| `Z` or `X` | Forget the device on the selected profile |
| `V` or `B` | Toggle the preferred output between USB and BLE |
| `/` | Switch to the Mac layout |
| Right GUI (Win or Command) | Switch to the Windows layout |
| `Tab` | Enter the left half's bootloader when you release `Tab` |

Hold **Backslash** for Nav, **Space** for Edit, **Enter** for Num, or
**Backspace** for Sym. For same-hand shortcuts, hold the thumb key for 220 ms
before pressing the next key. For faster cross-hand shortcuts, press and release
the other key while holding the thumb key. During typing, a thumb key pressed
within 60 ms of the previous letter counts as a tap.

## Customize or reset

Edit the eight layers, macros, and tap-hold settings in [keyboard.toml](keyboard.toml)
and rebuild, or use [rmk-gui](https://github.com/liyang8246/rmk-gui) over USB or BLE.
Hold **Tab + Q** when prompted to unlock protected operations.

To erase the left half's saved keymap, settings, and pairings, run **Storage Reset**
in rmk-gui. To reset either half offline, set `clear_storage = true` under
`[storage]`, rebuild, and flash that half. After it boots, remove the flag,
rebuild, and flash again. Leaving the flag enabled erases storage on every boot.

## Build locally

Install stable Rust and the Arm GNU toolchain (`arm-none-eabi-gcc`). Run these
commands from the repository root to generate both UF2 files there.

```sh
rustup target add thumbv7em-none-eabihf
cargo install --locked cargo-hex-to-uf2
cargo build --release --bin central --bin peripheral
arm-none-eabi-objcopy -O ihex target/thumbv7em-none-eabihf/release/central central.hex
arm-none-eabi-objcopy -O ihex target/thumbv7em-none-eabihf/release/peripheral peripheral.hex
cargo hex-to-uf2 --input-path central.hex --output-path central.uf2 --family nrf52840
cargo hex-to-uf2 --input-path peripheral.hex --output-path peripheral.uf2 --family nrf52840
```
