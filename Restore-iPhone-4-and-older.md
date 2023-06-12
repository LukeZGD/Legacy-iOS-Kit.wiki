- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. See the README for details.
- Some of the options in this page are also applicable for **restoring to iOS 7.1.2** with the option to jailbreak.
- **You do NOT need blobs to use this**, the script will get the needed iOS 7.1.2 blobs for you.
- The restore will ERASE ALL DATA on your iOS device. Backup your data before proceeding.
- Make sure to have at least 10 GB of free space on your PC/Mac.
- Do not rename the IPSW firmwares from their default names.
- If you are using Windows, please read the ["Troubleshooting" page](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting#windows)
- If you are on an iOS version that is not 7.1.2, I recommend [saving onboard blobs first](Saving-onboard-SHSH-blobs-of-current-iOS-version) before continuing.

---

Please select your operating system and iOS device.

<details>
<summary>iPhone 4 GSM (iPhone3,1)</summary>

- You NEED a working Home and Top/Power button to enter DFU mode. 
1. Connect your iOS device to your PC/Mac.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, select Restore Firmware -> powdersn0w.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are stuck at the boot logo after downgrading, see the "Clearing NVRAM" section of the ["Troubleshooting" wiki page](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting#clearing-nvram) for more details.

</details>

<details>
<summary>All iPhone 4 devices (restore to iOS 7.1.2)</summary>

1. Connect your iOS device to your PC/Mac.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, select Restore Firmware -> Latest iOS.
1. When prompted, select your options and follow the given instructions to put the device to kDFU/pwnDFU mode.
1. After the restore process, your device will be successfully restored to iOS 7.1.2.

</details>

<details>
<summary>All other devices (restore to any iOS version)</summary>

- Note: The iOS versions you can restore are limited depending on your device. 
- Restoring to other iOS versions is a work in progress. Currently, it is only limited to iOS 4.1 and latest iOS.
1. Plug in your device and place your device in DFU mode.
1. Start the script by running `restore.sh` (`restore.cmd` on Windows)
1. When the main menu shows up, select Restore Firmware -> Your preferred iOS version.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully restored to your target iOS version.

</details>
