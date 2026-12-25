# Digimon Battle Spirit Ver. 1.5 for Game Boy Advance

A fan-made ROM hack that brings **Digimon Tamers: Battle Spirit Ver. 1.5**, a Japan-only WonderSwan Color game,
to the Game Boy Advance. It is built on top of *Digimon Battle Spirit (USA)* and aims to play exactly like Ver. 1.5.

![Title screen](images/title.png) ![Millenniummon](images/millenniummon.png)
![Stage](images/stage.png) ![Digimon Shoot](images/shoot.png)

## What is new compared with Battle Spirit on the GBA

- **New playable Digimon:** Patamon, Gatomon and Extra Guilmon, each with their Mega form. Impmon now becomes Beelzemon Blast Mode.
- **New stages:** Locomon's train, PetiPeti Falls and the Net.
- **A new true final boss**, with its own opening scene and ending.
- **An 11-battle 1P mode** with changing routes.
- **Digimon Shoot**, the unlockable side game.
- **Tamer Tags** to collect, and to win or lose in link battles.
- **Ver. 1.5's opening, title screen, menus, options, rankings, podium, credits and music.**
- **Ver. 1.5's balance:** moves, damage, speeds and timing follow Ver. 1.5 wherever it differs from the GBA game.

Left out: the D-Ark toy connection, which needs a WonderSwan, and the link mode against the original Battle Spirit.

## How to play

You need your own copy of **Digimon Battle Spirit (USA)** for the GBA. **No ROM is included here, so please don't ask for one.**

| Original ROM | |
|---|---|
| Size | 4,194,304 bytes |
| CRC32 | `CEEF2008` |
| SHA-1 | `2ba954a54dd34b2b450d9ef718eb8a0f570b6549` |

1. Download the `.bps` file from the [`patch`](patch) folder.
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new 16 MB ROM in a GBA emulator. It was tested with mGBA, and it also runs on a GBA SP with an EZ-Flash Omega Definitive Edition.

If you have Python 3, you can use the included script instead:

    python3 apply_bps.py "Digimon - Battle Spirit (USA).gba" patch/battle-spirit-1.5-gba-v1.1.bps "Battle Spirit 1.5.gba"

## Unlocks

- **Digimon Shoot:** clear 1P mode once.
- **Impmon:** clear 1P mode while you own a Tamer Tag of the fifth level or better, or win all seven rounds of Digimon Shoot and then clear 1P mode without switching off.
- **Extra Guilmon:** clear 1P mode while you own a Tamer Tag of the ninth level or better.

Tags are awarded after the unlock check, so a tag you have just won counts from your next clear.
Continuing resets your points, and with them the tag you are playing for.

## Good to know

- Saves from the original GBA game don't carry over.
- Savestates only work with the version they were made in.
- For link battles, both players need the same version of this hack.
- On flashcarts, set the save type to EEPROM 4 Kbit (512 bytes) if your cart asks. Testing on real hardware has only just begun, so reports are welcome.

Found a bug? Please open an [issue](../../issues) and say which Digimon, stage and difficulty you were playing. A savestate helps a lot.

## Changes

- **v1.1:** Fixed uneven background colour bands on real GBA hardware, in the opening, the VS screen and several stages. Emulators such as mGBA never showed this.
- **v1.0:** First release.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** programming and testing
- **English version of Ver. 1.5:** Bandai's own English text and graphics, left hidden in the Japanese game and unlocked by the English patch on [The Cutting Room Floor](https://tcrf.net/Digimon_Tamers:_Battle_Spirit_Ver._1.5). If you made that patch, please open an issue so you can be credited by name.
- **Rad Spyro, Ploaj, theyellafella and bntcrls:** sprite rips on The Spriters Resource, used as reference
- **mGBA** and **Mednafen**, used for testing and comparison

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Bandai, Toei Animation or Dimps.
Digimon and both original games belong to their respective owners.
