- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. [See the README for details](https://github.com/LukeZGD/Legacy-iOS-Kit/blob/main/README.md#Legacy-iOS-Kit) before continuing.
- **I (LukeZGD) will not be held responsible for any consequences or damages that may happen to your devices. Proceed at your own risk.**

---

## Initial Setup

Legacy iOS Kit needs initial setup before usage. Please select your operating system.

<details>
<summary>Linux</summary>

1. [Download Legacy iOS Kit here](https://github.com/LukeZGD/Legacy-iOS-Kit/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone https://github.com/LukeZGD/Legacy-iOS-Kit`
1. Open a Terminal window.
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.

![image](https://i.imgur.com/5jXgCih.gif)

4. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

<details>
<summary>macOS</summary>

1. [Download Legacy iOS Kit here](https://github.com/LukeZGD/Legacy-iOS-Kit/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone https://github.com/LukeZGD/Legacy-iOS-Kit`
1. Open a Terminal window.
1. Install bash, curl, and libusb from [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/).
    - Homebrew: `brew install bash curl libusb`
    - MacPorts: `sudo port install bash curl libusb`
    - For older macOS versions (< 11.0), this step is required. Also use MacPorts, not Homebrew.
    - For OS X 10.11, also install cocoadialog: `sudo port install cocoadialog`
    - For macOS 10.15 and newer, this step is optional, but highly recommended for full functionality.
    - After the installation, exit the current Terminal window and open another one.
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.

![image](https://i.imgur.com/5jXgCih.gif)

5. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

<details>
<summary>Windows</summary>

- **Windows users should use Legacy iOS Kit on Linux or macOS instead.**
- You can easily create an Ubuntu live USB with tools like [Rufus](https://rufus.ie/). Make sure to enable [Persistent Storage](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html), or use another USB drive to store Legacy iOS Kit and its files.
- Files for Windows have been removed from the repo. The final version is available [here](https://github.com/LukeZGD/Legacy-iOS-Kit/files/14790995/Legacy-iOS-Kit_windows_v23.08.02.zip). It will no longer be updated, tested, or fixed.

1. Install [iTunes 12.6.5](https://secure-appldnld.apple.com/itunes12/091-87819-20180912-69177170-B085-11E8-B6AB-C1D03409AD2A6/iTunes64Setup.exe) or older.
    - Make sure to not install the Microsoft Store version of iTunes.
    - You may also use [iTunes 12.4.3](https://secure-appldnld.apple.com/itunes12/031-69284-20160802-7E7B2D20-552B-11E6-B2B9-696CECD541CE/iTunes64Setup.exe) instead
    - Make sure to install iTunes in the default location of the C: drive.
1. Install [MSYS2](https://www.msys2.org/#installation), follow steps 1 to 4 only. In step 4, untick "Run MSYS2 now" before clicking Finish.
    - Make sure to install MSYS2 in the default location of the C: drive.
1. Download Legacy iOS Kit and extract the zip archive.
1. Start the script: Run `restore.cmd`.
    - It may only show up as `restore`. In this case, run the one with the gears icon. I recommend to [make Windows show file extensions](https://www.howtogeek.com/205086/beginner-how-to-make-windows-show-file-extensions/) to avoid confusion.
1. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

## Usage

Please select your usage.

- [Restore/Downgrade a 32-bit device to iOS 8.4.1/6.1.3.](Restore-32-bit-device)
- [Restore/Downgrade (and hacktivate) an iPhone 2G/3G/3GS/4, iPod touch 1/2/3, iPad 1.](Restore-iPhone-4-and-older)
- [Restore/Downgrade an A7 device to iOS 10.3.3.](Restore-A7-device-to-iOS-10.3.3)
- [Restore/Downgrade a 32-bit device to an iOS version I have SHSH blobs for.](Restore-32-bit-device)
- [Restore/Downgrade a 32-bit device to other iOS versions using iOS 7 blobs. (powdersn0w)](Restore-32-bit-device)
- [Jailbreak a 32-bit device on its current iOS version.](Jailbreaking-with-Legacy-iOS-Kit)
- [Save onboard SHSH blobs of my current iOS version.](Saving-onboard-SHSH-blobs-of-current-iOS-version)
- [Save SHSH blobs from Cydia servers. (32-bit devices only)](Save-SHSH-blobs-from-Cydia-servers)
- [Sideload apps to iOS device on Linux](Sideloading-on-Linux)
- [Activate iOS device](Activation)
- [Hacktivate old iPhone (activate without valid SIM card)](Hacktivation)
- [Boot an SSH Ramdisk](SSH-Ramdisk)
- [Install IPA files to jailbroken iOS device](Install-IPA-AppSync)


## More info about the options

- [Restore/Downgrade](Restore-Downgrade)
    - [OTA Downgrade](OTA-Downgrade)
    - [powdersn0w](powdersn0w)
- [Jailbreak Device](Jailbreaking)
- [Sideload IPA (Linux only)](Sideloading-on-Linux)
- [Data Management](Data-Management)
- [App Management -> Install IPA (AppSync)](Install-IPA-AppSync)
- [Device Management](Device-Management)
- [Hacktivation](Hacktivation)
- [SSH Ramdisk](SSH-Ramdisk)
