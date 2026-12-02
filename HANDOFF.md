# Handoff: Bluetooth LE advertising on macOS Tahoe, Intel AC 3168

Started 2026-11-20 at the end of the AirDrop Wi-Fi project. The sections below are newest first; the original handoff is kept at the end.

## Status 2026-11-21: parked, working on Tahoe

AirDrop works on Tahoe 26.7.3 in both directions with the preference below. Sequoia stays the main system for now, so the project is parked. To pick it up again, start from "Still open". After a macOS update, first check that bluetoothd still logs `Overriding Multiple Advertising support` and `Using a single advertising instance`.

## Status 2026-11-20: solved with a preference, no patch

Mac → iPhone AirDrop works on Tahoe 26.7.3. Two videos (9 MB and 49 MB) went over AWDL at about 2.6 and 2.1 MB/s. The fix is one preference on the Tahoe volume, plus a bluetoothd restart (no reboot, no kext, no EFI change):

```
sudo defaults write /Library/Preferences/com.apple.MobileBluetooth.debug LE -dict-add SupportsMultipleAdvertising -bool NO
sudo pkill -x bluetoothd          # launchd restarts it
# undo: sudo defaults delete /Library/Preferences/com.apple.MobileBluetooth.debug LE
```

After the restart, bluetoothd logs `Warning: Overriding Multiple Advertising support - disabled`, then `Using a single advertising instance` and `stackDidStart() -- status = OI_OK`. Evidence: `evidence/tahoe-le-baseline-2026-11-20.txt` (before) and `evidence/tahoe-le-after-override-2026-11-20.txt` (after).

### Why it failed (from disassembly of 25G342 x86_64; addresses are for that build)

- `LeBroadcaster::stackDidStart` (`0x100698097`) calls the LE advertising init `0x100219d8e`. That function runs the multi-advertising init `0x1001f77d2` only in LeBroadcaster mode 0 or 2 (`this+0x90`).
- The multi-advertising init returns 0x98 at `0x1001f797f` unless one of two things is true:
  - extended or spec advertising sets are supported (the gate BTLEAdvFixup patches), or
  - the vendor fallback `0x10021c596` passes, and that needs chipset ≠ 0. `THIRD_PARTY_DONGLE` is chipset 0.
- Mode 1 ("Using a single advertising instance", set in LeBroadcaster's init at `0x100696c00` when `chip->byte[0xa0] == 0`) skips that init: this is the legacy route.
- `chip+0xa0` defaults to 1 here. Preference section `LE`, key `SupportsMultipleAdvertising` in domain `com.apple.MobileBluetooth.debug` overrides it (`0x100339c2c`–`0x100339cf1`).
- Sequoia 24H241 has the same code and the same override, and it fails the same way: its log shows `LE_InitMultipleAdvertising failed with status STATUS 152` and `stackDidStart() -- status = 0x0098` (see "Sequoia check" below). Sequoia never advertised on this chip.

### Caveat about `binaries/`

`bluetoothd-26.7.3-25G342` was copied while bluetoothd was running. It contains BlueToolFixup's in-memory edits: NOPs at `0x1001e3bb7`, and a `jmp` at `0x1000e9d1e`. Its x86_64 slice hash is `804a648b…`, while the installer's is `5ac2b687…`. Take any byte pattern from a clean copy.

### iPhone → Mac after the fix

One video at 05:50, over `awdl0` (QUIC): the transfer ran 24.1 s, from 05:50:23.05 to 05:50:47.18. The driver counted 39,275 HT data frames received during it. At up to about 1.5 KB per frame, that's at most about 58 MB, so up to about 2.4 MB/s. The user saw it as faster than before (about 0.7 MB/s). The exact rate needs the file size.

### Still open

- The exact iPhone → Mac rate, and whether discovery from the iPhone is reliable across boots now.
- Whether the preference survives macOS updates. It's a plist in `/Library/Preferences`, so it probably does; check the log after an update.
- **Whether LE advertising is what fixed Tahoe's sends.** Sequoia sends without it (see "Sequoia check"), so the Tahoe fix may be Tahoe-specific or a coincidence. A test with no reboot: undo the preference, `sudo pkill -x bluetoothd`, try one Mac → iPhone send, then set the preference again.

### Sequoia check

Purpose: find out why Sequoia 15.8.3 advertises without the preference. Its bluetoothd has the same checks, so on paper it should fail with 0x98 like Tahoe did. This is curiosity only; the Tahoe fix doesn't depend on it. Hand this to an agent running on Sequoia:

> On macOS Sequoia (this Mac, booted from the internal EFI), write a report to `/Users/Shared/sequoia-bt-report.txt`. Change nothing on the system.
> 1. `/usr/bin/log show --last boot --style compact --predicate 'process == "bluetoothd"'`. Keep every line containing: `setting chipset`, `MUC - enhancedFilter`, `LE_InitMultiple`, `stackDidStart() --`, `single advertising`, `Overriding Multiple`, `Invalid chipset`, `enableBTSpecAdvertisingSets`, `Stack is not ready`, plus the first 10 `Advertising state change` lines. Leave out lines that name paired devices or their addresses.
> 2. Output of `plutil -p /Library/Preferences/com.apple.MobileBluetooth.debug.plist`, or say that it's missing.
> 3. Do one Finder AirDrop send to the iPhone, then add sharingd's `Send StateMachine` and `AirDropNW` lines from the last 10 minutes.

Back on Tahoe, the report can be read at `/Volumes/Macintosh HD/Users/Shared/sequoia-bt-report.txt`. How to read the answers:
- `stackDidStart() -- status = OI_OK` together with `Using a single advertising instance` means Sequoia reaches the same route by default. Compare when its chip object is built relative to `setting chipset` (on Tahoe, `chipset 0x1` came before `chipset 0x0`).
- `status = 0x0098` means Sequoia never advertised either, and its sends worked without it.

#### Result (2026-11-21, report in `evidence/sequoia-bt-report-2026-11-21.txt`)

- Sequoia fails exactly as Tahoe did: `LE_InitMultipleAdvertising failed with status STATUS 152`, then `stackDidStart() -- status = 0x0098`. No `single advertising` line, no `Overriding Multiple` line, and the preference file is missing.
- Same chipset order as Tahoe: `chipset 0x1`, then `setting chipset to THIRD_PARTY_DONGLE`, then `chipset 0x0`.
- bluetoothd answered all 72 advertising requests of the boot with `Stack is not ready`. Only one `Advertising state change` line: `Idle(0) --> Idle(0) stack:OFF`.
- The Finder send to the iPhone still succeeded (04:21:27 → 04:21:30 PST; HELLO answered in 2.4 s). The iPhone was found through the Bonjour and application-service browsers. sharingd's `Started advertising` calls were refused by bluetoothd at the same moment.
- Conclusion: **Sequoia's AirDrop sends never used LE advertising.** The earlier assumption that Sequoia advertises (see "What's known about bluetoothd") was wrong. On Tahoe, sends failed before the preference (`Ask failed … Code=7`, `NWError -65553` waiting for the transfer connection) and worked after it. That is a correlation over a few tries, not proof; the no-reboot test under "Still open" would settle it.

The text below is the original handoff, kept for reference.

## Goal

Make macOS Tahoe's `bluetoothd` advertise over Bluetooth LE on this laptop's Intel Bluetooth 4.2 controller, so AirDrop works on Tahoe the way it already does on Sequoia.

Tahoe will become the main system, since Sequoia's security updates are expected to end next year. Everything else on Tahoe already works.

## Background: what's already done

- **AirDrop's Wi-Fi side works on both systems.** It is a local port of ForbiddenItlwm's AirDrop (AWDL) support to the older `iwm` driver family:
  - code: `~/repos/hackintosh/airdrop-wifi/ForbiddenItlwm-3168`, branch `iwm-awdl-3168`, commit `15cf44b`, not pushed;
  - full report: `~/repos/hackintosh/airdrop-wifi/REPORT.md`.
- **On Sequoia 15.8.3,** AirDrop works in both directions at about 2 MB/s, with Wi-Fi on the 5 GHz network (channel 149).
- **On Tahoe 26.7.3,** the same port runs (`build-tahoe/`, loaded as `ForbiddenItlwm-Tahoe.kext`). Its listener is healthy on channel 149, and the Mac lists the iPhone.

## The problem

- **Mac → iPhone sends fail on Tahoe.** The evidence is in `evidence/tahoe-bluetoothd-2026-11-19.txt`.
- **iPhone → Mac works, but slowly, and discovery is unreliable.**
  - On two boots the iPhone never listed the Mac.
  - On a third (2026-11-20, 03:23), it did: two images and a video arrived, even though the advertiser failed on that boot too. So iPhone → Mac discovery does not depend on the Mac's LE advertising.
  - The intermittent disappearance looks like the one also seen on Sequoia.
  - Speed: the three transfers took about 3, 7 and 12 s and carried at most about 14.6 MB in all (9,854 data frames received at HT MCS 7, 20 MHz). That is at most about 0.7 MB/s, against 2 MB/s on Sequoia at the same rate. The reason is unknown; whether a missing Mac advertisement changes how much radio time the iPhone gives the link is one guess to test.
- **At every boot, the LE advertiser fails as the stack starts:**
  ```
  LeBroadcaster.mm::stackDidStart() -- status != OI_OK -- status = 0x0098 -- Monkey ****
  ```
  After that, every advertising request (AirDrop's included) gets `Stack is not ready, waiting for the stack to start` or `Stack is not started, updateAdvertisement returning`.
- **Everything else in Bluetooth works:** the main stack starts (`STACK_READY/StackStarted`), and scanning, the headset and the trackpad are fine. Scanning working is why the Mac sees the iPhone.
- **Also at every boot:** `OI_HCICMD_ReadLocalVersionInformation failed: STATUS 408, but we move forward`. Whether this is related is unknown.
- **bluetoothd's startup flags:** `support for Extended Advertising is disabled`, and `enableBTSpecAdvertisingSets=0 enableExtendedAdvertising=0 ... maxAdvHandles=4`.
- **The send failure on the AirDrop side:** HELLO, then ASK, then `Resolve failed` and `NWError Code=-65553`, then `Fatal Ask failure`. My reading is that without the Mac's LE advertisement the iPhone never opens its side; this is not proven.

## The controller

| Item | Value |
|---|---|
| Bluetooth | Intel, USB 8087:0aa7 (the AC 3168 combo card), Bluetooth 4.2, firmware v4352 |
| How bluetoothd sees it | `THIRD_PARTY_DONGLE`, transport USB |
| Legacy advertising (0x2005 random address, 0x2006 parameters, 0x2007 TX power, 0x2008 data, 0x2009 scan response, 0x200a enable) | all supported (command mask octets 25 and 26 = F7 FF) |
| Extended advertising (0x2035 to 0x203d) | none supported (octet 36 = 00; LE feature bit 12 clear; LE features = FF 00 …) |
| Kexts | IntelBluetoothFirmware 2.4.0 and BlueToolFixup 2.7.2. IntelBTPatcher is off on both systems (see Cautions) |

## What's known about bluetoothd

- **Binaries** are copied in `binaries/` (gitignored), from Apple's systems on this machine:
  - `bluetoothd-26.7.3-25G342`: sha256 `6d6931c0…`, x86_64 + arm64e, 23.6 MB;
  - `bluetoothd-15.8.3-24H241`: sha256 `e87fe254…`, from the Sequoia volume (readable from Tahoe at `/Volumes/Macintosh HD/usr/sbin/bluetoothd`).
- **Both contain the same advertiser strings:** `LeBroadcaster.mm::stackDidStart() -- status = OI_OK …`, the `!= OI_OK` variant, `LE_InitMultipleAdvertising failed with status %!` and `Reading Legacy controller LE Advertising TX Power`. So the code that picks the advertising route changed between the versions, not the feature itself.
- **BTLEAdvFixup's notes** (`~/repos/hackintosh/airdrop-wifi/ForbiddenItlwm-3168/BTLEAdvFixup/BTLEAdvPatches.hpp`) describe the same symptom on newer Intel cards: "bluetoothd asks a controller about extended advertising and scanning only after chip-family checks that a third-party controller fails. LE_InitMultipleAdvertising then has no working route, so LE advertising never starts."
  - Its fix patches bluetoothd in memory to take the *extended* route, which needs Bluetooth 5 commands this controller lacks.
  - Its patterns already match 25G342, and its Lilu page hook and HCI hook are a working template for either route below.
- **Checked 2026-11-21, and wrong:** Sequoia's bluetoothd logs `stackDidStart() -- status = 0x0098` on this chip too; its sends work without LE advertising. See "Sequoia check".

## Candidate routes (to research, not yet chosen)

1. **Legacy route on Tahoe.** Find in Tahoe's bluetoothd where `LeBroadcaster::stackDidStart` gets 0x0098 (likely `LE_InitMultipleAdvertising` with no route for a third-party chip). Compare with Sequoia's version, and patch Tahoe's in memory (BTLEAdvFixup-style) so it uses legacy advertising again.
2. **Extended route plus translation.** Apply BTLEAdvFixup's advertising patch (not its scanning patch), and translate the extended commands into legacy ones in the HCI hook: 0x2036 → 0x2006, 0x2037 → 0x2008, 0x2038 → 0x2009, 0x2039 → 0x200a, 0x2035 → 0x2005. Answer each with a fake Command Complete carrying the extended opcode. Only one advertising set can exist on a legacy controller, while bluetoothd wants up to 4 (`maxAdvHandles=4`), so sets must be dropped, or rotated in time.

Route 1 changes less if the legacy code is still in Tahoe's binary, and route 2 is the fallback. Either needs disassembly of x86_64 bluetoothd, a new or extended Lilu plugin, and reboot tests.

## Research questions to start with

- Where does 0x0098 come from? What does `LE_InitMultipleAdvertising` do with `THIRD_PARTY_DONGLE` on Tahoe versus Sequoia?
- Does Sequoia's bluetoothd log `stackDidStart() -- status = OI_OK` here? (One boot into Sequoia, then read its log.)
- Is the `ReadLocalVersionInformation` timeout also on Sequoia? Does it change the chip-family decision?
- Has anyone (OpenIntelWireless issues, ForbiddenItlwm issues, BTLEAdvFixup issues, forums) reported Tahoe LE advertising on Bluetooth 4.x Intel or other legacy-only controllers?
- What does bluetoothd do with an advertising set it can't place? Which set does AirDrop use?
- Why is iPhone → Mac about 3 times slower on Tahoe than on Sequoia, at the same radio rate? Does it change once the Mac advertises?

## Systems and where things are

| What | Where |
|---|---|
| Sequoia 15.8.3 (24H241) | APFS volume "Macintosh HD", booted from the internal EFI (`/Volumes/NO NAME/EFI/OC`): the working AirDrop setup |
| Tahoe 26.7.3 (25G342) | APFS volume "Macintosh HD Tahoe", booted from the USB stick's EFI, built in `~/repos/hackintosh/efi/Tahoe-EFI` (read its README) |
| ForbiddenItlwm + BTLEAdvFixup source | `~/repos/hackintosh/airdrop-wifi/ForbiddenItlwm-3168` (`tools/build_btleadv.py --target tahoe`) |
| IntelBTPatcher build script | `~/repos/hackintosh/efi/Tahoe-EFI/tools/build_intelbtpatcher.py` |
| Wi-Fi project report | `~/repos/hackintosh/airdrop-wifi/REPORT.md` |
| Machine | hackintosh laptop, SMBIOS MacBookPro14,1, OpenCore, SIP `0x803` |

## Cautions

- **Test from the USB stick.** The internal EFI is the working Sequoia setup, so keep it that way until Tahoe is fully working.
- **Lilu panics if two plugins hook the same function.** BTLEAdvFixup and IntelBTPatcher both hook the HCI path, so only one can be on.
- **The first Tahoe boot panicked** because `-lilubetaall -ibtcompatbeta` forced IntelBTPatcher 2.4.0 on (`IOGMD: not wired`). Never add those flags. A fixed IntelBTPatcher built from master `a414375` is in the Tahoe EFI, disabled.
- **A bluetoothd patch is tied to one macOS build.** Patterns must be per build, and they must miss cleanly on any other build. Stay on 26.7.3 until a patch is updated; 26.7.4 would also turn off AirDrop's Wi-Fi side (build guard).
- **Before a macOS update, boot without any bluetoothd page hook** (BTLEAdvFixup's README says why: an update that checks the file can fail).
- **On the Tahoe volume:**
  - zsh's `log` builtin hides macOS's tool, so call `/usr/bin/log show`;
  - GNU `timeout` isn't installed;
  - `airdrop_measure.sh` doesn't recognise Tahoe's sharingd messages ("Send StateMachine", "Fatal Ask failure").
