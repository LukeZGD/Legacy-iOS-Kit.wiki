- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. See the README for details.
- **You do NOT need blobs to use this**.
- This page for the restoring (and jailbreaking) the following devices **without blobs**:
    - iPhone 4 GSM and CDMA (iPhone3,1 and 3,3) - powdersn0w (any iOS from 4.3 to 7.1.1), iOS 7.1.2
    - Other iPhone 4 (iPhone3,2) - iOS 7.1.2
    - iPhone 3G, 3GS, iPad 1, iPod touch 2nd gen, 3rd gen - latest/lower iOS versions
    - iPhone 2G, iPod touch 1st gen - iOS 3.1.3
    - For restoring **with SHSH blobs**, go to: [Restore-32-bit-Device](Restore-32-bit-Device)
- iPhone 2G, 3G, and 3GS also have the option to hacktivate
- The restore will ERASE ALL DATA on your iOS device. Backup your data before proceeding.
- Make sure to have at least 10 GB of free space on your PC/Mac.
- Do not rename the IPSW firmwares from their default names.
- If you are using Windows, please read the ["Troubleshooting" page](Troubleshooting#windows)
- If you are on an iOS version that is not the latest, I recommend [saving onboard blobs first](Saving-onboard-SHSH-blobs-of-current-iOS-version) before continuing.
- You NEED a working Home and Top/Power button to enter DFU mode when needed.
    - If your button/s are broken, you can use a DFU IPSW to force the device to DFU mode. This will also clear all device data, so backup data and SHSH blobs before proceeding.
    - To proceed using a DFU IPSW, run the script and go to: Restore/Downgrade -> DFU IPSW

---

Please select your operating system and iOS device.

<details>
<summary>iPhone 4 GSM and CDMA - restore (and jailbreak) with powdersn0w</summary>

- Your iPhone 4 must be a GSM or CDMA model (iPhone3,1 or 3,3) to use powdersn0w on Legacy iOS Kit. iPhone3,2 is not supported.
1. Connect your iOS device to your PC/Mac.
1. Start the script by running `restore.sh`
1. When the main menu shows up, select Restore/Downgrade -> powdersn0w.
1. When prompted, select your options and follow the given instructions to put the device to kDFU/pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are stuck at the boot logo after downgrading, see the "Clearing NVRAM" section of the ["Troubleshooting" wiki page](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting#clearing-nvram) for more details.

</details>

<details>
<summary>All iPhone 4 devices - restore (and jailbreak) to iOS 7.1.2</summary>

1. Connect your iOS device to your PC/Mac.
1. Start the script by running `restore.sh`
1. When the main menu shows up, select Restore/Downgrade -> Latest iOS.
1. When prompted, select your options and follow the given instructions to put the device to kDFU/pwnDFU mode.
1. After the restore process, your device will be successfully restored to iOS 7.1.2.

</details>

<details>
<summary>All other devices - restore (and jailbreak) to latest/lower iOS version</summary>

- Note: The iOS versions you can restore are limited depending on your device. 
1. Plug in your device and place your device in DFU mode.
1. Start the script by running `restore.sh`
1. When the main menu shows up, select Restore/Downgrade -> Your preferred iOS version.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully restored to your target iOS version.

</details>
