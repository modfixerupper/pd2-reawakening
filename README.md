# Project Diablo 2 - Singleplayer Modpack

A fork of [PD2 SP Reawakening](https://github.com/synpoox/pd2-reawakening), which is based on [PD2 Single Player Plus](https://github.com/Lukaszpg/PD2-Single-Player-Plus-mod). One download: the mod, the fixes, and a beginner-friendly loot filter.

Current version: **v14.0.5 (Alliance)**.

## What this fork changes

- **Boss essences restored.** Reawakening removes the act-boss essences used for respecs. This fork puts them back in Nightmare and Hell, including quest kills, at 40-65%.
- **Starter scrolls.** New characters start with a Scroll of Identify and a Scroll of Town Portal instead of tomes.
- **Token price.** Token of Absolution costs 500,000 gold.
- **High runes.** `Treasure Fallen Rune H` uses the `Runes 17` table again.
- **BH fixes.** Item level, affix level and base defense tooltips work; summon refresh works in single player; T1-T3 map bosses use tier-specific drops; `of Balance` can roll on large charms.
- **Beginner filter.** The Reawakening Vanilla Plus filter, described below.

Reawakening's own content is documented in its [README](https://github.com/synpoox/pd2-reawakening#readme). SPP's content is in [SPP's README](https://github.com/Lukaszpg/PD2-Single-Player-Plus-mod#readme).

## The filter

**Reawakening Vanilla Plus** is a heavily modified [Hiim PD2 filter](https://github.com/Maaaaaarrk/HiimFilter-PD2-Filter). It keeps Hiim's layout but replaces shorthand with full item names and adds plain-English tooltips: what an item is, what it's for, and the recipe it fits.

**It works in base PD2 too.** Reawakening-only rules are ignored if those items don't exist, so the tooltips still help a first-time player.

Left: with the filter. Right: without.

| With the filter | Without |
|:---:|:---:|
| <img src="images/filter/filter1.png" width="300" alt="Upgrade note"> | <img src="images/filter/nofilter1.png" width="300" alt="Plain tooltip"> |
| <img src="images/filter/filter2.png" width="300" alt="Socket recipe"> | <img src="images/filter/nofilter2.png" width="300" alt="Plain tooltip"> |
| <img src="images/filter/filter3.png" width="300" alt="Good Leveling Item"> | <img src="images/filter/nofilter3.png" width="300" alt="Plain tooltip"> |
| <img src="images/filter/filter4.png" width="300" alt="Base stats"> | <img src="images/filter/nofilter4.png" width="300" alt="Plain tooltip"> |
| <img src="images/filter/filter5.png" width="300" alt="Rune recipe"> | <img src="images/filter/nofilter5.png" width="300" alt="Plain rune"> |

## Install

1. Download `PD2-Singleplayer-Modpack.zip` from the [latest release](https://github.com/modfixerupper/pd2-reawakening/releases/latest).
2. Drag its `ProjectD2` folder over your existing `ProjectD2` folder and replace the files.
3. Launch the game.

Back up your `ProjectD2` folder first.

Just want the filter? Download `Reawakening_Vanilla_Plus.filter` and copy it into `ProjectD2` as `loot.filter`.
