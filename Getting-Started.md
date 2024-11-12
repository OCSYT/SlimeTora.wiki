## Prerequisites

- A PC and VR headset capable of running/streaming SteamVR (Windows/Linux)
  - Optionally, you can instead use OSC in SlimeVR to forward the data to a standalone HMD (e.g. Quest, Pico, etc).
- A supported set of HaritoraX trackers (see [this](https://github.com/OCSYT/SlimeTora/wiki/FAQ#what-devices-are-supported) for the supported models)
- Latest version of [SlimeTora](https://github.com/OCSYT/SlimeTora/releases)
- Latest version of [SlimeVR server](https://docs.slimevr.dev/server/initial-setup.html)
  - **New to SlimeVR and SlimeVR server?** Read the SlimeVR basics wiki page [here](https://github.com/OCSYT/SlimeTora/wiki/SlimeVR).
- Latest version of [HaritoraConfigurator](https://shop.shiftall.net/en-us/products/haritoraconfigurator-global) or [Shiftall VR Manager](https://store.steampowered.com/app/3060770/Shiftall_VR_Manager/)
  - The trackers must be paired/connected via the software at least once (and to make sure connections are working).
  - This isn't necessary for people using Bluetooth on the `HaritoraX Wired` or `HaritoraX Wireless`.
  - (**NOTE**) Since `v1.3.0`, `HaritoraX Wireless` users with the `GX(6/2)` dongles can now pair the trackers in-app, removing the need for the official software.
    - **Treat it as a beta however. If something goes wrong, use the official software.**

## Linux-specific prerequisites

> This only applies to Linux users. If on Windows, skip this section.

Depending on how you are connecting your trackers, you will need to follow these steps to allow SlimeTora (more specifically, the backend `haritorax-interpreter`) to communicate with your trackers:

### Bluetooth Classic (SPP)/COM/Serial port

- Run the following commands in your terminal:
  - `sudo usermod -a -G dialout $USER`
  - `sudo usermod -a -G tty $USER`
  - `sudo usermod -a -G uucp $USER` (for Arch-based distros)
- Restart your computer

### Bluetooth (LE)

> See https://github.com/chrvadala/node-ble/tree/main?tab=readme-ov-file#provide-permissions for more info

- Create a new dbus rule (e.g. `/etc/dbus-1/system.d/node-ble.conf`)
- Insert the following as the contents, changing `%userid%` with your user

```
<!DOCTYPE busconfig PUBLIC "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
  "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
<busconfig>
  <policy user="%userid%">
   <allow own="org.bluez"/>
    <allow send_destination="org.bluez"/>
    <allow send_interface="org.bluez.GattCharacteristic1"/>
    <allow send_interface="org.bluez.GattDescriptor1"/>
    <allow send_interface="org.freedesktop.DBus.ObjectManager"/>
    <allow send_interface="org.freedesktop.DBus.Properties"/>
  </policy>
</busconfig>
```

- Restart your computer

## SlimeTora setup

- Download the latest release of SlimeTora in the [releases](https://github.com/OCSYT/SlimeTora/releases) tab.
- Extract the zip archive into its own folder and run the program (`SlimeTora[.exe]`).
  - On Linux, make sure to mark the binary as executable: `chmod +x ./SlimeTora`
- The "onboarding" screen will appear. Choose how you want to set up SlimeTora, automatic or manual.
  - Automatic setup is recommended and will guide you through the setup process in-app. You may skip the following instructions and focus on the app's instructions instead.
  - If you would like to set it up manually (or automatic setup does not work for whatever reason), read on to `Manual setup`.

### Automatic setup

- Press "Automatic setup" and follow the instructions that follow in the app
  ![Automatic setup explanation in onboarding process](./images/onboarding_automatic_setup.png)

### Manual setup

- Press "Manual setup (skip)" and scroll down to "Program settings":

  - Select the model of HaritoraX trackers you have under "Tracker model" (`HaritoraX Wireless`/`HaritoraX 1.1b/1.1/1.0`).

  ![Tracker model setting](./images/program_settings_tracker_model.png)

  - Select the supported connection mode you want to use to connect to your trackers (`Bluetooth`/`COM / GX(6/2)`).
    - These two modes can also be used at the same time if on `HaritoraX Wireless`.
      ![Connection mode setting](./images/program_settings_connection_mode.png)
  - (`COM`/`HaritoraX 1.1b/1.1/1.0`) Select the COM port your bluetooth adapter has assigned the trackers to.
    - The port for the `HaritoraX 1.1b/1.1/1.0` (wired) trackers can be found in HaritoraConfigurator's "communication settings".
  - (`COM`/`GX(6/2)`/`HaritoraX Wireless`) Select up to 4 COM ports that your trackers are on (3 if only using GX6, 4 if using GX6+GX2).
    - Usually, this is the first four (consecutive) available ports. Some COM ports (e.g. `COM1`) are usually already used by other devices like your motherboard, so the ports are likely `COM2`, `COM3`, `COM4` (and `COM5` for GX2).
    - Check `Device Manager` to see what ports are being used by the trackers as `USB Serial Device`s.
      ![Image of Device Manager under the ports category](https://raw.githubusercontent.com/OCSYT/SlimeTora/main/docs/comports.png)

![COM ports setting](./images/program_settings_com_ports.png)

- Change the program's settings to your liking (see [this](https://github.com/OCSYT/SlimeTora/wiki/Settings) for explanations).
  ![Tracker settings section](./images/tracker_settings_settings.png)
- Continue to [SlimeVR setup](#slimevr-setup).

> It is highly recommended to make sure your trackers are paired/can be connected to HaritoraConfigurator/VR Manager before using the app to make it easier to troubleshoot if you experience issues.

## SlimeVR setup

> On SlimeVR server `v0.13.0`, there is a bug where you may not be able to pass the "IMU calibration" screen. It will be fixed with `v0.13.1`.<br><br> Either skip the setup wizard (and set it up without the wizard) or downgrade to `v0.12.1` (not recommended).

- Install and run [SlimeVR](../server/initial-setup.md) server, turn on your trackers, and press `Start connection` in SlimeTora.

![SlimeVR onboarding process](./images/slimevr_onboarding.png)

- If running SlimeVR server for the first time, go through the initial setup:
  - Accept all popups that mention a "new tracker" was detected at any point during the setup (these are your trackers!)
  - Skip the `Input Wi-Fi credentials` screen by pressing `Skip Wi-Fi settings`.
  - Press `I put stickers and straps!`.
  - Assign the trackers to your body (shake to identify the trackers, or physically double tap them).
  - Perform `Automatic Mounting` to calibrate the mounting positions.
    - Manual mounting seems to be quite finicky and you may need to mess with it to get it right (which is why automatic is recommended)
  - Choose a proportion calibration method (automatic/manual).
- If this isn't your first time (or skipped initial setup):
  - Accept all popups that mention a "new tracker" was detected (these are your trackers!)
  - Assign the trackers to your body (shake to identify the trackers, or physically double tap them) in `Tracker Assignment`.
  - Perform an `Automatic Mounting` calibration or a `mounting reset` (you should be in the ski pose).
- Check out the rest of SlimeVR and its settings, and you're done!

> Note that SlimeVR's resets differ to HaritoraConfigurator's and has three different resets (yaw/full/mounting) which are used for different reasons. **Please** check the [SlimeVR Basics](https://github.com/OCSYT/SlimeTora/wiki/SlimeVR) page in this wiki for more information, specifically the `Resets & calibration` section.

If you experience any issues (e.g. tracking), make sure to check out the [troubleshooting](https://github.com/OCSYT/SlimeTora/wiki/Troubleshooting) wiki page.
