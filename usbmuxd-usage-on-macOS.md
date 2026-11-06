- This section is intended to help resolve device detection issues in Normal or Ramdisk/Restore mode.
    - Proceed up to step 3 only if you are experiencing these detection issues.
    - Before proceeding, try rebooting your Mac and restoring without usbmuxd, as this can typically resolve device detection issues without requiring usbmuxd.
- Run the usbmuxd commands in a **separate Terminal window** (right-click the Terminal icon and select New Window).

**Note:** Exiting usbmuxd may cause macOS to have trouble detecting iOS devices over USB. A reboot may be required to restore normal USB detection.

---

1. In the second terminal window, install `usbmuxd` from MacPorts (it has to be from MacPorts, not Homebrew): `sudo /opt/local/bin/port install usbmuxd`
1. Run the following: `sudo /opt/local/bin/usbmuxd -pf`
1. Keep usbmuxd running, and go back to the first terminal window for running Legacy iOS Kit

---

- If you are going to be restoring to 2.x or lower on macOS, follow all the steps here including steps 4 and 5 below.

4. Go to Restore/Downgrade -> Other (Custom IPSW) and select the 2.x IPSW
5. Follow instructions on entering DFU/pwned DFU mode and let it restore. Done
