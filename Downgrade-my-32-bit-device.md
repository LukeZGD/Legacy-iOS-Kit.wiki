- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. See the README for details.
- All of the options in this page are applicable for **downgrading to iOS 8.4.1/6.1.3 and/or restoring with SHSH blobs**.
- A6/A6X refers to iPhone 5 and iPad 4.
- A5/A5X refers to iPhone 4S, iPad 2, iPad 3, iPad mini 1, and iPod 5th generation.
- If the option has `jailbroken`, [jailbreak your device first](Jailbreaking). If not, jailbreaking is not required.
- **You do NOT need blobs for iOS 8.4.1/6.1.3**, the script will get them for you.
- The restore will ERASE ALL DATA on your iOS device. Backup your data before proceeding.
- Make sure to have at least 10 GB of free space on your PC/Mac.
    - Linux live USB users of iOS-OTA-Downgrader need to have TWO USB drives: the live USB itself, and the other for storing iOS-OTA-Downgrader and the IPSW files.
    - To be able to use one USB drive only, make sure to enable Persistent Storage for the live USB.
- Do not rename the IPSW firmwares from their default names.
- If you are on an iOS version that is not 9.3.5, 9.3.6, 10.3.3, or 10.3.4, I recommend [saving onboard blobs first](Saving-on-board-SHSH-blobs-of-current-iOS-version-(32-bit-devices)) before continuing.

---

Please select your iOS device.

<details>
<summary>A5/A5X device, jailbroken</summary>

1. Open Cydia on your device, and wait for sources to refresh.
    - If refreshing takes too long, remove the ultrasn0w repo, force close Cydia, then open Cydia again.
1. When it asks to upgrade, you can choose to not upgrade anything, it is optional.
1. Search for "OpenSSH" and install it.
1. Connect your iOS device to your PC/Mac. Make sure to tap "Trust" in the Trust this Computer prompt.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
    - If the script fails to detect your device, try proceeding to "A5/A5X device, jailbroken (alternative)"
1. When the main menu shows up, input `1` and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and follow the given instructions to put the device to kDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are having trouble placing the device in kDFU mode via SSH, [proceed here for alternatives](Troubleshooting#dfu-advanced-menu-for-32-bit-devices).

</details>

<details>
<summary>A5/A5X device, jailbroken (alternative)</summary>

1. Open Cydia on your device, and wait for sources to refresh.
    - If refreshing takes too long, remove the ultrasn0w repo, force close Cydia, then open Cydia again.
1. When it asks to upgrade, tap Upgrade Essential.
    - If Cydia crashes, open Cydia again.
1. Add this repository: https://lukezgd.github.io/repo/
    - Go to Sources, tap Edit at the top right, then tap Add at the top left.
1. Search and install "kDFUApp" and "kDFUApp Bundles" from my repo.
1. Open kDFUApp, toggle all switches, and press "enter kDFU mode."
1. Plug in your device and start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, input `1` and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and input `y` when the script asks for kDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are having trouble placing the device in kDFU mode via SSH, [proceed here for alternatives](Troubleshooting#dfu-advanced-menu-for-32-bit-devices).

</details>

<details>
<summary>A5/A5X device, not jailbroken</summary>

- You need to have an Arduino and USB Host Shield to use checkm8-a5. [Go here for more details.](Troubleshooting#dfu-advanced-menu-a5a5x-pwndfu-mode-with-arduino-and-usb-host-shield)

</details>

<details>
<summary>A6/A6X device, jailbroken</summary>

- If you are using kok3shiX, make sure to turn on **"use legacy patches"** when re-jailbreaking.
1. Open Cydia on your device, and wait for sources to refresh.
    - If refreshing takes too long, remove the ultrasn0w repo, force close Cydia, then open Cydia again.
1. When it asks to upgrade, tap Upgrade Essential.
    - If Cydia crashes, open Cydia again.
1. Add this repository: https://lukezgd.github.io/repo/
    - Go to Sources, tap Edit at the top right, then tap Add at the top left.
1. Search and install "OpenSSH" and "Dropbear."
    - Installing Dropbear is required if you are using iOS 10!
    - If your device is not on iOS 10, just install OpenSSH.
1. Reboot and re-jailbreak your device.
1. Plug in your device and start the script by running `restore.sh` (`restore.cmd` on Windows)
    - If the script fails to detect your device, try to start over from step 1.
    - You may also try proceeding to "A6/A6X device, not jailbroken"
    - If your device is not on iOS 10, try proceeding to "A5/A5X device, jailbroken (alternative)"
1. When the main menu shows up, input `1` and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and follow the given instructions to put the device to kDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are having trouble placing the device in kDFU mode via SSH, [proceed here for alternatives](Troubleshooting#dfu-advanced-menu-for-32-bit-devices).

</details>

<details>
<summary>A6/A6X device, not jailbroken</summary>

- If you are using Linux, the success rates for entering pwnDFU mode may be low and the procedure might not work for you. It is recommended to follow the jailbroken steps instead.
- [Go to the "Troubleshooting" page](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#dfu-advanced-menu-for-32-bit-devices) for more details.
1. Plug in your device and place your device in DFU mode.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, input `1` and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are having trouble placing the device in pwnDFU mode, [proceed here for alternatives](Troubleshooting#dfu-advanced-menu-for-32-bit-devices).

</details>
