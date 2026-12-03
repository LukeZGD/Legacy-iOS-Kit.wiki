**Data Management** is an option in Legacy iOS Kit that provides various ways to manage your device's data and filesystem:

- **Connect to SSH:** Connect to the device via SSH.
- **Mount Device:** Mount the device's filesystem using sshfs, providing access to `/var/mobile/Media`.
- **Mount Device (Raw File System):** Mount the device's root filesystem using sshfs, providing access to `/`.
- **Cydia App Install:** Mount the device's AutoInstall directory using sshfs, providing access to `/var/root/Media/Cydia/AutoInstall`.
- **Backup:** Create a device backup using `idevicebackup2`.
- **Restore:** Restore a backup previously created using `idevicebackup2`.
- **Erase All Content and Settings:** Erase all device data and reset the device to factory settings (iOS 9 and later only).

**Note:** The **Connect to SSH** and **Mount Device** options can also be used without a device directly connected to your computer. To do so, run Legacy iOS Kit with the `--no-device` argument and enter your device's IP address when prompted.

## Accessing Data

For accessing data via SSH, note the following:

- Host: `sftp://127.0.0.1` | User: root (or mobile) | Password: your password (default is alpine) | Port: 6414
- If using `--no-device` mode, replace 127.0.0.1 with your device's IP address and change the port to 22.
- Use tools like Filezilla to access the files.

## Notes
- You may need to select Pair Device first to get some options working
- For "Mount Device" and "Connect to SSH" options, your device must be jailbroken and have OpenSSH installed
- You need to run "Connect to SSH" at least once for the "Mount Device" options to work.
- Limited support for backups. Better use iCloud Backups or something instead
- Backups do not include apps. Only some app data and settings
    - For dumping apps, go to [App Management](App-Management)
- Backups are stored in `saved/backups`
- For alternatives on dumping apps, go to: https://www.reddit.com/r/LegacyJailbreak/wiki/guides/crackingapps

## sshfs on macOS
- sshfs is a requirement to use the "Mount Device" options. On macOS, sshfs may not be easily installable due to the FUSE dependency. Here is how to install sshfs on macOS:
- Install the latest release from here: https://github.com/macos-fuse-t/sshfs/releases

### Homebrew
- If you have [Homebrew](https://brew.sh) installed, you can also do these steps instead.
1. Run: `brew tap macos-fuse-t/homebrew-cask`
1. Run: `brew install fuse-t-sshfs`
1. sshfs should now be installed, verify by trying to run `sshfs` command.
