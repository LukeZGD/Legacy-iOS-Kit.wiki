**Jailbreaking** refers to the process of removing restrictions of your iOS device, gaining access to many features that are only available when your device is considered "jailbroken," including [Cydia](https://www.theapplewiki.com/wiki/Cydia.app) and jailbreak tweaks.

For more details about jailbreaking and its types, go to [the Apple Wiki page](https://theapplewiki.com/wiki/Jailbreak).

Legacy iOS Kit can jailbreak all 32-bit iOS devices on versions 3.1.3 to 9.3.4 with some exceptions. For more details on supported versions, select the method below.

There are three methods of jailbreaking the device with Legacy iOS Kit considered:

## Ramdisk Method

This is the method that redsn0w uses when jailbreaking devices. This does not clear data from the device, but backing up is still recommended.

For A5 devices, this method requires the usage of checkm8-a5, which needs an Arduino+USB Host Shield or Raspberry Pi Pico. It is recommended to go for other methods instead as much as possible.

In Legacy iOS Kit, this can be done using the ["Jailbreak Device" option](Jailbreaking-with-Legacy-iOS-Kit) in the main menu. This method is for 32-bit devices only, except for the S5L8900 devices (iPhone 2G, 3G, touch 1) where only the Custom IPSW Method below is supported.

## Custom IPSW Method

This is the method that sn0wbreeze uses when jailbreaking devices. This wipes all of the data from the device to flash the IPSW.

In Legacy iOS Kit, this can be done using the ["Restore/Downgrade" option](Restore-Downgrade) in the main menu, and enabling the Jailbreak Option. This method is for 32-bit devices only.

## Sideload Method

This method involves sideloading the jailbreak app into the device with an Apple ID, and using that app to jailbreak the device.

In Legacy iOS Kit, sideloading can be done on iOS 9 and newer devices using the ["Sideload IPA" option](Sideloading-on-Linux) in the main menu for Linux, or using tools like Sideloadly. This method is for both 32-bit and 64-bit devices.

- Download the jailbreak tool IPA from the table below, then sideload it to your device using [AltServer (direct IPA sideloading)](https://twitter.com/altstoreio/status/1521570699361472512#m) or [Sideloadly](https://sideloadly.io/) for Windows and macOS.
- Linux users can use Legacy iOS Kit to sideload instead since AltServer and Sideloadly are only for Windows and macOS.
- [Fixing issues with using Sideloadly on iOS 8, and other tips for sideloading/installing IPA files](https://www.reddit.com/r/LegacyJailbreak/comments/1bfw5ej/tutorial_fixing_issues_with_using_sideloadly_on/)
- If any of the websites go offline and you cannot obtain the IPA, check out [r/LegacyJailbreak Archives](https://mega.nz/folder/k4FAXCIB#Fk7pxs6ikYzL3YBvAGX5ig)
- You may also use [jailbreaks.app Legacy](https://jailbreaks.app/legacy.html), but this will only work if the jailbreak for your device's iOS version is signed.

---

<table>
    <thead>
        <tr>
            <th>Device</th>
            <th>Current Version</th>
            <th>Jailbreaks</th>
        </tr>
    </thead>
    <tbody>
        <tr><td rowspan=3>A5(X) devices</td></tr>
        <tr>
            <td>iOS 8.0 to 8.2</td>
            <td><a href="https://github.com/LukeZGD/ohd">Patched HomeDepot</a></td>
        </tr>
        <tr>
            <td>iOS 8.3 to 8.4.1</td>
            <td><a href="https://github.com/LukeZGD/ohd">Patched HomeDepot</a> + <a href="https://github.com/LukeZGD/daibutsu-migrator">daibutsu migrator</a></td>
        </tr>
        <tr><td rowspan=3>A6(X) devices</td></tr>
        <tr>
            <td>iOS 8.0 to 8.4</td>
            <td><a href="https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Jailbreaking-with-Legacy-iOS-Kit">Legacy iOS Kit (daibutsu)</a>**</td>
        </tr>
        <tr>
            <td>iOS 8.4.1</td>
            <td><a href="https://etasonjb.tihmstar.net/">EtasonJB</a> + <a href="https://github.com/LukeZGD/daibutsu-migrator">daibutsu migrator</a></td>
        </tr>
        <tr><td rowspan=5>32-bit devices</td></tr>
        <tr>
            <td>iOS 9.1 to 9.3.4</td>
            <td><a href="http://jailbreak.me/">JailbreakMe 4.0</a>* + <a href="https://ios.cfw.guide/installing-homedepot/#untethering">UntetherHomeDepot</a></td>
        </tr>
        <tr>
            <td>iOS 9.3.5 to 9.3.6</td>
            <td><a href="https://kok3shidoll.web.app/kok3shi9_old.html">kok3shi9</a></td>
        </tr>
        <tr>
            <td>iOS 10.0 to 10.3.4</td>
            <td><a href="https://github.com/staturnzz/socket">socket</a></td>
        </tr>
        <tr>
            <td>iOS 10.3 to 10.3.4</td>
            <td><a href="https://kok3shidoll.github.io/download/kokeshi/kokeshiX_v1.0_alpha_2.ipa">kok3shiX</a> (<a href="https://web.archive.org/web/20221104104113/https://dora2ios.github.io/download/kokeshi/kokeshiX_v1.0_alpha_2.ipa">alt link</a>)</td>
        </tr>
    </tbody>
</table>

- \* Sideloading is not needed for this jailbreak. Just open the website on your iOS device using Safari.
    - For UntetherHomeDepot, install it from my repo using Cydia: https://lukezgd.github.io/repo
- \*\* Sideloading is not used for this jailbreak. You need to connect your iOS device and run the jailbreak on your PC/Mac. 
    - For Legacy iOS Kit, this only needs to be done once for the initial jailbreak process.

---

<table>
    <thead>
        <tr>
            <th>Device</th>
            <th>Current Version</th>
            <th>Jailbreaks</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>32-bit devices</td>
            <td rowspan=2>iOS 10.3.4</td>
        </tr>
        <tr>
            <td><a href="https://github.com/LukeZGD/p0insettia-plus">p0insettia plus</a>**</td>
        </tr>
        <tr>
            <td rowspan=15>64-bit devices (arm64)</td>
        </tr>
        <tr>
            <td>iOS 8.0 to 8.4.1</td>
            <td><a href="https://github.com/TheRealClarity/wtfis">wtfis</a></td></tr>
        <tr>
            <td rowspan=2>iOS 9.0 to 9.1</td>
        </tr>
        <tr><td><a href="https://ios.cfw.guide/installing-pangu9/">Pangu9</a> (works on macOS only)</td></tr>
        <tr>
            <td>iOS 9.2 to 9.3.5</td>
            <td><a href="https://kok3shidoll.web.app/kok3shi9.html">kok3shi9</a></td>
        </tr>
        <tr>
            <td rowspan=2>iOS 10.0 to 10.3.3</td>
            <td><a href="https://lukezgd.github.io/tns-sockport/">TNS Sockport</a>*</td>
        </tr>
        <tr><td><a href="https://github.com/LukeZGD/MeridianFix">MeridianFix</a>*</td></tr>
        <tr>
            <td>iOS 11.0 to 11.4.1</td>
            <td><a href="https://coolstar.org/electra/">Electra</a></td>
        </tr>
        <tr>
            <td>iOS 12.0 to 12.5.7</td>
            <td><a href="https://chimera.coolstar.org/">Chimera</a> + <a href="https://github.com/staturnzz/chimera_patch">chimera_patch</a></td>
        </tr>
        <tr>
            <td>iOS 13.0 to 13.7</td>
            <td><a href="https://theodyssey.dev/">Odyssey</a></td>
        </tr>
        <tr>
            <td>iOS 14.0 to 14.8.1</td>
            <td><a href="https://taurine.app/">Taurine</a></td>
        </tr>
        <tr>
            <td>iOS 15.0 to 16.6.1</td>
            <td><a href="https://ellekit.space/dopamine/">Dopamine</a></td>
        </tr>
        <tr>
            <td>iOS 11.0 to 14.8.1</td>
            <td><a href="https://ios.cfw.guide/installing-unc0ver/">unc0ver</a></td>
        </tr>
        <tr>
            <td>iOS 12.0 to 14.8.1</td>
            <td><a href="https://ios.cfw.guide/installing-odysseyra1n/">odysseyra1n</a>**</td>
        </tr>
        <tr>
            <td>iOS 15.0 to 16.7.x</td>
            <td><a href="https://github.com/palera1n/palera1n/">palera1n</a>**</td>
        </tr>
    </tbody>
</table>

- \*\* Sideloading is not used for this jailbreak. You need to connect your iOS device and run the jailbreak on your PC/Mac. 
    - Windows users may use [odysseyn1x](https://ios.cfw.guide/using-odysseyn1x) to jailbreak with checkra1n/odysseyra1n, or [palen1x](https://ios.cfw.guide/using-palen1x) to jailbreak with palera1n.
    - This needs to be done every time the device is powered off or rebooted to get back to a jailbroken state
    - See The iPhone Wiki's [Jailbreak](https://theapplewiki.com/wiki/Jailbreak) page for more info about "semi-tethered" and other types of jailbreaks