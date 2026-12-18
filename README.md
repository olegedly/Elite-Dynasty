# Elite Dynasty

A small Crusader Kings III mod that unlocks every dynasty legacy for the
player's dynasty when a new game starts.

## Installation

1. Put the `Elite Dynasty` folder in your CK3 mod folder:

   - Linux: `~/.local/share/Paradox Interactive/Crusader Kings III/mod/Elite Dynasty`
   - Windows: `Documents/Paradox Interactive/Crusader Kings III/mod/Elite Dynasty`

2. Put `Elite Dynasty.mod` next to that folder (both are already provided in
   this repository's install location). The `.mod` file contains the absolute
   path to the mod folder, so adjust it if you install somewhere else:

   ```
   path="/home/morket/.local/share/Paradox Interactive/Crusader Kings III/mod/Elite Dynasty"
   name="Elite Dynasty"
   tags={
       "Gameplay"
   }
   supported_version="1.20.1.*"
   ```

3. Enable **Elite Dynasty** in the CK3 launcher and start a new game. The mod
   must be active from the start of the game; it does not retrofit an existing
   save.

Built for CK3 1.20.1.x.

## What it does

When a new game starts, for every human player:

- Grants every dynasty legacy perk to that player's dynasty. This covers all
  **110** vanilla legacies across all **22** vanilla legacy tracks, including
  the DLC tracks.
- Skips legacies the dynasty already has, so a dynasty that starts with some
  unlocked legacies does not log duplicate-perk errors.
- Keeps the dynasty's **renown** total and **Level of Splendor** where they
  were. `add_dynasty_perk` charges the normal renown cost for each legacy, so
  the mod refunds exactly that amount and then walks the splendor level back
  down to its starting level.
- Leaves all AI dynasties untouched.

Because the first legacy of each track is granted, the legacy tracks also
satisfy their own `is_shown` checks (which normally require a specific culture,
religion, government, or region) and become visible in the dynasty legacy
window. The **Unrestricted Dynasty Legacies** game rule is therefore not
required.

DLC-specific tracks are only granted when the matching DLC feature is owned.
This mirrors the `is_shown` checks in `common/dynasty_legacies` and avoids
trying to add a legacy that does not exist for the player. The base game's
seven tracks (Blood, Warfare, Law, Guile, Erudition, Glory, Kin) are always
granted.

## Covered legacy tracks

| DLC feature | Tracks |
| --- | --- |
| Base game | Blood, Warfare, Law, Guile, Erudition, Glory, Kin |
| `hybridize_culture` | Culture |
| `tours_and_tournaments` | Activities |
| `the_northern_lords` | Adventure, Pillage |
| `the_fate_of_iberia` | Urbanism, Coterie |
| `legacy_of_persia` | Khvarenah |
| `legends` | Heroic |
| `legends_of_the_dead` | Legitimacy |
| `roads_to_power` | Administrative |
| `khans_of_the_steppe` | Nomad |
| `all_under_heaven` | China, Japan, Southeast Asia |
| `by_god_alone` | Church |

## How it works

- `common/on_action/elite_dynasty_on_actions.txt` hooks
  `on_game_start_after_lobby`, the point at which human players are known
  and bookmark setup has finished.
- `common/scripted_effects/elite_dynasty_effects.txt` iterates over
  `every_player`, enters each player's `dynasty` scope, and calls
  `add_dynasty_perk` for every legacy not already present.
- Before granting anything it records the dynasty's current renown and
  splendor level. Afterwards it refunds the exact renown that
  `add_dynasty_perk` spent (the difference between the recorded renown and
  the current renown), then uses `add_dynasty_prestige_level = -1` until the
  splendor level is back at its recorded value. That level effect changes
  the Level of Splendor without changing the current renown total.
- All tracks are wrapped in `has_dlc_feature` checks matching their
  definitions, and every perk is wrapped in a `has_dynasty_perk` guard.
- The mod only adds new files; it does not overwrite any vanilla file, so it
  should merge cleanly with other mods. It is compatible with
  **Master of All Trades** (both hook `on_game_start_after_lobby` by adding
  their own on_action).

## Notes

- Only new games are affected. Loading an existing save will not unlock
  legacies retroactively.
- Only the human players' dynasties are affected. All members of those
  dynasties share the unlocked legacies.
- The renown refund briefly counts as renown gained before the splendor
  level is lowered again. The level is restored, but progress *within* that
  starting splendor level may be reset to the level's floor. For a fresh
  dynasty at 0 renown this is not noticeable.
- Like any mod, this disables achievements for that campaign.
- The perk list in `elite_dynasty_effects.txt` was generated from the game's
  `common/dynasty_perks` files for 1.20.1. After a major CK3 update that adds
  new legacy tracks, the new perks must be added to that file.

## Uninstall

Disable or remove the mod in the launcher, then delete the `Elite Dynasty`
folder and `Elite Dynasty.mod` (and remove them from your playset).
