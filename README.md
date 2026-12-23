# Half-Life for PSP

Play the PS2 version of **Half-Life** on a PlayStation Portable with Xash3D FWGS. The Windows converter turns your disc image into a ready-to-copy PSP game folder.

<p align="center">
<a href="screenshots/black-mesa.png"><img src="screenshots/black-mesa.png" width="49%" alt="Scientist in the Black Mesa Research Facility lobby"></a> <a href="screenshots/ordnance.png"><img src="screenshots/ordnance.png" width="49%" alt="Crossbow outside the ordnance storage facility"></a>
</p>
<p align="center">
<a href="screenshots/laboratory.png"><img src="screenshots/laboratory.png" width="49%" alt="Scientists gathered around the laboratory consoles"></a> <a href="screenshots/canyon.png"><img src="screenshots/canyon.png" width="49%" alt="Shotgun in the rocky canyon at Surface Tension"></a>
</p>
<p align="center">
<a href="screenshots/hazard-course.png"><img src="screenshots/hazard-course.png" width="49%" alt="Bridge at the entrance to the Hazard Course"></a> <a href="screenshots/xen.png"><img src="screenshots/xen.png" width="49%" alt="Floating islands in Xen seen over the crossbow"></a>
</p>
<p align="center">
<a href="screenshots/scientists.png"><img src="screenshots/scientists.png" width="49%" alt="Two scientists beside the pipes in Black Mesa"></a> <a href="screenshots/tunnel.png"><img src="screenshots/tunnel.png" width="49%" alt="Rifle in a red-lit tunnel leading to daylight"></a>
</p>

<p align="center">
<a href="screenshots/load-game.png"><img src="screenshots/load-game.png" width="49%" alt="Load Game menu with a Surface Tension save and chapter preview"></a> <a href="screenshots/quick-save.png"><img src="screenshots/quick-save.png" width="49%" alt="Quick Save writing game data to the Memory Stick"></a>
</p>

<p align="center">
<a href="screenshots/hazard-shooting.png"><img src="screenshots/hazard-shooting.png" width="49%" alt="Hazard Course — Shooting tutorial"></a>
</p>
*Captured in PPSSPP at the PSP's native 480 × 272 resolution. Click a screenshot to open it full size.*

**[Browse releases](https://github.com/xRiseless/Half-Life-PSP/releases)** · [Install](#install) · [Controls](#controls) · [Saves](#saves-and-troubleshooting)

---

## What it does

- Play the single-player campaign and Hazard Course using the maps, models, sounds and music from your PS2 disc.
- Aim with the analog stick or tap **Select** to lock onto a target. Tap again to release it.
- Press **Start** to quick-save, quick-load or open the full menu.
- Adjust the stick dead zone, look sensitivity and crouch behavior in **Options**. Choose **Save Settings** to keep your changes.
- The converter adapts textures to the PSP screen while preserving the original HUD sprites.

## Install

You'll need a **PSP Slim with 64 MB of RAM** that can run homebrew, a Windows PC and a BIN/CUE image of your own **Half-Life for PlayStation 2** disc. The tested version is the US release (`SLUS-20066`, one `MODE2/2352` track).

1. Put `Converter.exe` from the PSP kit in a writable folder. Leave at least 1.5 GB free for conversion.
2. Keep the BIN and CUE together. Run the converter and select the **CUE** file.
3. Copy the resulting **Half-Life** folder to `PSP/GAME/` on your Memory Stick. Check that the executable is at `ms0:/PSP/GAME/Half-Life/EBOOT.PBP`.
4. Launch **Half-Life** from **Game → Memory Stick**. Try the **Hazard Course** to get comfortable with the controls.

If you're converting the game again, rename the previous output folder first. Keep the executable and converted files from the same kit together.

## Controls

| PSP button | In game |
| --- | --- |
| Analog stick | Look and aim |
| △ / × | Move forward / backward |
| □ / ○ | Strafe left / right |
| R / L | Fire / crouch-jump |
| D-pad ↑ / ↓ | Use / crouch |
| D-pad ← / → | Reload / secondary fire |
| Tap Select | Lock onto a target or release it |
| Select + ← / → | Previous / next weapon |
| Select + ↑ / ↓ | Flashlight / last weapon |
| Start | Pause, quick-save or quick-load |
| Select + Start | Console |

## Saves and troubleshooting

The PSP stores settings, regular saves and quick saves separately under `ms0:/PSP/SAVEDATA/`. Back up all three `XASH01534*` folders before moving to another Memory Stick.

If a map fails to load, include the map name, PSP model and the last lines of `ms0:/PSP/SAVEDATA/XASH01534SETTINGS/engine.log` in your bug report.

## Credits

- **Crow-bar and contributors** — PSP port.
- **FWGS** and **Unkle Mike** — Xash3D FWGS and the original Xash3D engine.
- **Valve** and **Gearbox Software** — Half-Life and its PlayStation 2 adaptation.
- **AI Assisted** — AI used to build resource unpacker and optimization.

This is an unofficial fan project. Game data comes from your own disc.
