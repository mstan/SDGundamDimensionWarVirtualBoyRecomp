# English story text

The optional English mod changes the 35 fixed text spans described by
`translations/english.json`. It uses the game's own glyph rendering and adds no
font artwork or framebuffer text overlay. This is a story-text surface, not a
claim that every campaign screen is translated.

The supported input is the original Japanese cartridge: 1,048,576 bytes,
CRC32 `44788197`, SHA-256
`98d210dcbd1c5d836aa5bbf018eb26e971711b69b4423187bbb72178d5da9a92`.
Do not apply a patch to that file before building or playing.

## Build and edit

`translations/english.json` contains editable strings, fixed byte capacities,
padding rules and a glyph-to-native-byte map. Unsupported glyphs, oversized
strings, control-code mappings and overlapping spans are rejected. Native control
bytes between spans are preserved. Extending the character set requires checking
the game's actual glyph coverage.

The shared engine build runs `tools/build_translation.py` through the generator
declaration in `game-build.json`. Its output is
`<build>/generated/sd_gundam_translation.h`. The header contains offsets, lengths,
SHA-256 guards and the translated text derived from the committed source. It
contains no original Japanese cartridge bytes. The engine's single mod packer
packages `mods/english`; this title has no private packaging pipeline.

Build through the normal shared command after editing the JSON:

```powershell
python vbrecomp/tools/build_game.py --game-root . --rom 'C:/Games/sd_gundam.vb'
```

For a private reference export, the title generator accepts explicit output
locations. The export never becomes a recompilation input:

```powershell
python tools/build_translation.py --framework vbrecomp --rom 'C:/Games/sd_gundam.vb' --generated-dir build-quick/generated --check-reference --reference-out reference/sd_gundam_english.vb
```

The 35 entries reproduce reference SHA-256
`a143fb582956ce1f2214c0122a6cdd1f832bc82fb598c4d8a6b21102ccaab906`,
including padding, with 1,016 changed bytes. The export refuses to overwrite the
original cartridge or an existing file with different contents.

## Runtime guards and restoration

`src/translation_mod.cpp` selects the shared engine's exclusive `rom.assets`
plan. Mod activation precedes cartridge loading. The deferred hash-guarded plan
waits until the host verifies the original cartridge identity, then checks each
span's expected SHA-256 and captures its original bytes from the player's loaded
image. All guards pass before any span is written.

Subsequent changes accept only those exact original or translated bytes. A failed
bounds, overlap, allocation or content guard leaves the whole plan unapplied.
Disabling English restores the captured original Japanese spans. Restart the game
to replay already-uploaded text in the selected language. The on-disk ROM is never
written. The native code guard withdraws generated functions affected by a valid
in-memory patch and sends them through the counted interpreter fallback.

Use **Mods > English story text** to enable or disable the feature. Its saved
selection is independent of color, Widescreen and Display.

## Historical coverage

The original 35 spans cover offsets `0x0f98e4` through `0x0f9d6f`. A historical
19-checkpoint route through frame 2,200 reached readable English story dialogue.
English enabled and Japanese restored were also checked through 40 checkpoints
at frame 4,500 on the September 2026 implementation. Those results describe that
revision and opening-story scope; broader editorial and gameplay coverage remain
separate work. Retained route data is under `tests/`.
