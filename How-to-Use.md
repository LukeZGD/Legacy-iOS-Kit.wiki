- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. [See the README for details](https://github.com/LukeZGD/Legacy-iOS-Kit/blob/main/README.md#Legacy-iOS-Kit) before continuing.
- **I (LukeZGD) will not be held responsible for any consequences or damages that may happen to your devices. Proceed at your own risk.**

---

## Initial Setup

Legacy iOS Kit needs initial setup before usage. Please select your operating system.

<details>
<summary>Linux</summary>

1. [Download Legacy iOS Kit here](https://github.com/LukeZGD/Legacy-iOS-Kit/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone --filter=blob:none https://github.com/LukeZGD/Legacy-iOS-Kit`
    - For git clone, shallow clones (like `--depth 1`) are not supported. Do a blobless clone instead, as shown above.
    - Legacy iOS Kit supports `x86_64` and `arm64` on Linux. The `armhf` version is deprecated and will no longer receive updates.
    - You can get the final version for `armhf` [here](https://github.com/LukeZGD/Legacy-iOS-Kit-Keys/releases/download/a/Legacy-iOS-Kit_linux_armhf_v24.12.23.zip).
1. Open a Terminal window.
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.

![image](https://i.imgur.com/5jXgCih.gif)

4. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

<details>
<summary>macOS</summary>

1. [Download Legacy iOS Kit here](https://github.com/LukeZGD/Legacy-iOS-Kit/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone --filter=blob:none https://github.com/LukeZGD/Legacy-iOS-Kit`
    - For git clone, shallow clones (like `--depth 1`) are not supported. Do a blobless clone instead, as shown above.
1. Open a Terminal window.
1. Install [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/).
    - Make sure to install Xcode command line tools first: `xcode-select --install`
    - For macOS 12.7.6 and lower, use MacPorts. Do not use Homebrew, they do not support older macOS versions.
1. Install bash, curl, git from Homebrew or MacPorts.
    - For Homebrew: `brew install bash curl git`
    - For MacPorts: `sudo port install bash curl git`
    - For OS X 10.11 only, also install cocoadialog: `sudo port install cocoadialog`
    - After the installation, exit the current Terminal window and open another one.
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.

![image](https://i.imgur.com/5jXgCih.gif)

5. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

<details>
<summary>Windows</summary>

- **Windows users should use Legacy iOS Kit on Linux or macOS instead.**
- You can easily create an Ubuntu live USB with tools like [Rufus](https://rufus.ie/). Make sure to enable [Persistent Storage](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html), or use another USB drive to store Legacy iOS Kit and its files.
- Tutorial: https://ubuntu.com/tutorials/create-a-usb-stick-on-windows
    - Make sure to set the Persistent partition size to enable Persistent Storage. You may set this to the maximum.
    - For older systems, it is recommended to use a lightweight variant of Ubuntu like Linux Mint XFCE, Xubuntu, Lubuntu.
    - For older versions of Rufus (3.22), do not use the latest Ubuntu since persistent storage will be broken. Use 22.04 (or Mint 21) instead.

</details>

## Usage

Please select your usage.

- [Restore/Downgrade a 32-bit device to iOS 8.4.1/6.1.3.](Restore-32-bit-device)
- [Restore/Downgrade (and hacktivate) an iPhone 2G/3G/3GS/4, iPod touch 1/2/3, iPad 1.](Restore-iPhone-4-and-older)
- [Restore/Downgrade an A7 device to iOS 10.3.3.](Restore-A7-device-to-iOS-10.3.3)
- [Restore/Downgrade a 32-bit device to an iOS version I have SHSH blobs for.](Restore-32-bit-device)
- [Restore/Downgrade a 32-bit device to other iOS versions using iOS 7 blobs. (powdersn0w)](Restore-32-bit-device)
- [Restore/Downgrade a 64-bit device to an iOS version I have SHSH blobs for. (futurerestore)](futurerestore)
- [Jailbreak a 32-bit device on its current iOS version.](Jailbreaking-with-Legacy-iOS-Kit)
- [Save onboard SHSH blobs of my current iOS version.](Saving-onboard-SHSH-blobs-of-current-iOS-version)
- [Save SHSH blobs from Cydia servers. (32-bit devices only)](Save-SHSH-blobs-from-Cydia-servers)
- [Sideload apps to iOS device on Linux](Sideloading-on-Linux)
- [Activate iOS device](Activation)
- [Hacktivate old iPhone (activate without valid SIM card)](Hacktivation)
- [Boot an SSH Ramdisk (32-bit and 64-bit devices)](SSH-Ramdisk)
- [Install IPA files to jailbroken iOS device](Install-IPA-AppSync)


## More info about the options

- [Restore/Downgrade](Restore-Downgrade)
    - [OTA Downgrade](OTA-Downgrade)
    - [powdersn0w](powdersn0w)
    - [About Baseband](Baseband-Update)
    - [About futurerestore](futurerestore)
- [Jailbreak Device](Jailbreaking)
- [Sideload IPA](Sideloading-on-Linux)
- [Data Management](Data-Management)
- [App Management -> Install IPA (AppSync)](Install-IPA-AppSync)
- [Device Management](Device-Management)
- [Hacktivation](Hacktivation)
- [SSH Ramdisk](SSH-Ramdisk)
- [About TrollStore](TrollStore)
