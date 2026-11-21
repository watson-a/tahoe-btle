# tahoe-btle

Goal: get macOS Tahoe's `bluetoothd` to advertise over Bluetooth LE on the laptop's Intel Bluetooth 4.2 controller (USB 8087:0aa7), so AirDrop works on Tahoe. Read `HANDOFF.md` first: it has the problem, the evidence, the candidate routes and the open questions.

## Working rules

- Each test costs the user a reboot. Batch changes, and add logging or counters before asking for one.
- When something already works, say so and offer the simple option before chasing an edge case.
- Test builds from the USB stick's EFI, never the internal EFI (`/Volumes/NO NAME`), which is the working Sequoia setup.
- Never add `-lilubetaall` or `-ibtcompatbeta`. Only one Lilu plugin may hook bluetoothd's HCI path at a time.
- Any bluetoothd patch must match one exact macOS build and do nothing on any other.
- On Tahoe, use `/usr/bin/log show` (zsh's `log` builtin shadows it); `timeout` isn't installed.
- `binaries/` holds Apple's bluetoothd binaries for local analysis only. It is gitignored; never publish them.
- Commit only when the user asks.
