# Tidal Whale AOD

A personal rebuild of the **Tidal Whale** watch face for the Amazfit Balance 2 (Zepp OS, 480×480), with an always-on display, colour themes, a choice of swimmers, editable slots and animation.

Version 1.7.0-aod.

<img src="docs/face.png" alt="Tidal Whale AOD watch face" width="360">

## Credit

Tidal Whale is the work of **Soumu no Kazu** (kazu31101230). The design and the original artwork (digits, whale, moon, icons) belong to the original author. This repo only hosts a personal rebuild so it can be installed on my own watch.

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

The phone and the watch must be signed in to the same Zepp account. Scanning again installs a newer version over the old one.

## What is on the face

| Part | What it shows |
|---|---|
| Large digits | Hour (top) and minutes (bottom), with a wave between them |
| Ring | Step progress. The bright trail starts at the top and grows clockwise |
| Swimmer | Sits at the end of the step trail: top = 0 %, bottom = half of your step goal, back at the top = goal reached |
| Four slots | Top, left, right and bottom. Each shows battery, heart rate, steps, date or weather |

While the screen is on, the wave moves, the swimmer's body flexes and bubbles trail behind it.

Tap a slot to open its app on the watch (battery, heart rate, steps or weather). The date has no app to open.

## Editing on the watch

Long-press the face and choose **Edit**. There are six boxes:

| Box | Where | Choices |
|---|---|---|
| Colour theme | The large box around the time | Tidal, Lagoon, Aurora, Dusk, Sunset, Mono |
| Swimmer | Lower left of the ring | Whale, Shark, Octopus, Jellyfish |
| Four slots | Top, left, right, bottom | Battery (the moon), Heart rate, Steps, Date, Weather |

## Colour themes

Every theme keeps the structure of the original: two accent colours of equal lightness and a near-white hour with a hint of colour.

| Tidal | Lagoon | Aurora |
|:---:|:---:|:---:|
| <img src="docs/theme-tidal.png" width="240"> | <img src="docs/theme-lagoon.png" width="240"> | <img src="docs/theme-aurora.png" width="240"> |
| The original blue and coral | Teal and orange (complementary) | Green and magenta (complementary) |

| Dusk | Sunset | Mono |
|:---:|:---:|:---:|
| <img src="docs/theme-dusk.png" width="240"> | <img src="docs/theme-sunset.png" width="240"> | <img src="docs/theme-mono.png" width="240"> |
| Violet and gold (complementary) | Rose and amber (neighbouring warm hues) | Greys, only lightness changes |

## Swimmers

Swimmers keep their own colours in every theme.

| Whale | Shark | Octopus | Jellyfish |
|:---:|:---:|:---:|:---:|
| <img src="docs/swimmer-whale.png" width="200"> | <img src="docs/swimmer-shark.png" width="200"> | <img src="docs/swimmer-octopus.png" width="200"> | <img src="docs/swimmer-jellyfish.png" width="200"> |

The whale is the original artwork. The shark, octopus and jellyfish were drawn for this rebuild.

## Slots

Any of the five data types can go in any of the four slots.

| Steps, weather, battery, heart rate | Date, steps, weather, steps |
|:---:|:---:|
| <img src="docs/slots-a.png" width="240"> | <img src="docs/slots-b.png" width="240"> |

Weather needs weather and location turned on in the Zepp app.

## Always-on display

Turn on Always-on Display in the watch settings. When the screen dims, the face shows outline digits, the wave and an outline of the swimmer. Nothing is animated on this screen.

| Whale | Shark | Octopus | Jellyfish |
|:---:|:---:|:---:|:---:|
| <img src="docs/aod-whale.png" width="180"> | <img src="docs/aod-shark.png" width="180"> | <img src="docs/aod-octopus.png" width="180"> | <img src="docs/aod-jellyfish.png" width="180"> |

The pictures on this page are rendered from the artwork on a computer, not photographed from a watch.

## Files

| File | What it is |
|---|---|
| [`Tidal-Whale-AOD.zpk`](https://raw.githubusercontent.com/drakeaxelrod/tidal-whale-aod/main/Tidal-Whale-AOD.zpk) | Install package for the Zepp app. A zip holding `device.zip` and `app-side.zip`. |
| [`Tidal-Whale-AOD.zip`](https://raw.githubusercontent.com/drakeaxelrod/tidal-whale-aod/main/Tidal-Whale-AOD.zip) | The watch face itself (`app.json`, `app.js`, `watchface/`, `assets/`). Identical to the `device.zip` inside the `.zpk`. |
| `qr-install.png` | The QR code shown above. |
| `docs/` | The pictures on this page. |
