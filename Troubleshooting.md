## Common issues
- **If something in the process does not work for you:** try unplugging/replugging the device, switching between different USB ports/cables, also try USB 2.0 or 3.0 ports
- **IPSW file integrity** will be verified before restoring and/or creating custom IPSW (if custom IPSW is already created, this will be skipped) This is done to make sure that the IPSW is not corrupt or incomplete.
- **For users having issues with missing libraries/tools:** re-install dependencies by deleting the `libimobiledevice` folder in `resources`, then run the script again.
- If your device is not being detected in normal mode, make sure to also trust the computer by selecting "Trust" at the pop-up.
  - For Windows and macOS users, double-check if the device is being detected by iTunes/Finder.
- **32-bit devices**: If SSH fails for you, [try these steps](#32-bit-devices) to make sure that SSH is successful
- [Using manually saved OTA blobs](#using-manually-saved-ota-blobs)
- [Clearing NVRAM](#clearing-nvram)

## Windows
- **I recommend Windows users to use iOS-OTA-Downgrader on Linux or macOS instead.** You may create a Linux live USB, and this can easily be done with tools like [Ventoy](https://www.ventoy.net/).
- **Restoring to other versions with SHSH blobs for 32-bit devices is not supported.**
- **Flashing the latest baseband to 32-bit devices is not supported.**
- **Support for A7 devices is limited.** More details below.
- Custom IPSWs created in the Windows version are NOT compatible with the latest Linux/macOS version (main branch)
- Windows users may encounter errors like `Unable to send APTicket` or `Unable to send iBEC` in the restore process.
  - To fix this, [follow steps 1 to 5 here](https://github.com/m1stadev/futurerestore/tree/test#unable-to-send-ibec-error--8).
  - After following the steps above, run the script again and let the device exit recovery mode.
  - When the device boots up, jailbreak the device and run the script again. This time, it will get past the previous errors mentioned.
  - If the troubleshooting steps still did not work, consider creating a Linux live USB.
  - [More troubleshooting steps here](https://ios.cfw.guide/futurerestore-help/)
- If you want to restore your A7 device on Windows, you need to first put the device in pwnDFU mode with signature checks disabled. Since entering pwnDFU mode is not supported on Windows, you need to use a Mac/Linux machine or another iOS device to do so. If your device is not in pwnDFU mode, the restore will NOT proceed!
  - Windows users may create a Linux live USB.
  - For entering pwnDFU mode, use ipwndfu, iPwnder32, or iPwnder Lite ([Tutorial](https://www.reddit.com/r/LegacyJailbreak/comments/pyzyc2/tutorial_short_tutorial_to_downgrade_most_a7_to/))

## macOS
- macOS users may have to install libimobiledevice and libirecovery from [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/). This is optional, but recommended.
  - For Homebrew: `brew install libimobiledevice libirecovery`
  - For MacPorts: `sudo port install libimobiledevice libirecovery`
  - The script will detect this automatically and will use the Homebrew/MacPorts versions of the tools
- If some tools are not working, you may try to `git clone` the repo: `git clone --depth 1 git://github.com/LukeZGD/iOS-OTA-Downgrader.git` then try again from there
  - You may also try this: `cd` to where the files are extracted, then run `xattr -dr com.apple.quarantine resources/tools`
  - If nothing else works, you may have to try disabling Gatekeeper: `sudo spctl --master-disable`

## Linux
- ipwndfu is unfortunately very unreliable on Linux, you may have to try multiple times.
  - You may also try in a live USB
  - You may have to get a machine running macOS to get your device to enter pwnDFU mode, or use iPwnder Lite ([Tutorial](https://www.reddit.com/r/LegacyJailbreak/comments/pyzyc2/tutorial_short_tutorial_to_downgrade_most_a7_to/))
  - For advanced users: Hackintosh and macOS KVM with USB passthrough also work

## A7 devices
- Do not use USB-C to lightning cables as this can prevent a successful restore
- If the script cannot find your device in pwnREC mode or gets stuck, you may have to start over by [force restarting](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) and re-entering recovery/DFU mode
- Use an Intel or Apple Silicon PC/Mac as entering pwnDFU (checkm8) may be a lot more unreliable on AMD devices
- Apple Silicon Mac users running macOS 11.3 and newer may encounter issues entering pwnDFU mode (see [issue #114](https://github.com/LukeZGD/iOS-OTA-Downgrader/issues/114))
- If you get an error after `sending kernelcache` with futurerestore, try these steps:
  - Exit recovery mode, the script can do this for you
  - [Follow the steps for Clearing NVRAM](#clearing-nvram)

## 32-bit devices
- To make sure that SSH is successful, try these steps
  - Reinstall OpenSSH/Dropbear, reboot and rejailbreak, then reinstall them again
  - [You can also use kDFUApp to enter kDFU mode](#dfu-advanced-menu-for-32-bit-devices) (not supported on iOS 10)
- To devices with baseband, this script will restore your device with the latest baseband, if the Latest Baseband option is enabled
- This script can also be used to just enter kDFU mode for all supported devices
- This script can work on virtual machines, but I will not provide support for them
- If you get stuck in recovery mode after downgrading, or your device is unable to activate, try these steps:
  - Restore back to the latest iOS version
  - [Follow the steps for Clearing NVRAM](#clearing-nvram)

## Jailbreak Option for 32-bit devices
- If you cannot open Cydia, unfortunately I cannot help much.
    - Let me know what device you are using here on [issue #135](https://github.com/LukeZGD/iOS-OTA-Downgrader/issues/135).
    - I have tested the Jailbreak Option successfully on iPad3,3 - 8.4.1, and iPhone4,1 - 6.1.3 and 8.4.1.
    - You may have to restore back to latest and downgrade again with the Jailbreak Option disabled.
- If you have problems with Cydia, remove the ultrasn0w repo and close Cydia using the app switcher, then try opening Cydia again
- If you cannot find Cydia in your home screen, try accessing Cydia through Safari with `cydia://` and install "Jailbreak App Icons Fix" package from my Cydia repo: https://lukezgd.github.io/repo/
- p0sixspwn will be used for iOS 6.1.3, and EtasonJB or daibutsu for iOS 8.4.1
- For some devices, EtasonJB untether is unstable and not working properly, so daibutsu jailbreak will be used on the following devices:
    - iPad 2 (iPad2,4)
    - iPad mini 1 (iPad2,5, iPad2,6, iPad2,7) (this is now disabled due to issues)
    - iPad 3 (iPad3,1, iPad3,2, iPad3,3)
    - iPhone 4S (iPhone4,1)
    - iPod touch 5th gen (iPod5,1)
    - See [PR #129](https://github.com/LukeZGD/iOS-OTA-Downgrader/pull/129) for more details
- For devices jailbroken with EtasonJB, there is no need to install "Stashing for #etasonJB" package, as stashing is already enabled
- For devices jailbroken with daibutsu, add the system repo for future updates to the untether: https://dora2ios.github.io/repo/
- For devices jailbroken with daibutsu and want to use Coolbooter Untetherer, apply this fix/workaround using Terminal:
    ```
    su
    (enter password, default is 'alpine')
    mkdir /taig
    touch /taig/taig
    ```

## DFU Advanced Menu for 32-bit devices
- For this section, A6/A6X refers to iPhone 5 and iPad 4 devices, while A5/A5X refers to the rest of the supported 32-bit devices.
- Here are the ways to enter DFU Advanced Menu:
    - Put your iOS device in kDFU mode. More details below.
    - Put your iOS device in recovery mode, or normal DFU mode. This method is for A6/A6X devices only.
    - Put your iOS device in pwnDFU mode. For A5/A5X devices, you need an Arduino and USB Host Shield to do so. More details below.
- Select the "kDFU mode" option if your device is already in kDFU mode.
    - Example of this is using kDFUApp by tihmstar. kDFUApp can also be installed from my repo: https://lukezgd.github.io/repo/
    - Some devices are not supported by kDFUApp. To add support for more devices, install "kDFUApp Bundles", also from my repo
    - kDFUApp works on iOS 6 to 9 only. iOS 5 and 10 are not supported.
- For A6/A6X devices, "DFU mode (A6)" option can be used to put your device in pwnDFU mode and proceed with the downgrade/restore.
- For A5/A5X devices, "pwnDFU mode (A5)" option can be used, BUT ONLY IF the device is put in pwnDFU mode beforehand, with [checkm8-a5](https://github.com/synackuk/checkm8-a5) using an Arduino and USB Host Shield.
- If entering pwnDFU mode and/or sending pwned iBSS failed, the downgrade/restore will not work, and you need to [force restart](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) to try again.

## Using manually saved OTA blobs
- If you want to use other manually saved OTA blobs, create a folder named `saved`, then within it create another folder named `shsh`. You can then put your blob inside that folder.
  - The naming of the blob should be: `(ECID in Decimal)_(ProductType)_(Version)-(BuildVer).shsh(2)`
  - Example with path: `saved/shsh/123456789012_iPad2,1_8.4.1-12H321.shsh`
- The BuildVer for 6.1.3 is `10B329`, 8.4.1 is `12H321`, and 10.3.3 is `14G60`

## Clearing NVRAM
- Follow these troubleshooting steps below if needed:
- [Jailbreak your device](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Jailbreaking)
- Install MTerminal or NewTerm from Cydia/Sileo
- Run these commands:
    ```
    su
    (enter password, default is 'alpine')
    nvram -c
    sync
    ```
- Then you may try to downgrade again
