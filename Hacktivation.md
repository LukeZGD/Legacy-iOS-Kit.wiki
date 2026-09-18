**Hacktivation** is the process of activating an iPhone without a valid SIM card inserted. This is especially useful for the old iPhones that require a SIM card in order to activate the device.

In Legacy iOS Kit, there are two methods for hacktivation. It is required for the device to be jailbroken and/or restored, depending on the method used.

Support
- Legacy iOS Kit can hacktivate the following devices:
    - iPhone 2G/3G/3GS/4
    - iPad 1
    - iPad 2 (iPad2,2 only)
    - Devices with an IMEI starting with 9900
    - iPod touch 4 (see [issue #756](https://github.com/LukeZGD/Legacy-iOS-Kit/issues/756))
- iOS 3.0 through 7.1.2 are supported.
    - iOS 8 and newer are not supported, and hacktivation options will not be shown.
- For the iPad 1, if you can, instead of hacktivation, remove the cellular card inside the device to turn the iPad into WiFi-only. It should then activate normally

## Custom IPSW Method

This is the method that sn0wbreeze uses when hacktivating devices. 

This method can be used by going to [Restore/Downgrade](Restore-Downgrade), selecting your preferred iOS version, and enable both Jailbreak Option and Hacktivate Option.

This method of hacktivation is only available for iPhone 2G, 3G, and 3GS devices.

## Jailbreak Method

This method requires the device to be jailbroken with OpenSSH installed, or restored with the [Jailbreak Option enabled](Jailbreaking), which automatically installs OpenSSH.

This hacktivation method is available for all supported devices.

1. If the device is not yet jailbroken, start by jailbreaking it using the **Jailbreak Device** option from the main menu.
1. Once the jailbreak is complete and the device reboots back to normal mode, go to **Useful Utilities -> Hacktivate Device.**
