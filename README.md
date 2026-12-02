# SD Gundam: Dimension War Recompiled

> Early prototype. Later missions and endings have not received a complete
> playthrough. Color and translation coverage are limited to the documented scope.

A native recompilation of **SD Gundam - Dimension War (Japan)** for Virtual Boy,
built with [vbrecomp](https://github.com/mstan/vbrecomp) and the shared
[recomp-ui](https://github.com/RetroPortingToolKit/recomp-ui) launcher.
The original Japanese cartridge is required; no ROM or generated cartridge source
is included.

![SD Gundam title screen with optional color](docs/screenshots/color-title.png)

![Colorized tactical map with an expanded perspective grid](docs/screenshots/enhanced-tactical.png)

| Original red presentation | Color and Widescreen |
|---|---|
| ![Original native-aspect red presentation](docs/screenshots/original-red.png) | ![Color and Widescreen presentation](docs/screenshots/enhanced-color.png) |

The pictures show separate runtime sessions with the optional color mod.
Game artwork is unchanged.

## Play and presentation

Extract a release archive and run `SDGundamDimensionWarVirtualBoyRecomp` (with
`.exe` on Windows). Choose the original Japanese `.vb` file in the launcher,
then press **Play**. The original file is never patched on disk.

Open **Mods** to choose independent features:

- **Widescreen** is on by default with **Fit to screen**. Fixed 16:9, 21:9 and
  32:9 choices are also available. Off restores the native 384x224 view.
- **Display** provides Single eye, Stacked, Red/cyan anaglyph and Side by side.
  Single eye is the default. Use red-left/cyan-right glasses for anaglyph.
- Optional color and English story text are off by default. Enable English and
  restart to replay text in that language; disabling it restores Japanese.

New profiles default to 4x internal resolution. Explicit saved choices are kept.
Stock single-eye, stacked and side-by-side views can use the GPU raster at the
chosen scale. Color and Widescreen projection callbacks retain native rendering;
red/cyan anaglyph uses native composition.

Keyboard and controller settings, audio and display controls come from the
shared launcher. Keep your settings, `keybinds.ini`, `saves/` and `mods/` when
updating. See [Widescreen](docs/WIDESCREEN.md), [color](docs/COLOR.md),
[localization](docs/LOCALIZATION.md) and [saves](docs/SAVES.md) for details.

## Supported cartridge

| Property | Value |
|---|---|
| Revision | SD Gundam - Dimension War (Japan) |
| Size | 1,048,576 bytes |
| CRC32 | `44788197` |
| SHA-256 | `98d210dcbd1c5d836aa5bbf018eb26e971711b69b4423187bbb72178d5da9a92` |

## Build from source

Install Python 3.11+, CMake, Ninja, a C/C++ compiler and SDL2 development files.
Use native MinGW tools from PowerShell on Windows. Linux and macOS use the same
engine driver; see the [shared build guide](https://github.com/mstan/vbrecomp/blob/master/docs/TITLE_BUILD.md).

```powershell
git clone --recurse-submodules https://github.com/mstan/SDGundamDimensionWarVirtualBoyRecomp.git
Set-Location SDGundamDimensionWarVirtualBoyRecomp
python vbrecomp/tools/build_game.py --game-root . --rom 'C:/Games/sd_gundam.vb'
.\build-quick\vbrecomp\runtime\SDGundamDimensionWarVirtualBoyRecomp.exe --rom 'C:/Games/sd_gundam.vb'
```

The default **quick** HLE player profile generates cartridge code and translation
headers inside the selected build tree. It reuses unchanged inputs. The counted
interpreter fallback stays linked and reports any work it handles. `--development`
adds developer controls and rings; player builds omit both. `--profile release`
selects the optimized player build. The engine owns compiler profiles and caches.

The shared packager builds the optimized profile and stages the title's artwork,
mods and common dependency notices:

```powershell
python vbrecomp/tools/package_game.py --game-root . --rom 'C:/Games/sd_gundam.vb' --version VERSION --out dist
```

Replace `VERSION` with an unused release version before running the packager.

`CMakeLists.txt` is one engine call. `game-build.json` declares identity, hook
sources, Widescreen capability and the translation generator. `src/` holds the
game-specific hook bodies. Editable English and color data live in `translations/`
and `colors/`. `tools/` contains title-specific data generators and authoring
helpers; build, packaging and runtime diagnostics live in the engine.

`tests/*.json` retains the gameplay routes and coverage data. The historical
[validation](docs/VALIDATION.md) and [October coverage](docs/COVERAGE-20261018.md)
records state their tested scope; they are not extra gates for ordinary builds.
Original ROMs, generated code, saves and private captures remain outside source
control. See [LICENSE.md](LICENSE.md) and [artwork attribution](assets/NOTICE.md).
