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