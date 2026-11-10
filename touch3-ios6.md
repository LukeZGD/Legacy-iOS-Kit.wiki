Legacy iOS Kit can be used to restore iPod touch 3rd gen and iPad 1 devices to iOS 6 (and also iOS 7 for iPad 1), iOS versions that these devices did not support.

**This makes use of SundanceInH2A by NyanSatan: https://github.com/NyanSatan/SundanceInH2A**

**iPad 1 iOS 7 is thanks to ipad-1-ios-7 by amy-and-nicole and pwnerblu: https://github.com/amy-and-nicole/ipad-1-ios-7**

Restoring back to iOS 5.1.1 or any iOS without powdersn0w requires performing the Clear NVRAM procedure in order for the device to boot. This can be done through: **Useful Utilities -> Clear NVRAM**

Note: There may be an issue with booting the upgraded install on some devices, although it should be resolved in the recent updates. See [issue #11](https://github.com/NyanSatan/SundanceInH2A/issues/11) in SundanceInH2A.

## Usage

1. Connect your device to your PC/Mac.
1. Start the script by running `restore.sh`
1. Select Restore/Downgrade -> iOS 6 or 7
1. Download/select the target IPSW for:
    - iPod touch 3rd gen: iPhone2,1 - iOS 6
    - iPad 1: iPad2,1 - iOS 6 or 7
1. Download/select the base IPSW for:
    - iPod touch 3rd gen: iPod3,1 - iOS 5.1.1
    - iPad 1: iPad1,1 - iOS 5.1.1
1. Start the restore.
1. Enter pwned DFU mode when prompted.
1. When the restore is done, the device should boot to your selected target version.
