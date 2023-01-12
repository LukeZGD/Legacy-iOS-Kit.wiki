- If you have downgraded before, you need to disable the exploit first before restoring to iOS 7.1.2. Also see the "Clearing NVRAM" section of the ["Troubleshooting" wiki page](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#clearing-nvram) for more details.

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

## Section 3 - Downgrading the device

1. Start the script by running `restore.sh` (same procedure in Section 1)
1. When the main menu shows up, select Restore to 7.1.2.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to iOS 7.1.2.