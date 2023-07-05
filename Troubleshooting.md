## Common issues
- **If something in the process does not work for you:** try unplugging/replugging the device, switching between different USB ports/cables, also try USB 2.0 or 3.0 ports
- **IPSW file integrity** will be verified before restoring and/or creating custom IPSW (if custom IPSW is already created, this will be skipped) This is done to make sure that the IPSW is not corrupt or incomplete.
- **For users having issues with missing libraries/tools:** re-install dependencies by deleting the `firstrun` file in `resources`, then run the script again.
- If your device is not being detected in normal mode, make sure to also trust the computer by selecting "Trust" at the pop-up.
  - **macOS/Windows:** Double-check if the device is being detected by iTunes/Finder.
  - **Linux:** Run `sudo systemctl restart usbmuxd` then try to run the script again. This also helps with "restore mode" and USB SSH issues.
  - **Linux:** An alternative to restarting usbmuxd is to run these commands in another Terminal window:
   ```
   sudo systemctl stop usbmuxd
   sudo usbmuxd -p -f
   ```
- **32-bit devices**: If SSH fails for you, [try these steps](#32-bit-devices) to make sure that SSH is successful
- Exit DFU Mode: Hold the TOP and HOME buttons of your device for about 15 seconds.
- Exit Recovery Mode: Run the script while the device is in recovery mode, select Downgrade Device, and select the option to exit recovery.
- **When opening an issue, send the FULL log. If you only send a partial log or not send a log at all, your issue will be dismissed and closed.**
- [Using manually saved SHSH blobs](#using-manually-saved-shsh-blobs)
- [Clearing NVRAM](#clearing-nvram)

## Script arguments
- **EntryDevice** - If the script is reading the ECID of your device incorrectly, you may have to put it manually. To do this, run the script with `--entry-device` as an argument.
- **NoColor** - If the text displayed by the script is unreadable because of the color, you can disable it. To do this, run the script with `--no-color` as an argument.
- **NoDevice** - To perform operations without an iOS device connected, run the script with `--no-device` as an argument.
    - In NoDevice mode, your only options are to Save OTA Blobs, and Create Custom IPSW for 32-bit devices.
- Example of usage with argument: `./restore.sh --no-color --entry-device`
    - For Windows, edit `restore.cmd` and append the argument/s needed
    - The script accepts multiple arguments
- There are 2 optional arguments `--disable-sudoloop` and `--disable-usbmuxd` for Linux. (I don't recommend enabling any of these since default behavior should work fine in most cases, maybe only `--disable-usbmuxd` will be useful in case)
    - By default, Legacy iOS Kit stops the usbmuxd service and starts up `sudo usbmuxd -pz`. The `--disable-usbmuxd` argument disables this
    - By default, Legacy iOS Kit runs some tools as root like irecovery and idevicerestore among others. The `--disable-sudoloop` argument disables this
- Other options (full output of `--help`):

```
List of options:
    --activation-records      Enable dumping/stitching activation records
    --debug                   For script debugging (set -x and debug mode)
    --disable-bbupdate        Disable bbupdate and enable dumping/stitching baseband
    --disable-sudoloop        Disable running tools as root for Linux
    --disable-usbmuxd         Disable running usbmuxd as root for Linux
    --entry-device            Enable manual device and ECID entry
    --help                    Display this help message
    --no-color                Disable colors for script output
    --no-device               Enable no device mode
    --no-version-check        Disable script version checking

For devices compatible with powdersn0w and OTA restores (see README):
    --ipsw-verbose            Enable verbose boot option (powdersn0w only)
    --jailbreak               Enable jailbreak option
    --memory                  Enable memory option for creating IPSW

    * Default IPSW path: <script location>/name_of_ipswfile.ipsw
    * Default SHSH path: <script location>/saved/shsh/name_of_blobfile.shsh(2)
```

## Notes for iPhone 4 powdersn0w
- If you want to go back and restore to iOS 7.1.2, you need to disable the exploit
    - From the main menu, select "Disable/Enable exploit" > "Disable exploit" or "Clear NVRAM"
    - If disabling the exploit did not work: [Follow the steps for Clearing NVRAM](#clearing-nvram)
- This script uses powdersn0w and mostly automates the downgrade process for the iPhone 4
    - Windows users are recommended to create a Linux live USB (see Requirements)
    - macOS users also have the option to use [cherryflowerJB](https://web.archive.org/web/20210322151509/https://dora2ios.web.app/CFJB/) or [powdersn0w](https://web.archive.org/web/20221213010446/https://dora2ios.web.app/konayuki/index.html)
- **This supports iPhone 4 GSM and CDMA (iPhone3,1 and 3,3)**
    - Restoring with blobs, restoring to 7.1.2, and entering kDFU mode supports all iPhone 4 models
- The downgrades have the option to jailbreak
- Take note that powdersn0w downgrades are not compatible with all models
    - 8GB models may not work with downgrades below iOS 6
    - Newer models may not work with downgrades below iOS 5
    - If your device is not compatible as mentioned above, you will get the error `could not retrieve device serial number`
    - You can use sites like [Reincubate](https://reincubate.com/lookup) to check whether your device is compatible or not
- It is recommended to use an Intel PC/Mac as entering pwnDFU can be a lot more unreliable on devices running AMD CPUs (this includes encountering `Segmentation fault` errors with pwnedDFU)
- You NEED a working Home and Top/Power button to enter proper DFU mode in order to use powdersn0w on iPhone 4. kDFU mode will NOT work!

## macOS
- macOS users have to install bash, libimobiledevice, and libirecovery from [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/). This is optional, but recommended.
  - For Homebrew: `brew install bash libimobiledevice libirecovery`
  - For MacPorts: `sudo port install bash libimobiledevice libirecovery`
- If some tools are not working, you may try to `git clone` the repo: `git clone https://github.com/LukeZGD/Legacy-iOS-Kit.git` then try again from there
  - You may also try this: `cd` to where the files are extracted, then run `xattr -dr com.apple.quarantine bin/macos`
  - If nothing else works, you may have to try disabling Gatekeeper: `sudo spctl --master-disable`

## Linux
- ipwndfu is unfortunately very unreliable on Linux, you may have to try multiple times.
- You may also try in a live USB
- You may have to get a machine running macOS to get your device to enter pwnDFU mode, or **[use iPwnder Lite for iOS](Pwning-Using-Another-iOS-Device)**
- For advanced users: Hackintosh and macOS KVM with USB passthrough should also work if set up properly

## Windows
- **I highly recommend Windows users to use Legacy iOS Kit on Linux or macOS instead.** You may create a Linux live USB, and this can easily be done with tools like [Ventoy](https://www.ventoy.net/).
- **Support for iPhone 4 and A7 devices is limited.** More details below.
- Windows users may encounter errors like `Unable to send APTicket` or `Unable to send iBEC` in the restore process.
  - Run the script again and let the device exit recovery mode when prompted.
  - Verify your iTunes version: Open iTunes -> Help -> About iTunes.
  - **You should have iTunes version 12.6.5 or older.** Downgrade your iTunes version first before attempting any other fixes.
  - To attempt to fix this, [follow steps 1 to 5 here](https://github.com/futurerestore/futurerestore/#unable-to-send-ibec-error--8).
  - After downgrading iTunes and/or attempting the fix, follow the procedure again. This time, it should get past the previous errors mentioned.
  - If the troubleshooting steps still did not work, consider creating a Linux live USB (with persistent storage if applicable).
  - [More troubleshooting steps here](https://ios.cfw.guide/futurerestore-help/)
- If you want to restore your iPhone 4 or A7 device on Windows, you need to first put the device in pwnDFU mode with signature checks disabled. Since entering pwnDFU mode is not supported on Windows, you need to use a Mac/Linux machine or another iOS device to do so. If your device is not in pwnDFU mode, the restore will NOT proceed!
  - Windows users may create a Linux live USB.
  - For entering pwnDFU mode, use ipwndfu, iPwnder32, or [iPwnder Lite](Pwning-Using-Another-iOS-Device)

## A7 devices
- Do not use USB-C to lightning cables as this can prevent a successful restore
- Entering pwnDFU mode can fail a lot on Linux especially for A7 devices.
- Entering pwnDFU mode will likely fail on devices running AMD CPUs.
- If the script cannot find your device in pwnREC mode or gets stuck, you may have to start over by [force restarting](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) and re-entering recovery/DFU mode
- Use an Intel or Apple Silicon PC/Mac as entering pwnDFU (checkm8) may be a lot more unreliable on devices with AMD CPUs
- You may have to get a machine running macOS to get your device to enter pwnDFU mode, or **[use iPwnder Lite for iOS](Pwning-Using-Another-iOS-Device)** 

## 32-bit devices
- To make sure that SSH is successful, try these steps
  - Reinstall OpenSSH/Dropbear, reboot and rejailbreak, then reinstall them again
  - [You can also use kDFUApp to enter kDFU mode](#dfu-advanced-menu-kdfu-mode)
- To devices with baseband, this script will restore your device with the latest baseband
- This script can also be used to just enter kDFU mode for all supported devices
- This script can work on virtual machines, but I will not provide support for them
- If you get stuck in recovery mode after downgrading, or your device is unable to activate, try these steps:
  - Restore back to the latest iOS version
  - [Follow the steps for Clearing NVRAM](#clearing-nvram)
  - If using Windows, use the Linux/macOS versions instead
- There is an option to skip baseband update for downgrading. By default, this is enabled for iPad2,3; [see here](https://twitter.com/_m1sta/status/1451053312476856320). This can be enabled for other devices by modifying `restore.sh` (see the line with `device_disable_bbupdate`, replace iPad2,3 with your device)

## Jailbreak Option for 32-bit devices
- If you cannot open Cydia after restoring with Jailbreak Option enabled, unfortunately I cannot help much. It is something that I cannot figure out and fix, sorry.
    - I have tested the Jailbreak Option successfully on iPad3,3 8.4.1, iPhone4,1 6.1.3 and 8.4.1, and iPhone5,2 8.4.1. Even if I have tested successfully on these, others may have varying results for some reason.
    - You may have to restore back to latest, downgrade again with the Jailbreak Option disabled, then sideload/jailbreak manually.
- If you have problems with Cydia, remove the ultrasn0w repo and close Cydia using the app switcher, then try opening Cydia again
- If you cannot find Cydia in your home screen, try accessing Cydia through Safari with `cydia://` and install "Jailbreak App Icons Fix" package from my Cydia repo: https://lukezgd.github.io/repo/
- p0sixspwn will be used for iOS 6.1.3, and daibutsu for iOS 8.4.1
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
- **JB** - The custom IPSW is created with the jailbreak option enabled
- **P** - powdersn0w is used for this custom IPSW
- **V** - The custom IPSW is created with the verbose option enabled

## DFU Advanced Menu for 32-bit devices
- For this section, A6(X) refers to iPhone 5 and iPad 4 devices, while A5(X) refers to the rest of the supported 32-bit devices.
- Here are the other options for 32-bit devices:
    - A5(X) devices: Place your iOS device in **pwnDFU mode**. You need an Arduino and USB Host Shield to do so. More details below: [DFU Advanced Menu (A5(X) pwnDFU mode with Arduino and USB Host Shield)](#dfu-advanced-menu-a5x-pwndfu-mode-with-arduino-and-usb-host-shield)
    - A6(X) devices: Place your iOS device in **Recovery or DFU mode**. The script will then place the device in pwnDFU mode for you using ipwnder or ipwndfu.
    - You may have to get a machine running macOS to get your device to enter pwnDFU mode, or **[use iPwnder Lite for iOS](Pwning-Using-Another-iOS-Device)** 
    - Place your iOS device in **kDFU mode**. More details below: [DFU Advanced Menu (kDFU mode)](#dfu-advanced-menu-kdfu-mode)
    - After placing the device in the required mode, [proceed to "A6(X) device, not jailbroken"](Restore-32-bit-device)

## DFU Advanced Menu (A5(X) pwnDFU mode with Arduino and USB Host Shield)
- For A5(X) devices, "pwnDFU mode (A5)" option can be used, BUT ONLY IF the device is put in pwnDFU mode beforehand, with [synackuk checkm8-a5](https://github.com/synackuk/checkm8-a5) using an Arduino and USB Host Shield.
- Proceed here for a video tutorial on how to install and use checkm8-a5: https://www.youtube.com/watch?v=efAxIXieCLM
- If entering pwnDFU mode and/or sending pwned iBSS failed, the downgrade/restore will not work, and you need to [force restart](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) to try again.
- When selecting the "pwnDFU mode (A5)" option, iBSS options will be asked. I would recommend for users to either:
    - Run checkm8-a5, send pwned iBSS manually (using ipwndfu or other methods), then select Y for "Pwned iBSS/kDFU mode", or
    - Run checkm8-a5, do not send pwned iBSS, select N for "Pwned iBSS/kDFU mode" for ipwndfu to send pwned iBSS. You need to have python2 installed beforehand, and this does not work on ARM Macs (do the above instead).
        - You may install python2 from pyenv: `pyenv install 2.7.18`. The script will detect this automatically

## DFU Advanced Menu (kDFU mode)
- Select the "kDFU mode" option if your device is already in kDFU mode.
- Example of this is selecting "Put Device in kDFU Mode" from the main menu, or using kDFUApp by tihmstar.
- kDFUApp can be installed from my repo: https://lukezgd.github.io/repo/
- For installation instructions, [follow "All devices, jailbroken on iOS 9 or lower (alternative)"](Restore-32-bit-device)
- Some devices are not supported by kDFUApp. To add support for more devices and iOS versions, make sure to also install "kDFUApp Bundles" from my repo
- kDFUApp works on iOS versions 6.0 to 9.3.6. Other versions are not supported.

## Using manually saved SHSH blobs
- Restoring to other versions with saved SHSH blobs is done with the "Other" downgrade option. This will ask for the IPSW and SHSH files for the version that you want to downgrade to.
- If you want to use other manually saved OTA blobs, create a folder named `saved`, then within it create another folder named `shsh`. You can then put your blob inside that folder.
  - The naming of the blob should be: `(ECID in Decimal)_(ProductType)_(Version)-(BuildVer).shsh(2)`
  - Example with path: `saved/shsh/123456789012_iPad2,1_8.4.1-12H321.shsh`
- The BuildVer for 6.1.3 is `10B329`, 8.4.1 is `12H321`, and 10.3.3 is `14G60`

## Clearing NVRAM
- For 32-bit devices, restore to the latest version first and jailbreak before proceeding.
- For iPhone 4 devices stuck at the boot logo after downgrading, disable the exploit and [restore to iOS 7.1.2](Restore-iPhone-4) with the jailbreak option enabled first before proceeding.
- This can also be done using SSH Ramdisk or Clear NVRAM options in "Other Utilities."
1. [Jailbreak your device](Jailbreaking).
1. Install MTerminal or NewTerm from Cydia/Sileo
1. Run these commands:
    ```
    su
    (enter password, default is 'alpine')
    nvram -c
    sync
    ```
1. Then you may try to downgrade/restore again
