# The wiki will be updated for v1.1.0 soon.

## Prerequisites

- A PC and VR headset capable of running/streaming SteamVR (Windows/Linux)
  - Optionally, you can instead use OSC in SlimeVR to forward the data to a standalone HMD like Quest.
- A supported set of HaritoraX trackers (see [this](https://github.com/OCSYT/SlimeTora/wiki/FAQ#what-devices-are-supported))
- Latest version of [SlimeTora](https://github.com/OCSYT/SlimeTora/releases) tab
- Latest version of [SlimeVR server](https://github.com/SlimeVR/SlimeVR-Server/releases)
- Latest version of [HaritoraConfigurator](https://shop.shiftall.net/en-us/products/haritoraconfigurator-global)
  - The trackers must be paired/connected via the software at least once (and to make sure connections are working)

## SlimeTora setup

- Download the latest release of SlimeTora in the [releases](https://github.com/OCSYT/SlimeTora/releases) tab
- Extract the zip into its own folder and run the program (`SlimeTora.exe`)
- Select the connection mode you want to use to connect to your trackers (`Bluetooth`/`GX(6/2)`)
  - These two modes can also be used at the same time!
- (`GX(6/2)` dongles) Select up to 4 COM ports that your trackers are on (3 if only using GX6, 4 if using GX6+GX2)
  - Usually, this is the first four (consecutive) available ports. `COM1`/`COM2` are usually already used by other devices, so the ports are likely `COM3`, `COM4`, `COM5` (and `COM6` for GX2)
  - Check `Device Manager` to see what ports are being used by the trackers as `USB Serial Device`s
    ![Image of Device Manager under the ports category](https://raw.githubusercontent.com/OCSYT/SlimeTora/main/docs/comports.png)
- Change the other global settings to your liking (see [this](https://github.com/OCSYT/SlimeTora/wiki/Settings#global-settings))
- Continue to `SlimeVR setup`

> Your trackers must be paired/connected via the HaritoraConfigurator at least once to work. This is also done to make sure there are no issues with the trackers connecting to the PC in general.

## SlimeVR setup

- Download and install the latest release of [SlimeVR server](https://github.com/SlimeVR/SlimeVR-Server/releases)
- Run the program, turn on your trackers, and press `Start connection` in SlimeTora
- Go through the initial setup:
  - Skip the `Input Wi-Fi credentials` screen by pressing `Skip Wi-Fi settings`
  - Press `I put stickers and straps!`
  - Assign the trackers to your body (shake to identify the trackers)
  - (**IMPORTANT**) Perform `Automatic Mounting` to calibrate the mounting positions
    - Manual mounting does not work well for non-official SlimeVR trackers
  - Choose a proportion calibration method (automatic/manual)
- (**IMPORTANT**) Open SlimeVR Server's settings and **disable knees** under `SteamVR trackers`
    - This fixes weird tracking issues, especially when sitting/laying
- Check out the rest of SlimeVR and its settings, and you're done!

> Note that SlimeVR's resets differ to HaritoraConfigurator's and has three different resets (yaw/full/mounting) which are used for different reasons. Check the [SlimeVR documentation](https://docs.slimevr.dev/index.html) for more information.

If you experience any issues, make sure to check out the [troubleshooting](https://github.com/OCSYT/SlimeTora/wiki/Troubleshooting) wiki page.