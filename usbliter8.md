`usbliter8` is a bootrom exploit that enables tethered downgrades on supported A12/A13 devices. Legacy iOS Kit supports this functionality through its A12/A13 module. See the [A12/A13 Tethered](A12-A13-Tethered) wiki page for supported devices and iOS versions.

For more information about the exploit and its hardware requirements, visit the [usbliter8 repo](https://github.com/ahmadkamal09999-tech/usbliter8).

### What board should I get?

**Recommended hardware:** [Waveshare RP2350 USB-A](https://www.waveshare.com/wiki/RP2350-USB-A) board and a Lightning-to-USB-A cable.

<img width="340" height="270" alt="Waveshare RP2350 USB-A board" src="https://github.com/user-attachments/assets/74351694-2bdb-479c-9de2-aab8bbccdef1" />

### Flashing

1. Download the UF2 files to be used for flashing here: https://github.com/LukeZGD/Legacy-iOS-Kit-Keys/releases/download/a/usbliter8-v1.0.zip
    - For iPad 9, use this instead: https://github.com/LukeZGD/Legacy-iOS-Kit-Keys/releases/download/a/usbliter8-ipad9.zip
1. While holding down the BOOT button (see the images for its location), connect the RP2350 board to your PC or Mac.

<img width="261" height="287" alt="Entering BOOT mode on the Waveshare board" src="https://github.com/user-attachments/assets/28612c6c-1227-4efb-bc28-202227416253" />

<sub>GIF from Waveshare.</sub>

3. Once the RP2350 drive appears, copy the appropriate UF2 file for your board. For the Waveshare USB-A, use `usbliter8.waveshare_rp2350_usb_a.uf2`.
4. After flashing completes, the onboard LED should blink orange briefly, then turn steady orange, indicating that the board is ready and waiting for a device.

### Pwning

1. Put your A12/A13 device into DFU mode. You can use Legacy iOS Kit's DFU Mode Helper if needed: 
```
./restore.sh --dfuhelper
```
2. Connect the RP2350 board to your PC/Mac or power adapter using a USB-C cable.
1. Connect the **A12/A13 device in DFU mode** to the board's USB-A port.
1. The onboard LED should cycle through different colors during the process. Once it turns steady green, the pwning process is complete.
1. Disconnect your A12/A13 device from the board and connect it directly to your PC or Mac.
1. Run Legacy iOS Kit. The main menu should display `Pwned: usbliter8`.
    - If `Pwned: usbliter8` does not appear or the device is not detected, the pwning process may have failed. Put the device back into DFU mode and try again.