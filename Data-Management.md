**Data Management** is an option in Legacy iOS Kit where users can do the following:

- Backup: Create a backup of the device using idevicebackup2
- Restore: Restore backups created using idevicebackup2
- Mount Device: Mount the device using ifuse (this gives access to `/var/mobile/Media`)
- Mount Device (Raw File System): Mount the root of the device using ifuse (this gives access to `/`)
- Unmount Device: Unmounts the device if it is currently mounted
- Erase All Content and Settings: Erases all data of the device and resets it to factory settings (iOS 9+ only)

### Notes
- For "Raw File System" your device must be jailbroken and have AFC2
    - For most jailbreaks, install "Apple File Conduit 2" in Cydia/Zebra/Sileo
- Limited support for backups. Better use iCloud Backups instead
- Backups do not include apps. Only some app data and settings
    - For dumping apps, go to: https://www.reddit.com/r/LegacyJailbreak/wiki/guides/crackingapps
- Backups are stored in `saved/backups`