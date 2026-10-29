The excerpt below is from [ios.cfw.guide](https://ios.cfw.guide/installing-trollstore/). The chart below is a simplified version of the actual chart in the linked guide.

[TrollStore](https://github.com/opa334/TrollStore) can be installed using Legacy iOS Kit's [SSH Ramdisk](SSH-Ramdisk) option for supported devices, but the below methods are more recommended instead.

---

> [!NOTE]
> TrollStore is **not** a jailbreak.

TrollStore is a utility which is able to permanently sign and install any application with almost any entitlement with the help of a CoreTrust bug. The latest releases of TrollStore (specifically 2.0 and later) work through the use of a CoreTrust bug in which code signatures are not correctly verified under certain circumstances.

Installing TrollStore is a process which varies depending on what device and iOS you are running, as a result, different guides are attached below depending on said combination

> [!NOTE]
> If your device is on iOS 14.0 *beta 1* or earlier, is running iOS 16.7.x (excluding 16.7 RC (20H18)), or is running iOS 17.0.1 or newer, it will **never** be supported by TrollStore.

---

<table>
  <colgroup>
    <col span="1" style="width: 15%;">
    <col span="1" style="width: 15%;">
    <col span="1" style="width: 35%;">
    <col span="1" style="width: 35%;">
  </colgroup>
  <thead>
    <tr>
      <th style="text-align: center; font-weight: bold;">From</th>
      <th style="text-align: center; font-weight: bold;">To</th>
      <th style="text-align: center; font-weight: bold;">arm64 (A8-A11)</th>
      <th style="text-align: center; font-weight: bold;">arm64e (A12-A17/M1-M2)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center; font-weight: bold;" colspan="2">14.0 beta 1 and earlier</td>
      <td style="text-align: center;" colspan="2">Unsupported</td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">14.0 beta 2</td>
      <td style="text-align: center; font-weight: bold;">14.8.1</td>
      <td style="text-align: center;"><a href="https://ios.cfw.guide/installing-trollstore-trollinstallerx">TrollInstallerX</a></td>
      <td style="text-align: center;"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.0</td>
      <td style="text-align: center; font-weight: bold;">15.5 beta 4</td>
      <td style="text-align: center;" colspan="2"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.5</td>
      <td style="text-align: center; font-weight: bold;">15.5</td>
      <td style="text-align: center;"><a href="#trollrestore">TrollRestore</a></td>
      <td style="text-align: center;"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.6 beta 1</td>
      <td style="text-align: center; font-weight: bold;">15.6 beta 3</td>
      <td style="text-align: center;" colspan="2"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.6 beta 4</td>
      <td style="text-align: center; font-weight: bold;">16.7 RC</td>
      <td style="text-align: center;" colspan="2"><a href="#trollrestore">TrollRestore</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">16.7</td>
      <td style="text-align: center; font-weight: bold;">16.7.16</td>
      <td style="text-align: center;" colspan="2">Unsupported</td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">17.0 beta 1</td>
      <td style="text-align: center; font-weight: bold;">17.0</td>
      <td style="text-align: center;" colspan="2"><a href="#trollrestore">TrollRestore</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;" colspan="2">17.0.1 and later</td>
      <td style="text-align: center;" colspan="2">Unsupported</td>
    </tr>
  </tbody>
</table>

### TrollInstallerX

You can sideload [TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX/releases/latest) using Legacy iOS Kit’s "Sideload IPA" option. Alternatively, follow the guide linked above and use tools like [iloader](https://iloader.app/) or [PlumeImpactor](https://github.com/claration/impactor) to sideload.

### TrollRestore

TrollRestore is available directly within Legacy iOS Kit. If your iOS version is supported, the "Install TrollStore" option will appear in the main menu.
