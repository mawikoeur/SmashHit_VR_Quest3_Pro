# Smash Hit VR Remastered

**The classic VR experience, rebuilt for modern Meta Quest headsets.**

Smash Hit VR was made for an older generation of mobile VR and no longer displays correctly on recent headsets. This community project started as a fix built on **Bassquake's original compatibility patch**. With v1.0.0 it is a full remaster: a new OpenXR runtime, eight game modes, boss fights, a shop, achievements and themed 3D menus.

**Headsets:** Meta Quest 2, Quest 3, Quest 3S and Quest Pro.

## ✨ Features

- **OpenXR runtime** that replaces the old VrApi on every headset.
- **One engine profile per headset**, chosen automatically at launch.
- **Dynamic IPD**, read from the headset while you play.
- **Eight game modes**, from the original run to endless Mayhem and Chaos.
- **Seven bosses** to fight in Mayhem, with their own music.
- **Shop and inventory:** 107 balls, extra crosshairs and menu themes, paid with points earned by playing.
- **Achievements and statistics** for every mode.
- **Eye tracking on Quest Pro**, for foveated rendering and for aiming.

## 📥 Installation

1. Download the APK from the [Releases](https://github.com/mawikoeur/SmashHit_VR_Quest3_Pro/releases) page.
2. Turn on developer mode on your headset.
3. Install the APK with SideQuest, or with `adb install <file>.apk`.
4. Open the app from **Unknown Sources** in your library.

> **Coming from v0.16 or earlier?** v1.0.0 has a new app ID. It installs as a separate app with a fresh save, and older scores are not carried over. You can uninstall the old version.

## 🎮 Game modes

| Mode | What to expect | How to unlock |
|---|---|---|
| **Classic** | The original run | Available from the start |
| **Infinite** | The run never ends and rooms get harder | Finish the Classic run |
| **Mayhem** | Hard rooms and a boss at the end of every world | Finish the Classic run |
| **Mayhem Infinite** | Endless hard run with 3 random bosses per boss room | Reach the end of room 11 in Mayhem |
| **Zen** | No game over, no ball count | Available from the start |
| **Zen+** (beta) | Zen with random chunks and waves of speed | Finish the Classic run, plus 10 Zen runs of at least 1,000 m |
| **Chaos** | Hard rooms in random order | Available from the start |
| **Chaos+** (beta) | Random chunks at an even higher speed | Finish the Classic run, plus 10,000 points in a single Chaos run |

## 🖥️ Headset profiles

| Headset | Projection | Foveated rendering |
|---|---|---|
| Quest 2 | Calibrated profile | FFR Low, Medium or High |
| Quest 3S | Calibrated profile | FFR Low, Medium or High |
| Quest 3 | Native projection of each eye | FFR Low, Medium or High |
| Quest Pro | Native projection of each eye | FFR, or DFR (follows your eyes) |

- **FFR** (fixed foveated rendering) lowers the resolution at the edges of the image to save performance.
- **DFR** (dynamic foveated rendering) keeps the sharp area where you look. It needs the eye tracking permission.

## ⚙️ Settings

- **Render distance:** five presets. Seeing less far earns up to 50% more points, and seeing further costs up to 50%.
- **Supersampling:** Quality or Performance.
- **Movement:** 3DoF, or 6DoF to lean and move within the limits of the track.
- **Eye tracking** (Quest Pro with DFR): aim with your eyes during a run.

Some graphics settings need a restart. Press **APPLY** and the game restarts by itself.

**In-game control:** B or Y opens the pause menu.

## 🧭 Compatibility and limitations

- The original Quest (Quest 1) and Oculus Go are not supported.
- Zen+ and Chaos+ are in beta, and their balance may change.
- Not every headset and firmware combination has been tested. Image quality and performance may vary.
- Stop playing if a build causes eye strain, nausea or any other discomfort.

## 🐞 Reporting a bug

Open an issue with your headset, the game mode, the distance you had reached and what happened.

## ❤️ Support the project

- [PayPal](https://paypal.me/mawikoeur)
- [Linktree](https://linktr.ee/mawi.koeur)

## 🙏 Credits

- **Bassquake**, author of the original Smash Hit VR compatibility patch this project is built on.
- **Mawi Koeur**, Smash Hit VR Remastered.

## 📜 Disclaimer

This is an unofficial, independent community project for compatibility and preservation. It is not affiliated with Meta or with the developers of the original game. All trademarks belong to their respective owners.
