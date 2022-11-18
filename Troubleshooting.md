## Common issues
- **If something in the process does not work for you:** try unplugging/replugging the device, switching between different USB ports/cables, also try USB 2.0 or 3.0 ports
- **IPSW file integrity** will be verified before restoring and/or creating custom IPSW (if custom IPSW is already created, this will be skipped) This is done to make sure that the IPSW is not corrupt or incomplete.
- **For users having issues with missing libraries/tools:** re-install dependencies by deleting the `first_run` file in `resources`, then run the script again.
- If your device is not being detected in normal mode, make sure to also trust the computer by selecting "Trust" at the pop-up.
  - **macOS/Windows:** Double-check if the device is being detected by iTunes/Finder.
  - **Linux:** Run `sudo systemctl restart usbmuxd` then try to run the script again. This also helps with "restore mode" issues.
- **32-bit devices**: If SSH fails for you, [try these steps](#32-bit-devices) to make sure that SSH is successful
- Exit DFU Mode: Hold the TOP and HOME buttons of your device for about 15 seconds.
- Exit Recovery Mode: Run the script while the device is in recovery mode, select Downgrade Device, and select the option to exit recovery.
- **When opening an issue, send the FULL log. If you only send a partial log or not send a log at all, your issue will be dismissed and closed.**
- [Using manually saved SHSH blobs](#using-manually-saved-shsh-blobs)
- [Clearing NVRAM](#clearing-nvram)

## Script arguments
- **EntryDevice** - If the script is reading the ECID of your device incorrectly, you may also put it manually. To do this, run the script with `EntryDevice` as an argument.
- **NoColor** - If the text displayed by the script is unreadable because of the color, you can disable it. To do this, run the script with `NoColor` as an argument.
- **NoDevice** - To perform operations without an iOS device connected, run the script with `NoDevice` as an argument.
    - In NoDevice mode, your only options are to Save OTA Blobs, and Create Custom IPSW for 32-bit devices.
- **PwnedDevice** - To enter [DFU Advanced Menu](#dfu-advanced-menu-for-32-bit-devices), run the script with `PwnedDevice` as an argument.
    - For more information, see the DFU Advanced Menu section below or by clicking the link above
- Example of usage with argument: `./restore.sh NoColor`
    - For Windows, edit `restore.cmd` and append the argument/s needed
- The script also accepts multiple arguments. Example: `./restore.sh EntryDevice PwnedDevice`

## Notes for iPhone4Down
- If you want to go back and restore to iOS 7.1.2, you need to disable the exploit
    - From the main menu, select "Disable/Enable exploit" > "Disable exploit"
    - If disabling the exploit did not work: [Follow the steps for Clearing NVRAM](#clearing-nvram)
- This script uses powdersn0w (or for iOS 4.3.x, an older Linux compiled version of ch3rryflower) and mostly automates the downgrade process for the iPhone 4
    - Windows users are recommended to create a Linux live USB (see Requirements)
    - macOS users should use [cherryflowerJB](https://web.archive.org/web/20210322151509/https://dora2ios.web.app/CFJB/) or [powdersn0w](https://dora2ios.web.app/konayuki/index.html) instead of iPhone4Down for better support
    - Restoring to iOS 4.3.x is supported on Linux only. For macOS users, use cherryflowerJB instead
    - Booting SSH ramdisk is not supported on Windows.
- **This supports iPhone 4 GSM and CDMA (iPhone3,1 and iPhone3,3)**
    - Restoring with blobs, restoring to 7.1.2, and entering kDFU mode supports all iPhone 4 models
    - iPhone4Down's iPhone3,3 support on Linux requires the installation of [darling](https://github.com/darlinghq/darling)
    - For Ubuntu/Debian, install the .deb from darling's latest release. For Arch, you may install `darling-bin` from the AUR. For other distros, you might have the build darling yourself.
- The downgrades have the option to jailbreak
- Take note that iPhone4Down downgrades are not compatible with all models
    - 8GB models may not work with downgrades below iOS 6
    - Newer models may not work with downgrades below iOS 5
    - If your device is not compatible as mentioned above, you will get the error `could not retrieve device serial number`
    - You can use [Reincubate](https://reincubate.com/lookup) to check whether your device is compatible or not
- It is recommended to use an Intel PC/Mac as entering pwnDFU can be a lot more unreliable on devices running AMD CPUs (this includes encountering `Segmentation fault` errors with pwnedDFU)
- You NEED a working Home and Top/Power button to enter proper DFU mode in order to use iPhone4Down. kDFU mode will NOT work!

## macOS
- macOS users may have to install libimobiledevice and libirecovery from [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/). This is optional, but recommended if you are having any issues.
  - For Homebrew: `brew install libimobiledevice libirecovery`
  - For MacPorts: `sudo port install libimobiledevice libirecovery`
  - The script will detect this automatically and will use the Homebrew/MacPorts versions of the tools
- If some tools are not working, you may try to `git clone` the repo: `git clone --depth 1 https://github.com/LukeZGD/iOS-OTA-Downgrader.git` then try again from there
  - You may also try this: `cd` to where the files are extracted, then run `xattr -dr com.apple.quarantine resources/tools`
  - If nothing else works, you may have to try disabling Gatekeeper: `sudo spctl --master-disable`

## Linux
- ipwndfu is unfortunately very unreliable on Linux, you may have to try multiple times.
  - You may also try in a live USB
  - You may also try to compile and use [gaster](https://github.com/0x7ff/gaster/) to pwn your A7 device. Download/clone the repo, run `make libusb` to compile, and run `./gaster pwn` to use
  - You may have to get a machine running macOS to get your device to enter pwnDFU mode, or use iPwnder Lite ([Tutorial](https://www.reddit.com/r/LegacyJailbreak/comments/pyzyc2/tutorial_short_tutorial_to_downgrade_most_a7_to/))
  - For advanced users: Hackintosh and macOS KVM with USB passthrough should also work if set up properly

## Windows
- **I highly recommend Windows users to use iOS-OTA-Downgrader on Linux or macOS instead.** You may create a Linux live USB, and this can easily be done with tools like [Ventoy](https://www.ventoy.net/).
- **Support for A7 devices is limited.** More details below.
- There are multiple features of iOS-OTA-Downgrader that are not supported on Windows. This includes "Other" restores with SHSH blobs for 32-bit devices, and pwnDFU support for iPhone 4 and A7 devices.
- Custom IPSWs for 32-bit devices created in the Windows version are NOT compatible with Linux/macOS futurerestore.
- Windows users may encounter errors like `Unable to send APTicket` or `Unable to send iBEC` in the restore process.
  - To fix this, [follow steps 1 to 5 here](https://github.com/futurerestore/futurerestore/#unable-to-send-ibec-error--8).
  - After following the steps above, run the script again and let the device exit recovery mode.
  - When the device boots up, follow the procedure again starting in Section 2. This time, it should get past the previous errors mentioned.
  - If the troubleshooting steps still did not work, consider creating a Linux live USB.
  - [More troubleshooting steps here](https://ios.cfw.guide/futurerestore-help/)
- If you want to restore your A7 device on Windows, you need to first put the device in pwnDFU mode with signature checks disabled. Since entering pwnDFU mode is not supported on Windows, you need to use a Mac/Linux machine or another iOS device to do so. If your device is not in pwnDFU mode, the restore will NOT proceed!
  - Windows users may create a Linux live USB.
  - For entering pwnDFU mode, use ipwndfu, iPwnder32, or iPwnder Lite ([Tutorial](https://www.reddit.com/r/LegacyJailbreak/comments/pyzyc2/tutorial_short_tutorial_to_downgrade_most_a7_to/))

## A7 devices
- Do not use USB-C to lightning cables as this can prevent a successful restore
- Entering pwnDFU mode can fail a lot on Linux especially for A7 devices.
- Entering pwnDFU mode will likely fail on devices running AMD CPUs.
- If the script cannot find your device in pwnREC mode or gets stuck, you may have to start over by [force restarting](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) and re-entering recovery/DFU mode
- Use an Intel or Apple Silicon PC/Mac as entering pwnDFU (checkm8) may be a lot more unreliable on devices with AMD CPUs
- Apple Silicon Mac users running macOS 11.3 and newer may encounter issues entering pwnDFU mode (see [issue #114](https://github.com/LukeZGD/iOS-OTA-Downgrader/issues/114))
- If you get an error after `sending kernelcache` with futurerestore, try these steps:
  - Exit recovery mode, the script can do this for you
  - [Follow the steps for Clearing NVRAM](#clearing-nvram)

## 32-bit devices
- To make sure that SSH is successful, try these steps
  - Reinstall OpenSSH/Dropbear, reboot and rejailbreak, then reinstall them again
  - [You can also use kDFUApp to enter kDFU mode](#dfu-advanced-menu-for-32-bit-devices)
- To devices with baseband, this script will restore your device with the latest baseband
- This script can also be used to just enter kDFU mode for all supported devices
- This script can work on virtual machines, but I will not provide support for them
- If you get stuck in recovery mode after downgrading, or your device is unable to activate, try these steps:
  - Restore back to the latest iOS version
  - [Follow the steps for Clearing NVRAM](#clearing-nvram)
  - If using Windows, use the Linux/macOS versions instead
- There is an option to skip baseband update for downgrading. By default, this is enabled for iPad2,3; [see here](https://twitter.com/_m1sta/status/1451053312476856320). This can be enabled for other devices by modifying `device.sh` in `resources` (see the line with `DisableBBUpdate`, replace iPad2,3 with your device)

## Jailbreak Option for 32-bit devices
- If you cannot open Cydia after restoring with Jailbreak Option enabled, unfortunately I cannot help much. It is something that I cannot figure out and fix, sorry.
    - I have tested the Jailbreak Option successfully on iPad3,3 8.4.1, iPhone4,1 6.1.3 and 8.4.1, and iPhone5,2 8.4.1. Even if I have tested successfully on these, others may have varying results for some reason.
    - You may have to restore back to latest, downgrade again with the Jailbreak Option disabled, then sideload/jailbreak manually.
- If you have problems with Cydia, remove the ultrasn0w repo and close Cydia using the app switcher, then try opening Cydia again
- If you cannot find Cydia in your home screen, try accessing Cydia through Safari with `cydia://` and install "Jailbreak App Icons Fix" package from my Cydia repo: https://lukezgd.github.io/repo/
- p0sixspwn will be used for iOS 6.1.3, and EtasonJB or daibutsu for iOS 8.4.1
- For some devices, EtasonJB untether is unstable and not working properly, so daibutsu jailbreak will be used on the following devices:
    - iPad 2 Rev A (iPad2,4)
    - iPad mini 1 (iPad2,5, iPad2,6, iPad2,7)
    - iPad 3 (iPad3,1, iPad3,2, iPad3,3)
    - iPhone 4S (iPhone4,1)
    - iPhone 5 (iPhone5,2)
    - iPod touch 5th gen (iPod5,1)
- iPhone4,1 and iPhone5,2 users can choose between daibutsu and EtasonJB. If one does not work, you may try again with the other.
- Custom IPSW files with daibutsu end with `CustomD`, and EtasonJB with `CustomE`. More details about custom IPSW names below.
- For devices jailbroken with EtasonJB, there is no need to install "Stashing for #etasonJB" package from Karen's repo, as stashing is already enabled
- For devices jailbroken with daibutsu, add the system repo for future updates to the untether package: https://dora2ios.github.io/repo/
- For devices jailbroken with daibutsu and want to use Coolbooter Untetherer, apply this fix/workaround using MTerminal:
    ```
    su
    (enter password, default is 'alpine')
    mkdir /taig
    touch /taig/taig
    ```
- You may also add OpenSSH to the custom IPSW with jailbreak option enabled, this could also be useful (see `ipsw.sh` in `resources`). You will find 2 instances of these lines:
    ```
    #JBFiles+=("../resources/jailbreak/sshdeb.tar")                                       # uncomment to add openssh to custom ipsw
    #JailbreakFiles $JBURL/sshdeb.tar sshdeb.tar 0bffece0f8fd939c479159b57e923dd8c06191d3 # uncomment to add openssh to custom ipsw
    ```
- For all instances of the given lines above, remove the `#` at the beginning of JBFiles and JailbreakFiles:
    ```
    JBFiles+=("../resources/jailbreak/sshdeb.tar")                                       # uncomment to add openssh to custom ipsw
    JailbreakFiles $JBURL/sshdeb.tar sshdeb.tar 0bffece0f8fd939c479159b57e923dd8c06191d3 # uncomment to add openssh to custom ipsw
    ```

## Custom IPSW names
- The custom IPSWs generated may have letter/s at the end of the file name. Here is a list of what each letter means.
- **B** - Baseband update is disabled for this custom IPSW
- **D** - daibutsu is used for the jailbreak
- **E** - EtasonJB is used for the jailbreak
- **JB** - The custom IPSW is created with the jailbreak option enabled (Windows only)
- **N** - The custom IPSW is created with the jailbreak option disabled
- **W** - The custom IPSW is created for Windows
    - For 32-bit devices, it is not compatible with iOS-OTA-Downgrader on macOS/Linux
    - For A7 devices, the custom IPSW is compatible across all platforms

## DFU Advanced Menu for 32-bit devices
- For this section, A6/A6X refers to iPhone 5 and iPad 4 devices, while A5/A5X refers to the rest of the supported 32-bit devices.
- Here are the ways to enter DFU Advanced Menu:
    - Place your iOS device in **pwnDFU mode**. For A5/A5X devices, you need an Arduino and USB Host Shield to do so. More details below: [DFU Advanced Menu (A5/A5X pwnDFU mode with Arduino and USB Host Shield)](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#dfu-advanced-menu-a5a5x-pwndfu-mode-with-arduino-and-usb-host-shield)
    - Place your iOS device in **kDFU mode**. More details below: [DFU Advanced Menu (kDFU mode)](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#dfu-advanced-menu-kdfu-mode)
    - Place your iOS device in **Recovery mode** or **Normal DFU mode**. This is for A6/A6X devices only.
    - After placing the device in the required mode, run iOS-OTA-Downgrader with the `PwnedDevice` argument. [Proceed here for a step-by-step tutorial](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Downgrade-my-32-bit-device-(macOS-Linux,-A6-A6X-device)).

## DFU Advanced Menu (A5/A5X pwnDFU mode with Arduino and USB Host Shield)
- For A5/A5X devices, "pwnDFU mode (A5)" option can be used, BUT ONLY IF the device is put in pwnDFU mode beforehand, with [synackuk checkm8-a5](https://github.com/synackuk/checkm8-a5) using an Arduino and USB Host Shield.
- Proceed here for a video tutorial on how to install and use checkm8-a5: https://www.youtube.com/watch?v=efAxIXieCLM
- If entering pwnDFU mode and/or sending pwned iBSS failed, the downgrade/restore will not work, and you need to [force restart](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) to try again.
- When selecting the "pwnDFU mode (A5)" option, two iBSS options will be asked. I would recommend for users to either:
    - Run checkm8-a5, send pwned iBSS manually (using ipwndfu or other methods), then select Y for "No iBSS Option", or
    - Run checkm8-a5, do not send pwned iBSS, select N for "No iBSS Option", select Y for "Send iBSS Option" for ipwndfu to send pwned iBSS. This does not work on ARM Macs.

## DFU Advanced Menu (kDFU mode)
- Select the "kDFU mode" option if your device is already in kDFU mode.
- Example of this is selecting "Put Device in kDFU Mode" from the main menu, or using kDFUApp by tihmstar.
- kDFUApp can be installed from my repo: https://lukezgd.github.io/repo/
- You might need to follow [Section 2.1](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Downgrade-my-32-bit-device-(macOS-Linux,-jailbroken)#section-21---installing-dropbear-for-ios-10-only) (for step 6, install kDFUApp instead of Dropbear).
- Some devices are not supported by kDFUApp. To add support for more devices and iOS versions, make sure to also install "kDFUApp Bundles" from my repo
- kDFUApp works on iOS versions 6.0 to 9.3.6. Other versions are not supported.

## Using manually saved SHSH blobs
- Restoring to other versions with saved SHSH blobs is done with the "Other" downgrade option. This will ask for the IPSW and SHSH files for the version that you want to downgrade to.
- If you want to use other manually saved OTA blobs, create a folder named `saved`, then within it create another folder named `shsh`. You can then put your blob inside that folder.
  - The naming of the blob should be: `(ECID in Decimal)_(ProductType)_(Version)-(BuildVer).shsh(2)`
  - Example with path: `saved/shsh/123456789012_iPad2,1_8.4.1-12H321.shsh`
- The BuildVer for 6.1.3 is `10B329`, 8.4.1 is `12H321`, and 10.3.3 is `14G60`

## Clearing NVRAM
- For A7 devices, this might only work on older iOS versions.
- For 32-bit devices, this is to clear up NVRAM values from downgrading with cherry/powdersn0w.
- For iPhone4Down, this is for fixing 7.1.2 recovery mode, or getting stuck at Apple logo after downgrading.
    - For fixing 7.1.2 recovery mode, try disabling the exploit first. If that did not work for some reason, you may restore to 4.3.5, 5.1.1, 6.1.3, or any other version other than 7.1.2 with the jailbreak option enabled before continuing.
    - For fixing getting stuck at Apple logo, you may disable the exploit, then restore to 7.1.2 with the jailbreak option enabled before continuing.
    - You may also use SSH Ramdisk, and run the `nvram -c` command from there.
- Follow these troubleshooting steps below if needed.
- [Jailbreak your device](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Jailbreaking)
- Install MTerminal or NewTerm from Cydia/Sileo
- Run these commands:
    ```
    su
    (enter password, default is 'alpine')
    nvram -c
    sync
    ```
- Then you may try to downgrade/restore again
