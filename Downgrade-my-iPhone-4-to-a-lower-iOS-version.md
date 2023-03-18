- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. See the README for details.
- Some of the options in this page are also applicable for **restoring to iOS 7.1.2** with the option to jailbreak.
- **You do NOT need blobs to use this**, the script will get the needed iOS 7.1.2 blobs for you.
- The restore will ERASE ALL DATA on your iOS device. Backup your data before proceeding.
- Make sure to have at least 10 GB of free space on your PC/Mac.
    - Linux live USB users of iOS-OTA-Downgrader need to have TWO USB drives: the live USB itself, and the other for storing iOS-OTA-Downgrader and the IPSW files.
    - To be able to use one USB drive only, make sure to enable Persistent Storage for the live USB.
- Do not rename the IPSW firmwares from their default names.
- If you are on an iOS version that is not 7.1.2, I recommend [saving onboard blobs first](Saving-on-board-SHSH-blobs-of-current-iOS-version-(32-bit-devices)) before continuing.

---

Please select your operating system and iOS device.

<details>
<summary>iPhone 4 GSM</summary>

1. Connect your iOS device to your PC/Mac.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, type '1' and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are stuck at the boot logo after downgrading, see the "Clearing NVRAM" section of the ["Troubleshooting" wiki page](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#clearing-nvram) for more details.

</details>

<details>
<summary>All iPhone 4 devices (restore to iOS 7.1.2)</summary>

1. Connect your iOS device to your PC/Mac and place your device in DFU mode.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, select Restore to Latest iOS.
1. When prompted, select your options and follow the given instructions to put the device to kDFU/pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to iOS 7.1.2.

</details>
