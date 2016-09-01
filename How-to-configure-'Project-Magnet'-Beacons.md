### Changing the URL

1. Download the 'Eddystone' beacon configuration app:
  - [Get Android app](https://play.google.com/store/apps/details?id=com.axaet.locationbeacon)
  - [Get iOS app](https://itunes.apple.com/us/app/eddystone/id1048349118?mt=8&uo=4)
3. [Turn the beacon on](#turning-the-beacon-on)
4. [Put the beacon in `eddystone-url` mode](#changing-the-beacon-mode-to-eddystone-url) (skip this step if done prior)
2. Launch the 'Eddystone' app.
7. Find your beacon in the list and tap it. This can be difficult if you're in a room full of beacons. Look for one marked 'URL' (in eddystone-url mode) and a large RSSI value (close to your phone).
8. Enter a **shorted** `URL` that points to your final URL.
9. (Optional) You can change the `Name` which can make finding your beacon easier next time.
10. Enter the default password: `666666`
11. Press `Modify`.
12. Your beacon will turn off automatically, [turn the beacon back on](#turning-the-beacon-on).
13. Your beacon should now be broadcasting. [Turn off](#turning-the-beacon-off) the beacon when you no longer want to broadcast your URL.

### Turning the beacon off

1. Long press the square button until the **red light blinks once**.

### Turning the beacon on

1. Long press the square button until the **green light blinks once**.

### Changing the beacon mode to `eddystone-url`

The beacon can be in one of three modes:

1. `iBeacon`
2. `eddystone-uid`
3. `eddystone-url`

The mode can be changed by double pressing the square button. The beacon's light will blink green between 1-3 times to indicate the new mode. By default the beacons are configured to `iBeacon` mode, but we need the beacon to be in `eddystone-url` mode.

1. Make sure the beacon is powered on.
2. Double press the square button until the green light blinks **3 times**.

You should only need to do this once, unless you accidentally change the mode.