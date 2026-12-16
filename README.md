# Project Diablo 2 - Singleplayer Modpack

**PD2 Single Player Plus / Reawakening, made friendly for someone who has never played the game before.**

This is a fork of [PD2 SP Reawakening](https://github.com/synpoox/pd2-reawakening) by synpoox, which continues [PD2 Single Player Plus](https://github.com/Lukaszpg/PD2-Single-Player-Plus-mod). It bundles the full mod and a beginner-first loot filter in one drag-and-drop download.

Project Diablo 2 is a community mod for Diablo II: Lord of Destruction. This pack assumes you already have a working PD2 installation; it adds the single-player Reawakening content and the beginner filter on top.

**Current version: v14.0.5 Alliance**, built on PD2 Season 14 (Alliance).

**[Download the latest release](https://github.com/modfixerupper/pd2-reawakening/releases/latest)** | [Reawakening wiki](https://pd2reawakening.com/wiki/) | [Discord](https://discord.gg/rBCNMWaCNt)

## The mission

Project Diablo 2 is a deep game with decades of community shorthand. A first-time player should not need a wiki open to understand what just dropped.

The goal of this modpack is simple: **keep the Reawakening experience intact, but make the first playthrough readable.** That means:

- one download that contains every file the mod needs;
- item names and tooltips written in plain English, not filter shorthand;
- useful guidance where a new player needs it (leveling items, socket recipes, rune upgrades) and silence where they do not (map-hint walls, LLD trivia, out-of-game links);
- small quality-of-life changes that remove busywork without making the game easier.

## What's included

### Reawakening v14.0.5 Alliance

Reawakening is a single-player expansion for Project Diablo 2. Its main features:

- **Awakening**: a corruption-like system. Equipment and unique charms can be cubed with a Vial of Awakening to gain a new property.
- **Fate Cards**: stackable uncommon drops that can be cubed in sets for rewards, similar to Path of Exile's divination cards.
- **Legacy Items**: rare Relics of the Nephalem open the door to extremely powerful Diablo II LoD 1.08 items.
- **Replica Items**: reproductions of existing items with a twist.
- **New orbs**: Ancient Orb (rare to unique), Regal Orb (rare to set), Divine Orb (reroll unique), Orb of Unmaking (re-awaken), Tainted Jeweller's Orb (unsocket), and the Coin gold sink.
- **Item changes**: new uniques, new runewords, and updates to old ones.
- **New cube recipes**: +2 class skill circlet crafting, rune downgrading, and more.
- **Increased drops**: rune drops increased by 500%, with drop rates raised across the board.

### What this fork changes

Everything below is on top of upstream Reawakening v14.0.5. These are the only gameplay differences from upstream.

- **Starter scrolls** - new characters begin with a Scroll of Identify and a Scroll of Town Portal instead of tomes, so the first minutes are not spent managing books.
- **Reliable boss essences** - Andariel, Duriel, Mephisto, Diablo and Baal now drop their essences at 40-65% in Nightmare and Hell, including quest kills. Respecs are no longer dozens of boss runs.
- **Token price** - Token of Absolution costs 500,000 gold, giving gold a meaningful end-game use.
- **High-rune restore** - the `Treasure Fallen Rune H` drop uses the `Runes 17` table again instead of `Runes 13`, restoring high runes to that drop.
- **BH fixes** - restores BH's item level / affix level / base defense tooltips, fixes summon refresh in single player, routes T1-T3 map bosses through tier-specific drop tables, and allows the `of Balance` suffix on large charms.
- **BH single-player mode** - ships `BH.ReawakeningSinglePlayer.enable`, which turns on BH's Reawakening SP behaviour.
- **Beginner-first filter** - the Reawakening Vanilla Plus filter, described below.
- **One-folder install** - every file the mod needs, including the filter and the BH marker, is packaged in one zip.

## The filter

The **Reawakening Vanilla Plus** filter is a heavily modified version of [Hiim's PD2 filter](https://github.com/Maaaaaarrk/HiimFilter-PD2-Filter) by Maaaark and Hiimdave. It was rebuilt for Reawakening and for a first playthrough.

What it does:

- **Full names, never shorthand.** `Perfect Amethyst`, not `P Amethyst`; `Scroll of Town Portal`, not `TP`; `Healing Potion`, not `HP1`.
- **Plain-English tooltips.** Recipes, rune effects, base stats, and what an item is actually for, not just a pile of cryptic tags.
- **Leveling guidance.** Good leveling gear is called out with `Good Leveling Item` in the tooltip, and good bases are labelled `Good (item) Base`.
- **Recipes where you need them.** All 33 rune upgrade recipes (including the key requirement), socketing recipes on normal bases, and rare-to-exceptional/elite upgrade recipes.
- **Reawakening coverage.** Every Reawakening and Single Player Plus item in the current data, including all 60 Fate Shards, orbs, relics, boxes, and the new bases.
- **FCR under the item name.** Faster Cast Rate is shown with the item name so breakpoints are easy to spot, not buried in a paragraph.
- **Less noise.** The old map-hint walls and all LLD rules are gone. Map tiers still say `Tiers 1-9 Map`.
- **No spoilers.** Unidentified uniques and sets still show only their base name.

The filter is installed as both `loot.filter` and `default.filter`, so BH picks it up automatically.

### With the filter vs. without

| What you are looking at | With the filter | Without |
|:---|:---:|:---:|
| **Upgrade and crafting notes** - the tooltip tells you the recipe instead of making you look it up. | <img src="images/filter/filter1.png" width="300" alt="Tooltip with an upgrade note"> | <img src="images/filter/nofilter1.png" width="300" alt="Plain tooltip"> |
| **Socket recipe hints** - normal bases show what to cube them with for sockets. | <img src="images/filter/filter2.png" width="300" alt="Tooltip with a socket recipe"> | <img src="images/filter/nofilter2.png" width="300" alt="Plain tooltip"> |
| **"Good Leveling Item"** - useful leveling gear is called out in the tooltip. | <img src="images/filter/filter3.png" width="300" alt="Leveling item label"> | <img src="images/filter/nofilter3.png" width="300" alt="Plain tooltip"> |
| **Base stats and key affixes** - damage, speed, level, and mods spelled out. | <img src="images/filter/filter4.png" width="300" alt="Detailed base item info"> | <img src="images/filter/nofilter4.png" width="300" alt="Plain tooltip"> |
| **Runes** - stats and the next upgrade recipe on the rune itself. | <img src="images/filter/filter5.png" width="300" alt="Rune with stats and upgrade recipe"> | <img src="images/filter/nofilter5.png" width="300" alt="Plain rune"> |

If the base filter saves you time, thank Maaaark and Hiimdave. The beginner-focused changes (full names, tooltips, Reawakening coverage, removal of the map-hint and LLD noise) are this fork's.

## Installation

### What you need

- A working **Project Diablo 2** installation (Season 14).
- **PD2-PlugY** installed: [download it here](https://github.com/synpoox/PD2-PlugY) and merge its `ProjectD2` folder into your existing `ProjectD2` folder. This adds `PlugY.exe` and the shared stash.

### Install the modpack (drag and drop)

1. Download `PD2-Singleplayer-Modpack.zip` from the [latest release](https://github.com/modfixerupper/pd2-reawakening/releases/latest).
2. Open the zip and drag its `ProjectD2` folder into your existing `ProjectD2` folder (the one containing `Game.exe`, `pd2data.mpq`, and `PlugY.exe`). Choose **Replace the files in the destination**.
3. Run `ProjectD2\PlugY.exe`.
4. Go to Akara and check Alkor's quest potion. If it reads `v14.0.5 Alliance`, the mod is installed.

That is the whole install. The zip contains the mod (`pd2data.mpq`), the three DLLs, the `BH.ReawakeningSinglePlayer.enable` marker, and the filter as `loot.filter` and `default.filter`.

### Just want the filter?

Download `Reawakening_Vanilla_Plus.filter` from the same release and copy it into your `ProjectD2` folder as `loot.filter` (back up your existing `loot.filter` first). This works with any Reawakening install, whether or not you use this modpack.

### Updating

Download the new `PD2-Singleplayer-Modpack.zip` and drag its `ProjectD2` folder over the old one again. Your `Save` folder is not touched.

### Important notes

- **Back up your `ProjectD2` folder before installing.**
- **Do not run the PD2 launcher on this copy after installing.** It can overwrite the mod and the filter with the online versions. Launch with `PlugY.exe`.
- **Do not re-select or re-download a loot filter in the launcher.** The included filter is already installed as `loot.filter`.
- **Existing characters and stashes from other mods are not compatible.** Start with a fresh save folder, especially when upgrading from Reawakening v11 (v14 moved item stats to new stat IDs).

## Save files

Following the install above points the game at the save folder configured in `ProjectD2\ProjectDiablo.json` (by default, a `Save` folder next to `ProjectD2`). If you want a separate save folder:

1. Open `ProjectDiablo.json` in your `ProjectD2` folder.
2. Find `"save_path"` and change it:

```JSON
"other": {
  "lng_file": "",
  "installpath": "C:\\Program Files (x86)\\PD2-Reawakening\\",
  "save_path": "C:\\Program Files (x86)\\PD2-Reawakening\\Save\\"
}
```

**Note that double backslashes are required.**

## Adding Reawakening's new items to another filter

The included filter already covers all of this. If you use a different filter, you can paste this near the top so the new orbs, cards and relics are not hidden:

1. In-game, set a hotkey for `Reload Loot Filter` and press it.
2. Find and open the file that gets displayed in game.
3. Paste the following near the top:

```
//PD2 Single Player Reawakening
ItemDisplay[awst OR mfo OR exo OR dvo OR rgo OR cho OR tjo OR dvia]: %BORDER-0A%%DOT-62%%GREEN%*%PURPLE%*%RED%*       %NAME%       %RED%*%PURPLE%*%GREEN%*
//all cards
ItemDisplay[CARD]: %BORDER-0A%%DOT-62%*%PURPLE%      %NAME%
//relics, orb of unmaking, prime evil embers
ItemDisplay[rotf OR rotv OR rofp OR oou OR teo OR heo OR deo]: %BORDER-68%%ORANGE%pick %PURPLE%*%RED%*%YELLOW%*%GREEN%*     %NAME%     %GREEN%*%YELLOW%*%RED%*%PURPLE%* %ORANGE%up
```

## Building a release

GitHub Actions builds everything; nothing is built by hand.

1. Edit the tables in `data/global/excel/`. Keep CRLF line endings and trailing tabs (edit with a D2-aware tool or a script).
2. Launch the game once with `-direct -txt` so it recompiles the `.bin` files, and copy the `.bin` files it wrote back into `data/global/excel/`. In MPQ mode the game reads only the `.bin` files, and the build fails if one is missing or its record count differs from the `.txt`.
3. Commit and push. CI builds `pd2data.mpq`, the 1/2/3/5/10x density variants, the DLLs, the standalone filter, `PD2-Singleplayer-Modpack.zip`, and `manifest.json` (download them from the run's `dist` artifact to test). Density multiplies the MonDen, MonUMin and MonUMax columns of `Levels.txt`/`levels.bin`; unique-pack counts cap at 255 because the game stores them in one byte.
4. For a new version, update the version item's text: `pdreDesc` in `data/local/LNG/ENG/patchstring.tbl`, and `TBL_EDITS` in `tools/resolutions.py` so a rerun of the merge keeps it.
5. Tag and push to publish: `git tag v14.0.5-ra-modpack && git push origin v14.0.5-ra-modpack`. The launcher picks up the release's `manifest.json`, and everyone else downloads the modpack zip.

`BH.dll` is built from the [synpoox/BH](https://github.com/synpoox/BH) fork (branch `s14-upstream`: upstream PD2 BH plus Reawakening's awaken indicators and `CARD` filter keyword). BH hardcodes some of Reawakening's stat and item type ids (`STAT_AWAKENED`, `STAT_AWAKENER`, `STAT_SKILLONEQUIP_DISPLAY`, `ITEM_TYPE_CARD` in `BH/Constants.h`); if a merge moves them, update those and rebuild.

### Moving to a new PD2 season

Reawakening's tables are merged onto each new PD2 season with a three-way merge (`tools/merge3.py`, `tools/merge_tbl.py`), using the vanilla PD2 data Reawakening was last built on as the base. Decisions on conflicting cells live in `tools/resolutions.py`. How the S14 Alliance merge was done, and every conflict it resolved, is in [docs/s14-merge](docs/s14-merge/README.md).

## Credits

- **synpoox** - PD2 SP Reawakening, PD2-PlugY, and the BH fork.
- **Lukaszpg** - PD2 Single Player Plus, which Reawakening continues.
- **Maaaark and Hiimdave** - the Hiim PD2 filter that this filter is built from.
- **The Project Diablo 2 team** - the game and the Season 14 data.
