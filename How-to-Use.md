- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. [See the README for details](https://github.com/LukeZGD/Legacy-iOS-Kit/blob/main/README.md#Legacy-iOS-Kit) before continuing.
- **I (LukeZGD) will not be held responsible for any consequences or damages that may happen to your devices. Proceed at your own risk.**

---

## Initial Setup

Legacy iOS Kit needs initial setup before usage. Please select your operating system.

<details>
<summary>Linux</summary>

1. [Download Legacy iOS Kit here](https://github.com/LukeZGD/Legacy-iOS-Kit/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone --depth 1 https://github.com/LukeZGD/Legacy-iOS-Kit.git`
1. Open a Terminal window.
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.
1. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

<details>
<summary>macOS</summary>

1. [Download Legacy iOS Kit here](https://github.com/LukeZGD/Legacy-iOS-Kit/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone https://github.com/LukeZGD/Legacy-iOS-Kit.git`
1. Open a Terminal window.
1. **Optional:** Install bash, libimobiledevice, and libirecovery from [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/).
    - For Homebrew: `brew install bash libimobiledevice libirecovery`
    - For MacPorts: `sudo port install bash libimobiledevice libirecovery`
    - After the installation, you might need to exit and open another Terminal window.
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.
1. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

<details>
<summary>Windows</summary>

- ** Windows users should use Legacy iOS Kit on Linux or macOS instead.**
- You can easily create an Ubuntu live USB with tools like [Rufus](https://rufus.ie/) or [Ventoy](https://www.ventoy.net/). Make sure to enable [Persistent Storage](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html), or use another USB drive to store Legacy iOS Kit and its files.
- Files for Windows are still available for those who want to try it, but they are not available in releases, and users will have to know how to use MSYS2 command line.

</details>

## Usage

Please select your usage.

- [Restore (and jailbreak) a 32-bit device to iOS 8.4.1/6.1.3. (OTA signed)](Restore-32-bit-device)
- [Restore (and jailbreak) any iPhone 4 and older device to latest/lower iOS version.](Restore-iPhone-4-and-older)
- [Jailbreak any 32-bit device on its current iOS version.](Jailbreaking-with-Legacy-iOS-Kit)
- [Restore an A7 device to iOS 10.3.3. (OTA signed)](Restore-A7-device-to-iOS-10.3.3)
- [Restore a 32-bit device to a lower iOS version with SHSH blobs.](Restore-32-bit-device)
- [Restore a 32-bit device to a lower iOS version with iOS 7.1.x blobs. (powdersn0w)](Restore-32-bit-device)
- [Save onboard SHSH blobs of my current iOS version. (32-bit devices only)](Saving-onboard-SHSH-blobs-of-current-iOS-version)
- [Save SHSH blobs from Cydia servers. (32-bit devices only)](Save-SHSH-blobs-from-Cydia-servers)
