**Data Management** is an option in Legacy iOS Kit where users can do the following:

- Backup: Create a backup of the device using idevicebackup2
- Restore: Restore backups created using idevicebackup2
- Mount Device: Mount the device using sshfs (this gives access to `/var/mobile/Media`)
- Mount Device (Raw File System): Mount the root of the device using sshfs (this gives access to `/`)
- Unmount Device: Unmounts the device if it is currently mounted
- Erase All Content and Settings: Erases all data of the device and resets it to factory settings (iOS 9+ only)

## Notes
- For "Mount Device" options, your device must be jailbroken and have OpenSSH installed
- Limited support for backups. Better use iCloud Backups or something instead
- Backups do not include apps. Only some app data and settings
    - For dumping apps, go to [App Management](App-Management)
- Backups are stored in `saved/backups`
