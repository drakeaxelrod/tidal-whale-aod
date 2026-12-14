# Tidal Whale AOD

A personal rebuild of the **Tidal Whale** watch face with an extended always-on display, for the Amazfit Balance 2 (Zepp OS, 480×480).

Version 1.6.0-aod.

## Credit

Tidal Whale is the work of **Soumu no Kazu** (kazu31101230). The design and artwork belong to the original author. This repo only hosts a personal rebuild so it can be installed on my own watch.

## Install with the Zepp app

Scan this code from the Zepp app's Developer Mode scanner:

<img src="qr-install.png" alt="QR code to install Tidal Whale AOD" width="260">

The code contains this link:

```
zpkd1://raw.githubusercontent.com/drakeaxelrod/tidal-whale-aod/main/Tidal-Whale-AOD.zpk
```

Steps:

1. In the Zepp app, open **Profile → Settings → About** and tap the Zepp logo seven times to turn on Developer Mode.
2. Open **Profile → your watch → Developer Mode**, tap **＋**, then **Scan**.
3. Scan the code above. If you are reading this on the phone itself, take a screenshot and use the gallery button on the scan screen.

The phone and the watch must be signed in to the same Zepp account.

## Using the face

- **Edit.** Long-press the face on the watch and choose Edit.
  - The large box around the time changes the colour theme: Tidal (the original colours), Lagoon, Aurora, Dusk, Sunset or Mono.
  - The box on the lower left of the ring changes the swimmer: whale, shark, octopus or jellyfish.
  - The four small boxes (top, left, right, bottom) each show battery (the moon), heart rate, steps, date or weather.
- **The swimmer shows step progress.** It swims clockwise around the ring, at the end of the bright step trail: the top is 0 %, the bottom is half of your step goal, and it is back at the top when the goal is reached.
- **Animation.** While the screen is on, the wave between the hour and the minutes moves and the swimmer's body flexes.
- **Always-on display.** Turn on Always-on Display in the watch settings. The face then shows outline digits, the wave and an outline of the swimmer when the screen dims.

## Files

| File | What it is |
|---|---|
| [`Tidal-Whale-AOD.zpk`](https://raw.githubusercontent.com/drakeaxelrod/tidal-whale-aod/main/Tidal-Whale-AOD.zpk) | Install package for the Zepp app. A zip holding `device.zip` and `app-side.zip`. |
| [`Tidal-Whale-AOD.zip`](https://raw.githubusercontent.com/drakeaxelrod/tidal-whale-aod/main/Tidal-Whale-AOD.zip) | The watch face itself (`app.json`, `app.js`, `watchface/`, `assets/`). Identical to the `device.zip` inside the `.zpk`. |
| `qr-install.png` | The QR code shown above. |
