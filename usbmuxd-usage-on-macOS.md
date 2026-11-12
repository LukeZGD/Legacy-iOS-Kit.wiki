- This section is intended to help resolve device detection issues in Normal or Ramdisk/Restore mode.
    - **For iOS 3.x and newer, usbmuxd should generally not be needed.** If you encounter device detection issues, try rebooting your Mac first before proceeding with the steps below.
    - For iOS 2.x and lower, or if rebooting does not resolve the detection issues, proceed with the steps below.
    - Before proceeding, try restoring without usbmuxd, as this can typically resolve device detection issues without requiring usbmuxd.
- Run the usbmuxd commands in a **separate Terminal window** (right-click the Terminal icon and select New Window).

**Note:** Exiting usbmuxd may cause macOS to have trouble detecting iOS devices over USB. A reboot may be required to restore normal USB detection.

---

1. In the second terminal window, `cd` to the Legacy iOS Kit folder. Example: `cd ~/Documents/Legacy-iOS-Kit`
1. Run the following: `sudo bin/macos/usbmuxd -pf`
1. Keep usbmuxd running, and go back to the first terminal window to run Legacy iOS Kit.

---

### iOS 1.x and 2.x restores on macOS

- When restoring to iOS 2.x or lower on macOS, follow the steps below instead.

1. In the second terminal window, `cd` to the Legacy iOS Kit folder. Do not run usbmuxd yet.
1. In the first terminal window, also `cd` to the Legacy iOS Kit folder and run `./restore.sh`.
1. Go to Restore/Downgrade -> Other (Custom IPSW) and select the IPSW.
1. Follow the instructions for entering DFU/pwned DFU mode.
1. When idevicerestore reaches the `Waiting for device to enter restore mode` stage:
   - Go back to the second terminal window and run `sudo bin/macos/usbmuxd -pf`.
1. The restore should then continue as normal until idevicerestore finishes with `DONE`.