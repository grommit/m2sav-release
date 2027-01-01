# Med2 Save Parser

*by Myarta with Claude*

A viewer and careful editor for **Medieval II: Total War** campaign saves (`.sav`), for any mod. It reads saves written by **M2EX** and by the original game (`kingdoms.exe`). M2EX itself is not needed.

Edits are always written to a **new file**: the save you opened is never changed.

This repository holds releases only. The source code is not published.

![The Characters tab: a faction's characters, and the selected one's family, traits and edit controls](images/characters.png)

## Download

Get the latest zip from the [Releases page](../../releases/latest), unzip everything into one folder, and keep the files together.

## Requirements

- Windows 10 or 11, 64-bit.
- `m2sav-cli.exe` (command line) needs nothing else.
- `m2sav-viewer.exe` (the window) also needs the free [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft. On that page, under ".NET Desktop Runtime 10", choose the Windows x64 installer.

## What it shows

Open a save with File > Open, or drop it on the viewer's window. The tabs:

- **Overview** and **Problems**
- **Factions**, **Characters**, **Settlements**, **Culture** (the religions of each settlement's province), **Armies** and **Foreign armies** (other factions' armies inside your territory)
- **Diplomacy**, **Messages**, **Counters** and the campaign **Script**
- **Diff**, which compares two saves of one campaign

Any tab can be exported to CSV. F5 reloads the save after the game writes a newer one. `m2sav-cli` does the same from a command prompt; run it with no arguments for the list of commands.

![The Overview tab: format, mod, date, player, checksum, load check and counts](images/overview.png)

![The Factions tab: treasury, income, settlements, armies and leader of every faction](images/factions.png)

![The Settlements tab: a faction's settlements, and the selected one's garrison, buildings and edit controls](images/settlements.png)

*Screenshots: an EBII campaign (Makedonia, turn 204).*

## Finding problems

The Problems tab lists things in a save that the game may trip over. For example:

- walls that don't match the settlement's level, which can stop it upgrading
- two buildings of one chain in a settlement
- too many ancillaries on a character
- a Unique ancillary or a one-per-faction title held twice
- traits or ancillaries that the mod's files don't have (a save from another mod version)
- a dead faction leader or heir
- a save the game will refuse to load because the mod's data files or units changed since it was made (data hashing)
- a campaign script damaged by the game

## Editing

Every edit is checked before it is saved: the result must read back exactly, with a valid checksum. Supported edits, for M2EX and original-game saves:

- a faction's treasury, and its campaign and battle difficulty
- a character's traits, ancillaries and age
- the diplomatic stance between two factions (allied, neutral, neutral with a truce, or war), with the same side effects as the game's own stance change
- a settlement's level and walls, its buildings, its population and its guild points
- the religions of a settlement's province (EBII's cultures), in whole percent
- a unit's soldiers, experience, armour and weapon levels, and whether it counts as a hired mercenary (which pool it retrains from)
- script and event counters
- the campaign script stored in the save: swap in a changed version, also with commands added or removed. The script's progress is kept, and a script with lines the game would skip is refused with a report of each one. If your M2EX is newer than the parser, Force lets in commands the parser doesn't know yet
- turning off a save's data hashing, so it loads after the mod's data files or units changed

"Review..." lists unsaved changes and undoes any of them. Load an edited save in the game and check it before you rely on it.

## Mods

Tested with HRR, EBII, Third Age, Dagor Ennor, SSHIP, MEDM, RRRC, rule_b, centans and InsularisDraco. Other mods should work too. Names of factions, traits, buildings and characters come from the mod's own data files. For a save outside its mod's `saves` folder, set your installation folders in `m2sav.ini`.

A save from an M2EX version newer than the parser is refused rather than misread. The viewer can still open it read-only.

The README.txt inside the zip has the full details.

## Disclaimer

This is an unofficial fan tool. It is not affiliated with or endorsed by Creative Assembly, SEGA or the M2EX project. Keep backups of your saves.
