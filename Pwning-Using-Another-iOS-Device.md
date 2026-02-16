- You can use another iOS device that is jailbroken to put your target device in pwned DFU mode.
- This can be very useful if you do not have a Mac but have a spare iOS device on hand.
- This method can be used for 3GS, touch 3, A4, A6(X), and 64-bit (A7-A11) target devices.

![20240505_2200367](https://github.com/LukeZGD/Legacy-iOS-Kit/assets/26163116/dfe7c8cf-197f-4edc-b0a4-7113c1d49160)

- In the picture, the iPhone 7 on the right is the **host device** where iPwnder Lite is installed and USB lightning to camera adapter is plugged in. It is jailbroken with Dopamine.
- The iPhone 5S on the left is the **target device** I will be pwning with checkm8, plugged into the iPhone 7 via the USB adapter with a lightning to USB-A cable. I have also placed it in **DFU mode**.

---

1. On your host device, install iPwnder Lite, and follow the setup in the picture above
    - Get iPwnder Lite from my repo: https://lukezgd.github.io/repo
    - For pwning 64-bit (A7-A11) target devices, get gaster instead
1. Install and open NewTerm or MTerminal on the host device
1. Run this command: `ipwnder`
    - For pwning 64-bit (A7-A11) target devices, run this command: `gaster pwn`
1. If successful, this will put the target device in pwned DFU mode
1. Once the target device is now in pwned DFU mode, plug it back to the PC/Mac and proceed with Legacy iOS Kit usage

## Notes

- iPwnder Lite and gaster should work on all jailbreaks for iOS 9 and newer.
- For iOS 15 and newer, the tools have been tested successfully on palera1n and Dopamine.
- If your host device has a USB-C port (eg. newer iPads), use a USB-A to USB-C adapter instead of a USB-A to lightning adapter.
- Do not use lightning to USB-C cables, they will not work. Only use lightning to USB A cables.
