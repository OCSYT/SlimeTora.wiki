# Troubleshooting

## Discord servers (for support)

- [JovannMC's Community](https://discord.gg/XdfnKD9QVM) (main support server)
- [Shiftall official](https://discord.gg/U365QSBxUm)
- [SlimeVR](https://discord.gg/slimevr)

## General checklist

- Have you tried restarting SlimeTora and/or SlimeVR server?
- Are you on the latest version of SlimeTora or SlimeVR server?
- Are you using a supported set of HaritoraX trackers? (see [this](https://github.com/OCSYT/SlimeTora/wiki/FAQ) for the supported models)
- Has the SlimeVR add-on for SteamVR been installed/enabled correctly (SteamVR settings > Manage Add-ons)?
- Did you install SlimeVR server while SteamVR is closed/outside of VR?
- Is HaritoraConfigurator/VR Manager closed?
- Do the trackers connect successfully to HaritoraConfigurator/VR Manager?
- (Bluetooth) Is your Bluetooth adapter on and supported?
  - Not all Bluetooth adapters can support the trackers due to missing features/being unable to handle six trackers (for HaritoraX Wireless)
  - Generally, Bluetooth `4.2`/`5.0` and above adapters should work with both models of trackers.
  - Some known working Bluetooth adapters include: `TP-Link UB500`, `TP-Link UB5A`, `ASUS USB-BT400`, `Plugable USB-BT4LE`, and `Intel AX201` (built-in)
    - Source: [HaritoraX Wireless online manual](https://docs.google.com/document/d/1PUNbojdDjchC4zC4RdDscfgMYAm3SFF4gDJjK28cE1c/edit#bookmark=id.1qo806pr5y50)
- (Bluetooth, HaritoraX Wireless/2) Are your trackers **not** paired to your PC?
- (COM/Serial, HaritoraX Wired) Are your trackers paired via Bluetooth to your PC?
- (HaritoraX Wired) Are your trackers **not** set to Bluetooth (Low Energy) mode?
- (Bluetooth) Have you tried using 50 FPS mode?
- (GX6/2) Is the dongle properly connected?
- (GX6/2) Are the 2.4GHz channels that the dongle are listening on unique and/or not congested?
  - The channels being used by the dongle can be found in HaritoraConfigurator's "Communication Settings" tab at the bottom.
    ![GX6 and GX2 channels on HaritoraConfigurator](./images/haritoraconfigurator_gx_channels.png)
- Have you done `Automatic mounting calibration` instead of manual in SlimeVR server?
  - You may need to do it multiple times if the first doesn't detect the mounting position correctly.
  - If nothing else, you can always use the manual calibration but may be quite finicky.
- Are your trackers on the correct connection mode?
  - On `HaritoraX Wireless/2`, it can be in either `Bluetooth (LE)` or `GX(6/2)` dongle mode. Make sure the trackers are in the correct connection mode, referring to the dongle manual [here](https://manual.shiftall.net/en/haritorax-w-dongle).
  - With the `HaritoraX Wired`, the trackers can be in `Bluetooth (Classic)` (aka "Bluetooth SPP") or `Bluetooth (LE)`. Make sure you are not using `Bluetooth (LE)` (aka "Bluetooth Low Energy") in HaritoraConfigurator, which is used for mobile versions of HaritoraConfigurator.

> Check out Shiftall's FAQ for some more info, specifically for the trackers, [here](https://docs.google.com/document/d/1PUNbojdDjchC4zC4RdDscfgMYAm3SFF4gDJjK28cE1c/edit#heading=h.haapch).

## I cannot launch SlimeTora on Linux since v1.5.0!

Due to an upstream issue caused by [Electron v36](https://github.com/electron/electron/issues/46538), SlimeTora may not launch correctly on **Linux**. Running SlimeTora in the terminal results in exiting with the error `GTK 2/3 symbols detected. Using GTK2/3 and GTK 4 in the same process is not supported`.

Launch SlimeTora with the command line option `--gtk-version=3` to resolve this.

## I'm stuck on "searching" forever!

If on the `HaritoraX Wired`, or the `HaritoraX Wireless/2` with any of the `GX(6/2)` dongles, make sure the correct serial ports have been selected (refer to [this](https://github.com/OCSYT/SlimeTora/wiki/Getting-Started)). Also, the official software should be closed; both SlimeTora and the official software (HaritoraConfigurator/VR Manager) should not be open at the same time as more than one app cannot communicate with a serial port at a time.

**(v1.3.1 and below)** If you are using the `HaritoraX Wireless` with any of the `GX(6/2)` dongles and you don't have all your trackers connected, you may experience a ~5 second delay before the program actually finds your trackers (instead of being instant) from `v1.2.0` and upwards. This is due to backend changes with `haritorax-interpreter`, it should eventually connect to your trackers however it may or may not be buggy. It is highly recommended you turn on all your trackers before starting a connection - this logic will be redone at some point to prevent this.

**(v1.4.0 and above)** The logic for finding trackers with `HaritoraX Wireless` and the `GX(6/2)` dongles was redone and you shouldn't experience a delay anymore. If you still have issues, something is preventing the trackers from being discovered. Read on!

> For more troubleshooting measures, refer to the instructions right below this troubleshooting question (`Some of my trackers aren't connecting to SlimeTora!`).

## Some of my trackers aren't connecting to SlimeTora!

The most common fix for this is to open the `HaritoraConfigurator`/`VR Manager` software and make sure they are paired/can connect to the trackers before connecting via SlimeTora again. This is the most likely fix for you (other than the general checklist). Also within the app, make sure the COM communication channels are unique and none are the same.

(**v1.3.0 & above**) If you are using the `HaritoraX Wireless` with the `GX(6/2)` dongles, you can instead use the "Manage GX(6/2) pairing" window to re-pair your trackers within the app, without `HaritoraConfigurator`/`VR Manager`. For whatever reason, the trackers seem to unpair from the dongle(s) every once in a while. Also make sure each COM port has a unique channel - none should be the same.

(**v1.2.2 & below**) Also for `HaritoraX Wireless` users with the `GX(6/2)` dongles, you can press _any_ button at least once on _all_ your trackers as you start the connection. This is a workaround for a rare issue where the correct information isn't sent as the COM port is opened - it is recommended to update to `v1.3.0` and above which should fix the issue.

If you are using Bluetooth (Classic/LE), the trackers have a pretty large delay when you stop the connection on SlimeTora. This is especially noticeable when you restart the connection quickly as the trackers will have not fully disconnected yet. Make sure to wait at least 10 seconds before attempting a reconnection, or wait until the tracker LEDs indicate it has disconnected (slow blinking).

## My legs (or other parts) are going the wrong way!

Double check your tracker assignments and make sure you have done `Automatic mounting calibration` in SlimeVR server - you may want to attempt it multiple times if the first doesn't work, adjusting your pose (like bending down lower). Manual mounting calibration seems to be a bit finicky with the trackers and may need some messing with to get right.

## My full body tracking is off / my trackers are not aligned to my body correctly!

The most likely cause for this is an incorrect calibration - try to redo the calibration steps in SlimeVR to improve the results. The following video by [ZRock35](https://www.youtube.com/@ZRock35VR) is a great guide on how to get the best results for SlimeVR calibration: <https://www.youtube.com/watch?v=SYqfQdVseF4>

If you are experiencing issues specifically with lower-body, it is still usually a calibration issue so as mentioned above, try to redo the calibration. You may also try disabling the knees in SlimeVR's settings under `SteamVR Trackers` to see if it helps (disable `Automatic tracker assignment` then disabling both knees). The knee trackers will still be used for the skeletal tracking in SlimeVR but not appear as extra trackers in SteamVR, which _may_ help with some tracking issues in your lower-body.

You can also change settings in the game you are running (e.g. VRChat's IK settings like `Legacy calibration`) or mount the trackers into different positions. The SlimeVR documentation site also has a list of recommended settings to use for VRChat: <https://docs.slimevr.dev/tools/vrchat-config.html>

## "Automatic proportions" is disabled/trackers won't show up in SteamVR!

Assuming of course you have your VR headset on at this stage, make sure the SlimeVR add-on in SteamVR has been installed/enabled correctly. You can check this by looking for `slimevr` in SteamVR settings > Manage Add-ons and enable if it disabled. If it is not installed correctly and isn't showing up, try reinstalling the SlimeVR server.

You may also install the SlimeVR add-on manually by downloading the [latest release](https://github.com/SlimeVR/SlimeVR-OpenVR-Driver/releases/latest) of the driver, then copying the `slimevr` folder from the archive into `C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\` for Windows or `~/.steam/root/steamapps/common/SteamVR/drivers/` for Linux (create the `slimevr` directory if it doesn't exist).

## I'm still experiencing a ton of drift with SlimeTora!

SlimeTora and SlimeVR server doesn't magically fix drift, and nothing will ever permanently fix drift due to the nature of IMU trackers. You can reduce the amount of times you have to recalibrate through some of these ways:

- Changing the `Sensor mode` setting on the trackers (see [this](https://github.com/OCSYT/SlimeTora/wiki/Settings) for explanations)
- Changing the `Sensor auto correction` settings on the trackers (see [this](https://github.com/OCSYT/SlimeTora/wiki/Settings#tracker-specific-settings) for explanations)
- Doing a "sensor reset" on the trackers (see [this](https://docs.google.com/document/d/1PUNbojdDjchC4zC4RdDscfgMYAm3SFF4gDJjK28cE1c/edit#heading=h.4h042r0) to learn how to)
- **NOT** using the `Drift compensation` setting in SlimeVR server
  - Drift compensation should only be used on bad IMUs, such as Joy-Cons and owoTrack
  - You may experience _even worse_ drift with the setting on
- Moving large metal objects away from you
- Turning off unnecessary devices in the room

## My trackers disconnect randomly, are unstable, or laggy!

This could be for a multitude of reasons, most commonly an (electro)magnetically noisy environment. You can use your phone and download a magnetometer app to see how stable your environment is. There are some things you can do to try to stabilize your environment:

- Moving large metal objects away from you
- Turning off unnecessary devices in the room
- Buy and use the GX(6/2) dongles instead
- (GX6/2) Changing the 2.4GHz channels the dongle is listening to in HaritoraConfigurator
- (Bluetooth) Switching `FPS transfer rate` to `50 FPS`
- (Bluetooth) Disable other Bluetooth adapters (e.g. disable built-in BT adapter if you have an external adapter)

Another reason for this could be well.. you! The human body reflects/blocks the 2.4GHz radio signals very well, so you may experience disconnections if the entire tracker is being obstructed by your own body. You can try to mitigate this by adjusting how your trackers are mounted on your body (remember to redo `Automatic mounting calibration` in SlimeVR)

## My tracker settings aren't applying correctly!

> Issues from applying tracker settings should now be fixed and fully stable - this has been left in for reference.

This issue is quite weird and needs a lot more testing/data from the community to help fix. If you are experiencing issues, I would highly recommend using the `HaritoraConfigurator` software to apply settings to all trackers instead. Per-tracker settings is also still in beta and may not work correctly.

Follow the standard `General checklist` for ways to potentially fix(?) it.
