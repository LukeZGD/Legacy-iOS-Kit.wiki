- Using the Windows version of iOS-OTA-Downgrader is highly discouraged. Please use it on Linux or macOS instead.
- Windows users may create a Linux live USB, and this can easily be done with tools like [Ventoy](https://www.ventoy.net/).

## Section 1 - Set up iOS-OTA-Downgrader

1. Install [iTunes 12.6.5](https://secure-appldnld.apple.com/itunes12/091-87819-20180912-69177170-B085-11E8-B6AB-C1D03409AD2A6/iTunes64Setup.exe) or older.
    - Make sure to not install the Microsoft Store version of iTunes.
    - You may also use [iTunes 12.4.3 for older video cards](https://secure-appldnld.apple.com/itunes12/031-69284-20160802-7E7B2D20-552B-11E6-B2B9-696CECD541CE/iTunes64Setup.exe) instead
1. Install [MSYS2](https://www.msys2.org/#installation), follow steps 1 to 4 only. In step 4, untick "Run MSYS2 64-bit now" before clicking Finish.
1. [Download iOS-OTA-Downgrader here](https://github.com/LukeZGD/iOS-OTA-Downgrader/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone --depth 1 https://github.com/LukeZGD/iOS-OTA-Downgrader.git`
1. Start the script: Run `restore.cmd`.
    - It may only show up as `restore`. If this is the case, run the one with the gears icon. I recommend to [make Windows show file extensions](https://www.howtogeek.com/205086/beginner-how-to-make-windows-show-file-extensions/) to avoid confusion.
1. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

## Section 2 - Set up iOS device

1. Connect your iOS device to your PC/Mac and place your device in DFU mode.
1. Place your device in pwned DFU mode with an external tool.
    - You will have difficulty getting this step done successfully on Windows. Use Linux/macOS instead. 

## Section 3 - Downgrading the device

1. Start the script by running `restore.cmd` (same procedure in Section 1)
1. When the main menu shows up, type '1' and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and follow the given instructions to put the device to pwnDFU mode.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
