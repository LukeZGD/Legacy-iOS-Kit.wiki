**powdersn0w** refers to custom firmware that utilizes an exploit for iOS 5 or iOS 7, allowing to restore and boot to unsigned target iOS versions. The term powdersn0w originated from the original tool of the same name by kok3shidoll (also known as dora2ios.)

The target versions supported can range to all supported iOS versions of that device with a few exceptions.

In Legacy iOS Kit, powdersn0w is modified to have features like automatic creation of files needed, ease of use, and extended platform/device/version support.

To use the powdersn0w feature, you will need iOS 7 SHSH blobs for your device. The exceptions to this are the iPad 1, iPod touch 3, and iPhone 4 devices, where no existing blobs are needed since iOS 5.1.1 or 7.1.2 is signed.

Also note that for the iPad 1, iPod touch 3, and iPhone 4 devices, restoring back to iOS 5.1.1 or 7.1.2 requires doing the Clear NVRAM procedure. **Clearing NVRAM can be done by going to: Useful Utilities -> Clear NVRAM**

Clearing NVRAM also applies to any restore that uses blobs for iOS versions 8.4.1 and lower for all supported devices. 

It is theoretically possible to use the iOS 5 or 7 exploit to all devices. However, exploit ramdisks were not implemented for the devices not listed. Support is limited to the devices listed below.

## Requirements

- iPad 1 and iPod touch 3
- iPhone 4 GSM and CDMA (iPhone3,1 and iPhone3,3)
    - The iPhone3,2 variant is not supported. Go to [Other (Tethered)](Restore-Downgrade) instead for a tethered downgrade
- iPad 2 Rev A (iPad2,4) - iOS 7.1.x blobs
- iPhone 4S - iOS 7.1.x blobs
- iPhone 5 and 5C - iOS 7.0.x or 7.1.x blobs
- iPod touch 5 - iOS 7.1.x blobs

## Notes

- See Notes section in the [Restore/Downgrade](Restore-Downgrade#Notes) page regarding version compatibility
- See Notes for powdersn0w section in the [Troubleshooting](Troubleshooting#notes-for-iphone-4-powdersn0w) page for troubleshooting
- iPhone 5: iOS 10 is not supported as a target version for powdersn0w.
    - For an untethered iOS 10 jailbreak for the iPhone 5 using iOS 7.1.x blobs, you may use [p0insettia plus](https://github.com/LukeZGD/p0insettia-plus)
- iPod touch 3: iOS 3.1.x may restore and boot, but it will get stuck at the activation screen or will not boot at all, and activation records will not work either
- iPhone 4 GSM: iOS 4.2.1 may restore, but it has issues booting for most users. Others including myself can boot it just fine though, I don't really know why this happens. Just use another version instead
- iPhone 4 GSM: Most devices will have issues booting iOS 4.0.x, resulting in a white screen. This means that the device is too new for iOS 4.0.x. Try iOS 4.1/4.3 or newer instead
- All issues mentioned in the above notes will not/cannot be fixed.

## Usage

For usage, go to [Restore-iPhone-4-and-older](Restore-iPhone-4-and-older) or [Restore 32-bit device](Restore-32-bit-device)
