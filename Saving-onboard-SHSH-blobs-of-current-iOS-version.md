- Legacy iOS Kit can also be used to save on-board SHSH blobs of 32-bit and 64-bit iOS devices.
- The steps below are for 32-bit devices only. For 64-bit devices, go to [SSH-Ramdisk](SSH-Ramdisk) instead.
- There is also another option to dump onboard blobs for 64-bit devices in Normal mode. It requires jailbreaking and installing OpenSSH, and also follows the steps below.

1. Prepare your iOS device by following the steps in the [Restore to 32-bit device](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Restore-32-bit-device) page.
    - For not jailbroken methods, you may also go to the [DFU Advanced Menu](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/Troubleshooting#dfu-advanced-menu-for-32-bit-devices) section of Troubleshooting
1. Start the script and select Save SHSH Blobs -> Onboard Blobs
1. [Download](https://ipsw.me/) and select the IPSW of your current iOS version (32-bit devices only)
1. Follow the given instructions. If the process is successful, valid SHSH blobs of your current iOS version will be saved.

- If blob dumping fails for some reason, try using another USB port/cable/hub.
