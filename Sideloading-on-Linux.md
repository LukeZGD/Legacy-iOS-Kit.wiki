**Sideloading on Linux** can be a confusing task for new users, especially since the conventional tools like [AltServer](https://twitter.com/altstoreio/status/1521570699361472512#m) and [Sideloadly](https://sideloadly.io/) are not available. 

Because of this, Legacy iOS Kit provides the **Sideload IPA** option on the main menu. This way, users can easily sideload apps to their devices with their Apple IDs. This option is also not limited to Linux users, macOS users can use it too.

This option can especially be useful for sideloading jailbreak apps for iOS 8 and lower where sideloading typically does not work properly. Users may have to revoke existing certificates on their account first using the options provided, but other than that, it should just work.

The Sideload IPA option makes use of Dadoum's [Provision](https://github.com/Dadoum/Provision) and [Sideloader](https://github.com/Dadoum/Sideloader) projects, as well as NyaMisty's [AltServer-Linux](https://github.com/NyaMisty/AltServer-Linux/) as an alternative.

For more details on sideloading jailbreak apps, go to [Jailbreaking#sideload-method](Jailbreaking#sideload-method). If you are already jailbroken, install AppSync Unified and go to [Install IPA AppSync](Install-IPA-AppSync) instead.

## Requirements

- Device must be on iOS 6 or newer
    - Also make sure that your iOS device is connected to the Internet
    - This supports even the newest devices such as the iPhone 17, but if you have a very new device/version, it may be better to use [PlumeImpactor](https://github.com/khcrysalis/PlumeImpactor) instead
- Apple ID
- IPA to sideload to device
    - For jailbreak IPAs, go to [Jailbreaking#sideload-method](Jailbreaking#sideload-method)

## Usage

1. Run Legacy iOS Kit: `./restore.sh`
1. Select "Sideload IPA" option
1. Select an IPA, then select "Install IPA using Sideloader" (or "Install IPA using AltServer")
1. When the "Trust this Computer" pop-up shows on the device, select "Trust."
1. Enter your Apple ID and password. Your Apple ID and password will only be sent to Apple servers.
1. Enter two factor authentication code if required.
1. Done! Your selected IPA should be sideloaded successfully to the device.
    - For iOS 9 and newer, you need to trust the app by going to Settings -> General -> Profiles/Device Management
