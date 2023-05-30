- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. See the README for details.
- Some of the options in this page are also applicable for **restoring to iOS 7.1.2** with the option to jailbreak.
- **You do NOT need blobs to use this**, the script will get the needed iOS 7.1.2 blobs for you.
- The restore will ERASE ALL DATA on your iOS device. Backup your data before proceeding.
- Make sure to have at least 10 GB of free space on your PC/Mac.
- Do not rename the IPSW firmwares from their default names.
- If you are using Windows, please read the ["Troubleshooting" page](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting#windows)
- If you are on an iOS version that is not 7.1.2, I recommend [saving onboard blobs first](Saving-onboard-SHSH-blobs-of-current-iOS-version) before continuing.
- The recommended method is to follow the "not jailbroken" procedure. If your Home/Top button is broken, proceed to the "jailbroken" procedure below.


---

Please select your operating system and iOS device.

<details>
<summary>iPhone 4 GSM (iPhone3,1), not jailbroken</summary>

- You NEED a working Home and Top/Power button to enter DFU mode. If your Home/Top button is broken, proceed to the jailbroken procedure below.
1. Plug in your device and place your device in DFU mode.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, select Restore Firmware -> powdersn0w.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are stuck at the boot logo after downgrading, see the "Clearing NVRAM" section of the ["Troubleshooting" wiki page](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting#clearing-nvram) for more details.

</details>

<details>
<summary>iPhone 4 GSM (iPhone3,1), jailbroken on iOS 7.1.2 or lower</summary>

1. [Jailbreak your device.](https://ios.cfw.guide/installing-pangu7)
1. Open Cydia on your device, and wait for sources to refresh.
    - If refreshing takes too long, remove the ultrasn0w repo, force close Cydia, then open Cydia again.
1. When it asks to upgrade, you can choose to not upgrade anything, it is optional.
1. Search for "OpenSSH" and install it.
1. Connect your iOS device to your PC/Mac. Make sure to tap "Trust" in the Trust this Computer prompt.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
    - If the script always fails to detect your device, try proceeding to the "(alternative)"
1. When the main menu shows up, input `1` and press Enter/Return to select Restore Firmware -> powdersn0w.
1. When prompted, select your options and follow the given instructions to put the device to kDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are having trouble placing the device in kDFU mode via SSH, [proceed here for alternatives](Troubleshooting#dfu-advanced-menu-for-32-bit-devices).

</details>

<details>
<summary>iPhone 4 GSM (iPhone3,1), jailbroken on iOS 7.1.2 or lower (alternative)</summary>

1. [Jailbreak your device.](https://ios.cfw.guide/installing-pangu7)
1. Open Cydia on your device, and wait for sources to refresh.
    - If refreshing takes too long, remove the ultrasn0w repo, force close Cydia, then open Cydia again.
1. When it asks to upgrade, tap Upgrade Essential.
    - If Cydia crashes, open Cydia again.
1. Add this repository: https://lukezgd.github.io/repo/
    - Go to Sources, tap Edit at the top right, then tap Add at the top left.
1. Search and install "kDFUApp" and "kDFUApp Bundles" from my repo.
1. Open kDFUApp, toggle all switches, and press "enter kDFU mode."
1. Plug in your device and start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, input `1` and press Enter/Return to select Restore Firmware -> powdersn0w.
1. When prompted, select your options and input `y` when the script asks for kDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are having trouble placing the device in kDFU mode via SSH, [proceed here for alternatives](Troubleshooting#dfu-advanced-menu-for-32-bit-devices).

</details>

<details>
<summary>All iPhone 4 devices (Restore to iOS 7.1.2)</summary>

1. Connect your iOS device to your PC/Mac.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, select Restore Firmware -> Latest iOS.
1. When prompted, select your options and follow the given instructions to put the device to kDFU/pwnDFU mode.
1. After the restore process, your device will be successfully restored to iOS 7.1.2.

</details>