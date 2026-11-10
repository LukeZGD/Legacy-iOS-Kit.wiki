- This section is intended to help resolve device detection issues in Normal or Ramdisk/Restore mode.
    - Proceed up to step 3 only if you are experiencing these detection issues.
    - Before proceeding, try rebooting your Mac and restoring without usbmuxd, as this can typically resolve device detection issues without requiring usbmuxd.
- Run the usbmuxd commands in a **separate Terminal window** (right-click the Terminal icon and select New Window).

**Note:** Exiting usbmuxd may cause macOS to have trouble detecting iOS devices over USB. A reboot may be required to restore normal USB detection.

---

1. In the second terminal window, `cd` to the Legacy iOS Kit folder. Example: `cd ~/Documents/Legacy-iOS-Kit`
1. Run the following: `sudo bin/macos/usbmuxd -pf`
1. Keep usbmuxd running, and go back to the first terminal window for running Legacy iOS Kit

---

- This section is intended to help resolve device detection issues in Normal or Ramdisk/Restore mode.
    - Proceed up to step 3 only if you are experiencing these detection issues.
    - Before proceeding, try rebooting your Mac and restoring without usbmuxd, as this can typically resolve device detection issues without requiring usbmuxd.
- Run the usbmuxd commands in a **separate Terminal window** (right-click the Terminal icon and select New Window).

**Note:** Exiting usbmuxd may cause macOS to have trouble detecting iOS devices over USB. A reboot may be required to restore normal USB detection.

---

1. In the second terminal window, `cd` to the Legacy iOS Kit folder. Example: `cd ~/Documents/Legacy-iOS-Kit`
1. Run the following: `sudo bin/macos/usbmuxd -pf`
1. Keep usbmuxd running, and go back to the first terminal window for running Legacy iOS Kit
1. In the first terminal window, run the command `export USBMUXD_SOCKET_ADDRESS=127.0.0.1:27016` before running `restore.sh`

---

- If you are going to be restoring to 2.x or lower on macOS, follow the steps below instead.

1. In the second terminal window, `cd` to the Legacy iOS Kit folder. Do not run usbmuxd yet.
1. In the first terminal window, also `cd` to the Legacy iOS Kit folder and run Legacy iOS Kit with `./restore.sh`
1. Go to Restore/Downgrade -> Other (Custom IPSW) and select the IPSW
1. Follow instructions on entering DFU/pwned DFU mode
1. When idevicerestore gets to the `Waiting for device to enter restore mode` stage, go back to the second terminal window and run `sudo bin/macos/usbmuxd -pf`
1. The restore in the idevicerestore should then continue as normal until it finishes with `Done`
