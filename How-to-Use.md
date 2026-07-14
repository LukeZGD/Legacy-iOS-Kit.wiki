- The procedure will be depending on your usage, operating system, and iOS device. Make sure that your setup is supported by the script. [See the README for details](https://github.com/LukeZGD/Legacy-iOS-Kit/blob/main/README.md#Legacy-iOS-Kit) before continuing.
- **I (LukeZGD) will not be held responsible for any consequences or damages that may happen to your devices. Proceed at your own risk.**

---

## Initial Setup

Legacy iOS Kit needs initial setup before usage. Please select your operating system.

<details>
<summary>Linux/macOS</summary>

- Note for older macOS: If you are having issues with "certificate" errors, install the "Signed iOS Bundle (iOS 5+)" certificate bundle from this website using Safari: http://tlsroot.litten.ca

1. [Download Legacy iOS Kit here](https://github.com/LukeZGD/Legacy-iOS-Kit/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone --filter=blob:none https://github.com/LukeZGD/Legacy-iOS-Kit`
    - For git clone, shallow clones (like `--depth 1`) are not supported. Do a blobless clone instead, as shown above.
1. Open a Terminal window.
1. (macOS only) Install Xcode Command Line Tools by running this command: `xcode-select --install`
1. Start the script: Go to where the extracted files are located, drag `restore.sh` to the Terminal window, and press Enter/Return.

![image](https://i.imgur.com/5jXgCih.gif)

4. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

</details>

<details>
<summary>Windows</summary>

- **There is no Windows version of Legacy iOS Kit. It will never be supported.**
- **Windows users should use Legacy iOS Kit on Linux or macOS instead.**
- You can easily create a Linux Mint live USB with [Rufus](https://rufus.ie/). Make sure to enable [Persistent Storage](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html), or use another USB drive to store Legacy iOS Kit and its files.
- Tutorial: https://legacyios.com/linuxusb/
    - Make sure to set the Persistent partition size to enable Persistent Storage. You may set this to the maximum.
    - For older systems, it is recommended to use a lightweight variant of Ubuntu like Linux Mint XFCE, Xubuntu, Lubuntu.
    - If you are on old version of Windows, use older versions of Rufus like [3.22 for Windows 7](https://github.com/pbatard/rufus/releases/tag/v3.22).
    - For older versions of Rufus (like 3.22). Use Ubuntu 22.04 (or [Mint 21](https://linuxmint.com/edition.php?id=313)) instead. Do not use latest Ubuntu/Mint since persistent storage will be broken.
    - If you are on Linux/macOS and need to create a live USB for some reason, you can do it with Ventoy using this guide: https://gist.github.com/LukeZGD/cdc59c5675ffd1eed37775949ba47a66

</details>

## Usage

Please select your usage.

- [Restore/Downgrade a 32-bit device to iOS 8.4.1/6.1.3.](Restore-32-bit-device)
- [Restore/Downgrade (and hacktivate) an iPhone 2G/3G/3GS/4/4S, iPod touch 1/2/3/4, iPad 1.](Restore-iPhone-4-and-older)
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
- [Install iOS 6 or 7 on iPod touch 3rd gen/iPad 1](touch3-ios6)
- [Install iOS 7 on iPod touch 4th gen](touch4-ios7)


## More info about the options

- [Restore/Downgrade](Restore-Downgrade)
    - [OTA Downgrade](OTA-Downgrade)
    - [powdersn0w](powdersn0w)
    - [DRA v6](DRA-v6)
    - [About Baseband](Baseband-Update)
    - [About futurerestore](futurerestore)
- [Jailbreak Device](Jailbreaking)
- [Sideload IPA](Sideloading-on-Linux)
- [App Management](App-Management)
- [App Management -> Install IPA](Install-IPA-AppSync)
- [Data Management](Data-Management)
- [Device Management](Device-Management)
- [Hacktivation](Hacktivation)
- [SSH Ramdisk](SSH-Ramdisk)
- [About TrollStore](TrollStore)
