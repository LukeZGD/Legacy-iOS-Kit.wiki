- Using the Windows version of iOS-OTA-Downgrader is not recommended. Please use it on Linux or macOS instead.
- Windows users may create a Linux live USB, and this can easily be done with tools like [Ventoy](https://www.ventoy.net/).

## Section 1 - Set up iOS-OTA-Downgrader

1. Install [iTunes 12.6.5](https://secure-appldnld.apple.com/itunes12/091-87819-20180912-69177170-B085-11E8-B6AB-C1D03409AD2A6/iTunes64Setup.exe) or older.
    - Make sure to not install the Microsoft Store version of iTunes.
    - You may also use [iTunes 12.4.3 for older video cards](https://secure-appldnld.apple.com/itunes12/031-69284-20160802-7E7B2D20-552B-11E6-B2B9-696CECD541CE/iTunes64Setup.exe) instead
    - Make sure to install iTunes in the default location in the C: drive.
1. Install [MSYS2](https://www.msys2.org/#installation), follow steps 1 to 4 only. In step 4, untick "Run MSYS2 64-bit now" before clicking Finish.
    - Make sure to install MSYS2 in the default location in the C: drive.
1. [Download iOS-OTA-Downgrader here](https://github.com/LukeZGD/iOS-OTA-Downgrader/releases/tag/latest) and extract the zip archive.
    - You may also clone the repo: `git clone --depth 1 https://github.com/LukeZGD/iOS-OTA-Downgrader.git`
1. Start the script: Run `restore.cmd`.
    - It may only show up as `restore`. If this is the case, run the one with the gears icon. I recommend to [make Windows show file extensions](https://www.howtogeek.com/205086/beginner-how-to-make-windows-show-file-extensions/) to avoid confusion.
1. On its first run, it will download and install dependencies. This will take some time depending on your Internet connection. When it's done, proceed to the next section.

## Section 2 - Set up iOS device

1. [Jailbreak your device.](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Jailbreaking)
1. Open Cydia, and wait for sources to refresh.
    - If this takes too long, remove the ultrasn0w repo, force close Cydia, then open Cydia again.
1. When it asks to upgrade, do not upgrade anything.
1. Search for OpenSSH, tap and install it.

## Section 2.1 - Set up iOS device, Part 2
- If you have an **iPhone 5 or an iPad 4 on iOS 10**, do the additional steps below. Otherwise, proceed to the next section.
- This section can also be applied for **installing kDFUApp** for iOS 9 and lower.
<details><summary>Section 2.1 - Adding LukeZGD Repo, and installing Dropbear/kDFUApp</summary>
<ol>
<li>Restart your device, re-jailbreak, and open Cydia.
<ul>
<li>If you are using <b>kok3shiX</b>, make sure to turn on <b>"use legacy patches"</b> when re-jailbreaking.</li>
<li>If you are using <b>socket</b>, you might need to re-jailbreak with kok3shiX or h3lix.</li>
<ul>
<li>The 3 jailbreaks are intercompatible. Just reboot and sideload the ipa for re-jailbreaking.</li>
<li>The steps below can also be done in Zebra.</li>
</ul>
</ul></li>
<li>When it asks to upgrade, tap Upgrade Essential. If Cydia crashes, open Cydia again.
<ul>
<li>For Zebra, go to Packages and tap Upgrade All at the top right.</li>
</ul></li>
<li>Add this repository: https://lukezgd.github.io/repo/
<ul>
<li>For Cydia, go to Sources, tap Edit at the top right, then tap Add at the top left.</li>
<li>For Zebra, go to Sources, tap the + icon at the top left.</li>
</ul></li>
<li>After the repo is added, search for Dropbear (or kDFUApp), tap and install it. When it's done, proceed to the next section.
<ul>
<li>If you have installed kDFUApp, make sure to also install kDFUApp Bundles for device support.</li>
<ul></li>
</ol>
</details>

## Section 3 - Downgrading the device

1. Connect your iOS device to your PC/Mac. Make sure to tap "Trust" in the Trust this Computer prompt.
1. Start the script by running `restore.cmd` (same procedure in Section 1)
1. When the main menu shows up, type '1' and press Enter/Return to select Downgrade Device.
1. When prompted, select your options and follow the given instructions to put the device to kDFU mode.
    - If the connection fails, reboot and repeat Section 2 (and 2.1 for iOS 10) before trying again.
1. After the restore process, your device will be successfully downgraded/restored to your selected target version.
- If you are having trouble placing the device in kDFU mode via SSH, [proceed here for alternatives](https://github.com/LukeZGD/iOS-OTA-Downgrader/wiki/Troubleshooting#dfu-advanced-menu-for-32-bit-devices).
