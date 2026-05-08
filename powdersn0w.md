**powdersn0w** refers to custom firmware that utilizes an exploit for iOS 5 or iOS 7, allowing to restore and boot to unsigned target iOS versions. The term powdersn0w originated from the original tool of the same name by kok3shidoll (also known as dora2ios.)

The target versions supported can range to all supported iOS versions of that device with a few exceptions.

In Legacy iOS Kit, powdersn0w is modified to have features like automatic creation of files needed, ease of use, and extended platform/device/version support.

To use the powdersn0w feature, you will need iOS 7 SHSH blobs for your device. The exceptions to this are the iPad 1, iPod touch 3, and iPhone 4 devices, where no existing blobs are needed since iOS 5.1.1 or 7.1.2 is signed.

Also note that for the iPad 1, iPod touch 3, and iPhone 4 devices, restoring back to iOS 5.1.1 or 7.1.2 requires doing the Clear NVRAM procedure. **Clearing NVRAM can be done by going to: Useful Utilities -> Clear NVRAM**

Clearing NVRAM also applies to any restore that uses blobs for iOS versions 8.4.1 and lower for all supported devices. 

It is theoretically possible to use the iOS 5 or 7 exploit to all devices. However, exploit ramdisks were not implemented for the devices not listed. Support is limited to the devices listed below.

## Requirements

The current powdersn0w support with blobs (or with latest signed versions) is as follows. See addition of new powdersn0w (DRA) ramdisks at [#1023](https://github.com/LukeZGD/Legacy-iOS-Kit/issues/1023).

Device | 5.1.x | 7.0.x | 7.1.x
-- | -- | -- | --
iPad 1 | 5.1.1 | N/A | N/A
iPad 2 | X | X | X
iPad 2 Rev A | X | X | ✓
iPad mini 1 | N/A | X | X
iPad 3 | X | X | ✓
iPad 4 | N/A | ✓ | ✓
iPhone 4 | X | X | 7.1.2
iPhone 4S | X | X | ✓
iPhone 5 | N/A | ✓ | ✓
iPhone 5C | N/A | ✓ | ✓
iPod touch 3 | 5.1.1 | N/A | N/A
iPod touch 4 | X | N/A | N/A
iPod touch 5 | N/A | X | ✓

</body></html>

## Notes

- See Notes section in the [Restore/Downgrade](Restore-Downgrade#Notes) page regarding version compatibility
- See Notes for powdersn0w section in the [Troubleshooting](Troubleshooting#notes-for-iphone-4-powdersn0w) page for troubleshooting
- If you are looking for iPod touch 3 and iPad 1 upgrades to iOS 6, go to the [touch3-ios6](touch3-ios6) page
- iPhone 5: iOS 10 is not supported as a target version for powdersn0w.
    - For an untethered iOS 10 jailbreak for the iPhone 5 using iOS 7.1.x blobs, you may use [p0insettia plus](https://github.com/LukeZGD/p0insettia-plus)
- iPhone 4 GSM: Some devices will have issues booting iOS 4.0.x. This means that the device is too new for iOS 4.0.x. Try iOS 4.1/4.3 or newer instead
- iPad 1: Devices on iOS 3 and 4 may encounter potential charging issues because of different gasgauge software handling. This is a stock iOS issue. See issues [#530](https://github.com/LukeZGD/Legacy-iOS-Kit/issues/530) and [#1001](https://github.com/LukeZGD/Legacy-iOS-Kit/issues/1001)
- All issues mentioned in the above notes will not/cannot be fixed.

## Usage

For usage, go to [Restore-iPhone-4-and-older](Restore-iPhone-4-and-older) or [Restore 32-bit device](Restore-32-bit-device)
