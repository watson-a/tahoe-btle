# tahoe-btle

Notes from reverse-engineering macOS `bluetoothd`, to get Bluetooth LE advertising, and with it AirDrop, working on macOS Tahoe 26.7.3 (25G342). The hardware is an Intel Bluetooth 4.2 controller (USB 8087:0aa7, the Bluetooth half of an Intel AC 3168) on a Hackintosh.

## The fix

No patch or kext is needed. One preference makes bluetoothd use a single legacy advertising instance:

```
sudo defaults write /Library/Preferences/com.apple.MobileBluetooth.debug LE -dict-add SupportsMultipleAdvertising -bool NO
sudo pkill -x bluetoothd          # launchd restarts it
# undo: sudo defaults delete /Library/Preferences/com.apple.MobileBluetooth.debug LE
```

After the restart, bluetoothd should log `Warning: Overriding Multiple Advertising support - disabled`, then `Using a single advertising instance` and `stackDidStart() -- status = OI_OK`.

Check it with:

```
/usr/bin/log show --last 5m --predicate 'process == "bluetoothd"' | grep -E 'Overriding Multiple|single advertising|stackDidStart'
```

## Why it was needed

Without the preference, bluetoothd tries to set up multi-instance advertising. A third-party controller (chipset `THIRD_PARTY_DONGLE`) that has neither extended advertising nor Apple's vendor commands has no way to do that. The setup returns `0x98`, and the advertiser never starts. Single-instance mode skips that setup.

Sequoia 15.8.3 fails the same way on this chip, but its AirDrop sends work anyway. Whether Tahoe's sends really need LE advertising is still an open question. See `HANDOFF.md`.

## Contents

- `HANDOFF.md`: the full write-up, including disassembly addresses for 25G342, test results and open questions.
- `evidence/`: bluetoothd and sharingd log excerpts from before and after the fix, plus the Sequoia comparison. Times are PST, and lines naming paired devices have been removed.

Apple's `bluetoothd` binaries are not included.

## Status

Parked since 2026-11-21. The fix works on Tahoe 26.7.3, and it has only been tested on that build.
