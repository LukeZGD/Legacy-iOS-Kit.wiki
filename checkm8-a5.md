- The main recommendation for A5(X) devices is to just use **Jailbroken/kDFU mode** as much as possible. For the procedures that need pwned DFU mode (like tethered downgrade/boot), continue reading this section.
- For A5(X) devices, additional hardware is required to enter pwned DFU mode.

There are 3 methods of using checkm8-a5: with a [Raspberry Pi Pico and adapter](#raspberry-pi-pico), a [Wii (a5mate)](#wii), or an [Arduino and USB Host Shield](#arduino-and-usb-host-shield).

## Note about A5(X) types

There are multiple revisions of the A5(X) SOC, and knowing which one your devices have is essential for successful pwning.

- 8940 = iPhone 4S, iPad 2 (except iPad2,4)
- 8942 = iPad 2 Rev A (iPad2,4), iPad mini 1, iPod touch 5th gen, Apple TV 3 (AppleTV3,1)
- 8945 = iPad 3
- Note: For iPad 2 Wi-Fi models, there are 2 types: 
    - EMC 2415 (iPad2,1, this is 8940)
    - EMC 2560 (iPad2,4, this is 8942)
    - You can which one is yours at the back of your iPad, or by running Legacy iOS Kit.
    - Both are A1395, so the only way to differentiate them is the model (iPad2,x) and EMC.

## Raspberry Pi Pico

- checkm8-a5 for the Raspberry Pi Pico is the recommended and reliable option.
- The source of the UF2 files are from here: https://www.reddit.com/r/LegacyJailbreak/comments/1djuprf/working_checkm8a5_on_the_raspberry_pi_pico/

### What board should I get?

TL;DR: Get a Raspberry Pi Pico or Pico H-compatible board with an **RP2040, micro-USB, and no Wi-Fi**.

- Raspberry Pi Pico or Pico H clones will work. They do not need to be original boards, as long as they use the RP2040.
- Raspberry Pi Pico W (Wi-Fi) boards will work, but the onboard LED will not function as an indicator.
- Raspberry Pi Pico 2 / Pico 2 W (RP2350) boards will NOT work. These devices will not accept the checkm8-a5 UF2 files.
- Pico boards with USB-C may work, but you will need to power the board [through the VSYS pin](https://www.penguintutor.com/electronics/pico-power).
    - If you are unfamiliar with this, it is recommended to use a micro-USB Pico instead. 
    - USB-C Pico boards are not covered in this guide.

### Flashing

1. Download the UF2 files to be used for flashing here: https://github.com/LukeZGD/Legacy-iOS-Kit-Keys/releases/download/a/checkm8-pico.zip
1. While holding down the BOOTSEL button, connect the Pi Pico to your PC/Mac.

<img width="261" height="287" alt="gif from WaveShare" src="https://github.com/user-attachments/assets/28612c6c-1227-4efb-bc28-202227416253" />

<sub>GIF from Waveshare.</sub>

3. In the RPI-RP2 drive, place the correct UF2 file (8940, 8942, or 8945) for your A5(X) device.
4. The onboard LED on the Pico should start blinking in 1 second intervals. This means flashing is successful and the Pico is waiting for a device.

### Pwning

1. You will need a "Micro USB 2 in 1 OTG Y cable", one that has the following ports:
    - USB-A port: The A5(X) device will be connected here with the 30-pin/lightning/micro-USB cable.
    - Male Micro-USB plug: This will be connected to the Pi Pico.
    - Female Micro-USB port: This will be connected to your PC/Mac or power adapter.

<img width="295" height="193" alt="Micro USB 2 in 1 OTG Y cable" src="https://github.com/user-attachments/assets/95203a20-fd49-4cb7-a0d8-61f1b8ad992d" />

2. Connect the adapter to the Pi Pico (Male Micro-USB) and power (Female Micro-USB). Then, plug the **A5(X) device in DFU mode** (USB-A port).
2. The onboard LED on the Pico should start flashing rapidly. When it changes to a quick blink every half second, that means the pwning is done.
    - On Pico W boards, the LED cannot be used as an indicator. Instead, wait about 15 seconds.
    - If you do not see rapid flashing or the LED is blinking twice repeatedly, the pwning has failed, re-enter DFU mode to try again.
2. Unplug your A5(X) device from the Pico and plug into your PC/Mac.
2. Run Legacy iOS Kit. You should see `Pwned: checkm8` in the main menu.
    - If you do not see `Pwned: checkm8` or the device is not detected at all, the pwning has failed, re-enter DFU mode to try again.

### Demonstration

https://github.com/user-attachments/assets/2857c614-8a1a-49d9-b493-afb6a82bc7ff

The video above shows the different Pi Pico onboard LED patterns during the process:

- The iPhone 4S is first connected in Recovery Mode. The Pico blinks twice repeatedly, which means it detects a device, but the device is not in DFU mode.
- While no usable DFU device is detected, the Pico blinks on and off once per second, which means it is waiting for a device.
- After the device is placed into DFU mode, the Pico starts flashing rapidly, indicating that the pwning process is in progress.
- When the LED changes to a quick blink every half second, the pwning process is complete.
- At that point, the device can be disconnected from the adapter and reconnected to the PC or Mac.

## Notes

- If entering pwnDFU mode and/or sending pwned iBSS failed, the downgrade/restore will not work, and you need to [force restart](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) and try pwning again.
- Also make sure that you have not sent a pwned iBSS yet if you will be tether booting iOS 4 on iPad 2.

## Wii

You can also use checkm8-a5 on the Wii [using a5mate](https://github.com/Olsro/a5mate). See the README in the linked repo for usage and details.

## Arduino and USB Host Shield

<details>
<summary>Not recommended: Arduino and USB Host Shield</summary>

This is a less recommended, but more widely known, alternative using `checkm8-a5`.

- Use [my fork of checkm8-a5](https://github.com/LukeZGD/checkm8-a5) with an Arduino and USB Host Shield.
- **Arduino clones:** Clones with an ATmega chip may work fine (sometimes listed as "DIP"). Avoid CH340 "SMD" clones, as they are highly unreliable with `checkm8-a5`.
- **Video tutorial:** [Installing and using checkm8-a5](https://www.youtube.com/watch?v=efAxIXieCLM). Stop at around 7:12; the remaining steps are no longer necessary.
- **Written tutorial:** [ios.cfw.guide](https://ios.cfw.guide/using-checkm8-a5)

</details>
