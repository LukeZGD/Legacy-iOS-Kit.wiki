Legacy iOS Kit supports restoring, jailbreaking, and booting SSH ramdisks on the Apple TV 2 and Apple TV 3, along with other device-specific utilities.

Using a genuine Apple Remote is recommended for the jailbreak procedure. While [it is possible to jailbreak the device without one](#jailbreaking-without-a-genuine-apple-remote), this requires an additional step involving a DFU IPSW restore.

For **AppleTV3,1** devices, additional hardware is required to use [checkm8-a5](checkm8-a5).

There are several things you can do with these supported Apple TV devices using Legacy iOS Kit. The following sections cover the available jailbreak methods and other utilities.

Credit goes to NSSpiral for [blackb0x](https://github.com/NSSpiral/blackb0x) and the resources it provides, which are utilized by Legacy iOS Kit.

## Table of Contents

- [Entering DFU mode](#entering-dfu-mode)
- [Jailbreaking with ramdisk](#jailbreaking-with-ramdisk)
- [Verifying the jailbreak](#verifying-the-jailbreak)
- [Connecting to SSH over Wi-Fi](#connecting-to-ssh-over-wi-fi)
- [Jailbreaking with a custom IPSW](#jailbreaking-with-a-custom-ipsw)
- [Jailbreaking without a genuine Apple Remote](#jailbreaking-without-a-genuine-apple-remote)
- [Post-jailbreak setup](#post-jailbreak-setup)
- [Activating Apple TV 2](#activating-apple-tv-2)
- [Entering kDFU mode](#entering-kdfu-mode)
- [Booting an SSH ramdisk](#booting-an-ssh-ramdisk)

## Entering DFU mode

For instructions on how to put your Apple TV into DFU mode, refer to this guide by ElcomSoft: https://blog.elcomsoft.com/2022/10/how-to-put-apple-tv-3-2012-2013-apple-tv-hd-2015-and-apple-tv-4k-2017-into-dfu/

Follow the instructions for the Apple TV 3.

## Jailbreaking with ramdisk

This method uses a ramdisk to jailbreak the device. A genuine Apple Remote is required to enter the necessary recovery mode during the procedure.

The device must be running **12H1006** or **10B809**. You can check by going to Settings -> General -> About.

1. Launch Legacy iOS Kit:
   ```bash
   ./restore.sh
   ```
2. Select **Jailbreak Device** from the main menu.
3. Follow the instructions to enter DFU mode and pwned DFU mode.
4. Wait for Legacy iOS Kit to complete the jailbreak. The device will reboot once the process is finished.
5. Disconnect the USB cable to allow the Apple TV to boot normally.

## Verifying the jailbreak

You can verify whether the device has been successfully jailbroken by attempting to connect to its SSH shell over USB.

1. Connect the Apple TV to your computer using a micro-USB cable.
2. Launch Legacy iOS Kit:
   ```bash
   ./restore.sh
   ```
3. Navigate to **Data Management -> Connect to SSH**.
4. If the device is jailbroken and SSH is accessible, Legacy iOS Kit should proceed to an SSH shell.

**Note for 10B809:** The SSH connection may fail even if the device is already jailbroken. If this happens, reboot the Apple TV by navigating to **Misc Utilities -> Restart Device**, then try connecting to SSH again.

## Connecting to SSH over Wi-Fi

You can also connect to your jailbroken Apple TV over Wi-Fi without keeping it connected to your computer via USB.

Make sure the Apple TV is connected to a Wi-Fi network first. You can find its IP address under **Settings -> General -> About**.

1. Launch Legacy iOS Kit without connecting a device:
   ```bash
   ./restore.sh --no-device
   ```
2. Navigate to **Data Management -> Connect to SSH**.
3. Enter the SSH password and the Apple TV's IP address when prompted.
4. If the device is jailbroken and SSH is accessible over the network, Legacy iOS Kit should proceed to an SSH shell.

## Jailbreaking with a custom IPSW

This method involves creating and restoring a custom IPSW to jailbreak the device.

1. Launch Legacy iOS Kit:
   ```bash
   ./restore.sh
   ```
2. Select **Restore/Downgrade**.
4. Choose the appropriate firmware for your device:
   - **AppleTV2,1:** 6.1.4
   - **AppleTV3,1:** Latest iOS (8.4.4) or 6.1.4
   - **AppleTV3,2:** Latest iOS (8.4.4)
5. Download and select the corresponding IPSW.
6. Select **Start Restore**.
7. Follow the instructions to enter DFU mode and pwned DFU mode.
8. Wait for the restore process to complete.

## Jailbreaking without a genuine Apple Remote

Without a genuine Apple Remote, entering the required DFU mode can be difficult. Legacy iOS Kit provides an alternative by allowing you to restore a DFU IPSW, which forces the device into DFU mode.

Once the device is in DFU mode, you can proceed with the **Jailbreaking with a custom IPSW** method.

1. Launch Legacy iOS Kit:
   ```bash
   ./restore.sh
   ```
2. Select **Restore/Downgrade**.
3. Select **DFU IPSW**.
4. Confirm that you want to restore the DFU IPSW and enter recovery mode.
5. Wait for the restore attempt to finish.

**Note:** The restore process is expected to fail. This is normal. Once the process finishes, the device should be in DFU mode.

To verify this, power cycle the Apple TV, reconnect it to your computer via USB, and launch Legacy iOS Kit.

Once the device is in DFU mode, proceed with the [**Jailbreaking with a custom IPSW**](#jailbreaking-with-a-custom-ipsw) instructions above.

## Post-jailbreak setup

After completing either jailbreak method, the device will be jailbroken with SSH access available. However, additional setup is required to install packages and Kodi.

1. Connect to the device via SSH over USB or Wi-Fi using the instructions above.
2. Once connected to the SSH shell, run:
   ```bash
   /var/atv/setup.sh
   ```
3. Wait for the setup script to finish. Kodi should then be available on the Apple TV home screen.

## Activating Apple TV 2

On-device activation is not working on the Apple TV 2. Instead, you can use Legacy iOS Kit's **Attempt Activation** option from the main menu.

1. Connect the Apple TV 2 to your computer via USB.
2. Launch Legacy iOS Kit:
   ```bash
   ./restore.sh
   ```
3. Select **Attempt Activation** from the main menu.

## Entering kDFU mode

Once the device is jailbroken, you can enter kDFU mode. This is especially useful for users without a genuine Apple Remote, as it allows you to restore a jailbroken IPSW without having to restore a DFU IPSW again.

1. Launch Legacy iOS Kit:
   ```bash
   ./restore.sh
   ```
2. Navigate to **Useful Utilities -> Enter kDFU Mode**.
3. Enter the SSH password when prompted.
4. Disconnect and reconnect the USB cable when instructed.
5. The device should now be in kDFU mode.

While in kDFU mode, you can [restore a jailbroken IPSW](#jailbreaking-with-a-custom-ipsw) or [boot an SSH ramdisk](#booting-an-ssh-ramdisk).

To use these features, launch Legacy iOS Kit with the following argument:

```bash
./restore.sh --pwned-dfu
```

## Booting an SSH ramdisk

You can also use an SSH ramdisk to access the device for other maintenance and troubleshooting purposes.

1. Put the device into DFU, pwned DFU, or kDFU mode.
2. Launch Legacy iOS Kit:
   ```bash
   ./restore.sh
   ```
3. Navigate to **Useful Utilities -> SSH Ramdisk**.
4. Follow the on-screen instructions to boot the ramdisk and connect to the device.
