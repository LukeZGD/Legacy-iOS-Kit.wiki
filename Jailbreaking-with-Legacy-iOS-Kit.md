- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. See the README for details.
- **You do NOT need to restore your device to use this**, since the device will be jailbroken using SSH Ramdisk instead of Custom IPSW.
- For A5(X) devices, an Arduino with USB Host Shield is required to use this method of jailbreaking. [Go to the "Troubleshooting" page for more details.](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting#dfu-advanced-menu-a5x-pwndfu-mode-with-arduino-and-usb-host-shield)
- This page for the jailbreaking the following iOS versions:
    - iPhoneOS 3.1.3
    - iPhoneOS 3.2.2
    - iOS 4.x (iPad 2 is not supported)
    - iOS 5.x
    - iOS 6.x
    - iOS 7.x
    - iOS 8.x
    - iOS 9.1-9.3.4
- For iOS 9.1 and newer, go to: [Jailbreaking](Jailbreaking)
- No data will be lost, but please back up your data and save onboard SHSH blobs just in case.
- You NEED a working Home and Top/Power button to enter DFU mode.

---

1. Connect your iOS device to your PC/Mac.
1. Start the script by running `restore.sh`
1. When the main menu shows up, select Jailbreak Device.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the installation process, your device should be successfully jailbroken.
