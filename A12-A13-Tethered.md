Legacy iOS Kit supports tethered downgrades and restores on A12/A13 devices compatible with [usbliter8](usbliter8). The `a12a13` module is heavily based on [surrealra1n](https://github.com/pwnerblu/surrealra1n). Credits to pwnerblu and all contributors for their work on surrealra1n.

## Supported devices

- iPhone XS, XR, 11, and SE 2020, including Pro and Max variants
- iPad mini 5
- iPad Air 3

## Supported versions

- **A12:** iOS 14.0 beta 4 through iOS 16.0
- **A13:** iOS 13.4 through iOS 16.0

**Note:** Supporting iOS 16.1 and later is currently not feasible, as it would require considering compatibility with both Linux APFS driver support and older macOS versions (10.11/10.12).

## Regarding iOS 14 and 15 restores

When restoring to iOS 14 or 15, follow these steps first:

1. Restore to **iOS 14 beta 4 (build 18A5342e)**. For A13 devices, restoring to an iOS 13.x version is also an option.
1. Perform a tethered boot using **Just Boot**.
1. Complete device activation during setup.
1. Once activation is complete, proceed with the restore to your desired iOS 14 or 15 version.

This procedure is **not required when restoring to iOS 16.0**.


## Regarding iOS 14 and 15 Restores

Before restoring to iOS 14 or 15, follow these steps:

1. Restore to **iOS 14 beta 4 (build 18A5342e)**. For A13 devices, restoring to an iOS 13.x version is also an option.
2. Perform a tethered boot using **Just Boot**.
3. Complete device activation during setup.
4. Once activation is complete, proceed with the restore to your desired iOS 14 or 15 version.

This procedure is **not required when restoring to iOS 16.0**.

## Broken Device Features and Info

The following limitations are based on information from surrealra1n and may vary depending on the iOS version and device.

### iOS 14 and 15

- **Activation:** SEP is partially incompatible, and the device will be unable to activate after the restore without following the preliminary procedure described above.
- **Passcode and Touch/Face ID:** Cannot be configured because of BPR enforcement.
- **Sideloading:** Sideloading outside of TrollStore may not work.
- **Other issues:** Additional features may be broken due to SEP incompatibility.

### iOS 16.0

- **Passcode and Touch/Face ID:** Cannot be configured because of BPR enforcement.
- **Haptic Home button:** Will not work.
- **Activation:** The device should activate normally. Restoring to iOS 13.x or iOS 14 beta 4 is not necessary.
- **Developer Mode:** Will be enabled automatically during the restore; manual activation is not required.

### iOS 13.x

- **SEP:** Partially incompatible.
- **Passcode and Touch ID:** Cannot be configured because of BPR enforcement.
- **Home button:** The Haptic Home button will not work, and the AssistiveTouch Home button option will not appear.
- **iPhone 11 models:** Should be largely functional, with the exceptions of Ultra Wideband (UWB), Face ID, and passcode functionality.