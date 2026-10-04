Legacy iOS Kit can be used to restore iPod touch 4th gen devices to iOS 7, a version that these devices did not support.

This page is for iOS 7 on the iPod touch 4 only. For iPad 1, go to [touch3-ios6](touch3-ios6)

This was previously a tethered upgrade, but is now untethered thanks to [DRA v6](DRA-v6).

Most of device features are now fixed thanks to contributions by [pwnerblu](https://github.com/pwnerblu) and [PeterDobby](https://github.com/Peterdobby/). There are still some small issues mentioned below.

Restoring back to iOS 6.1.6 or any iOS without DRA v6 requires performing the Clear NVRAM procedure in order for the device to boot. This can be done through: **Useful Utilities -> Clear NVRAM**

## Usage

1. Connect your device to your PC/Mac.
1. Start the script by running `restore.sh`
1. Select Restore/Downgrade -> iOS 7
1. Download/select the IPSW for iPhone3,3 - iOS 7.
1. Download/select the IPSW for iPod4,1 - iOS 6.1.6.
1. Start the restore.
1. Enter kDFU/pwnDFU mode when prompted.
1. When the restore is done, the device should boot to iOS 7.

## Tether Boot

If you want to tether boot, the option is still available, but it is now optional due to the untether update.

1. Connect your device to your PC/Mac.
1. Start the script by running `restore.sh`
1. Select Just Boot -> iOS 7
1. Enter kDFU/pwnDFU mode when prompted.
1. The device should now boot.

- For the CLI command of this, here: `./restore.sh --just-boot --device=iPod4,1 --build-id=11D257` (11D257 is for 7.1.2)

## What works

Here are the device features that work with this upgrade.

- Wi-Fi
- Bluetooth
- Audio
- Multitouch
- Cameras
- Jailbreak (Cydia, tweaks, IPA installs, etc)

## What does not work

There are some broken features that come as a result of this upgrade.

- System sound effects are not audible (charging, keyboard, etc.)
- Rotation
- Wallpaper gallery in Settings
- Possibly some other broken stuff