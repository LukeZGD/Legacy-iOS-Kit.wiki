- If you are using Linux, the success rates for entering pwnDFU mode may be low and the procedure might not work for you. It is recommended to follow the jailbroken steps instead.

## Section 1 - Set up iOS-OTA-Downgrader

1. [Download iOS-OTA-Downgrader here](https://github.com/LukeZGD/iOS-OTA-Downgrader/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone --depth 1 https://github.com/LukeZGD/iOS-OTA-Downgrader.git`
1. Open a Terminal window.
1. **For macOS only:** Install bash, libimobiledevice, and libirecovery from [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/).
    - For Homebrew: `brew install bash libimobiledevice libirecovery`
    - For MacPorts: `sudo port install bash libimobiledevice libirecovery`
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.
1. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

## Section 2 - Set up iOS device

1. Connect your iOS device to your PC/Mac and place your device in DFU mode.
    - For other required modes, [refer to the "Troubleshooting" page](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#dfu-advanced-menu-for-32-bit-devices)
- If you are using Linux, the success rates for entering pwnDFU mode may be low and the procedure might not work for you. It is recommended to follow the jailbroken steps instead.
- [Go to the "Troubleshooting" page](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#dfu-advanced-menu-for-32-bit-devices) for more details.


## Section 3 - Downgrading the device

1. Start the script by running `restore.sh` (same procedure in Section 1)
1. When the main menu shows up, type '1' and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and follow the given instructions to put the device to the required mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
