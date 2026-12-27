# Gen3 Navi-Dex

Gen3 Navi-Dex adds a field radar to **Pokémon Ruby, Sapphire, Emerald, FireRed and LeafGreen** in Gen1Recomp Deluxe. It reads the encounter tables for your game and current area.

## Installation

1. Use **Gen1Recomp Deluxe v0.4.20** or a newer compatible version.
2. Download the ZIP from the [latest release](https://github.com/Rapi-shiny/gen1recomp-gen3-navi-dex/releases/latest). In the launcher, open **MODS → Import mod .zip** and select the archive without extracting it.
3. Enable **Gen3 Navi-Dex** for your game, then launch or restart it.

The mod uses the `engine_internals` permission to read the terrain and trigger encounters through the game engine.

## Updating the mod

If you have v0.1.3 or earlier, remove it from the launcher, import the ZIP for v0.1.4 or later once, and re-enable the mod for your game.

After that, open **MODS → Check for updates** in the launcher. Choose **Update** for **Gen3 Navi-Dex** when a newer version is available.

## Tracking Pokémon

Once you receive the Pokédex, open **START → NAVI-DEX**. The radar lists local species, their habitats, and your catching progress. Species you haven't seen appear as **Undiscovered**. Select a species you've seen and press **A** to track it.

The right panel displays the selected known species' front sprite. Unknown species remain hidden.

When SuperVoxel69 is active in a Gen III game, the marker is drawn over the presented world using the voxel camera projection and the target tile's elevation. The marker may appear over objects that obscure the target tile.
The projection uses the renderer's world rectangle, including its display offsets, to keep the marker anchored as the camera moves.

The field search banner and notices use the selected game frame and native window fill color as well.

- Follow the radar's direction and distance. An animated shadow marks the target tile on land, including in grass, caves, and desert sand. On water, an animated ripple marks the target tile. Enter that tile to start the encounter. Running nearby or riding a bike scares the Pokémon away.
- Track land species on foot, including in caves. Use Surf to track Pokémon found in water or by fishing. The radar lists Pokémon found in breakable rocks.
- After you first open the radar, it can pick up wild Pokémon on its own. You lose the signal if you wander too far, change maps, or enter another battle.
- After you first open the radar, each wild encounter raises that species' search rank. Ranks are stored with your save. Catching or defeating any tracked Pokémon extends the shared chain, even when changing species. Running away or losing the signal breaks the chain.
- The level bonus increases by 1 per 5 completed encounters, cycling back to 0 after 100. Every fifth encounter receives an additional 10 levels. Other encounters have a 4% chance of receiving this boost. Levels are capped at 100.
- The same boost improves IV potential, guarantees an Egg Move when an eligible move exists, and adds four Shiny checks. The 50th and 100th encounters add five and ten checks respectively. Search rank determines the chance per check. Native Gen III Shiny odds remain in effect when no forced check succeeds.
- Egg Moves depend on the data Gen1Recomp imported from your game.

The level and Shiny rules are based on [Poképédia's Navi-Dex documentation](https://www.pokepedia.fr/Navi-Dex) and the [3DSRNGTool DexNav implementation](https://github.com/wwwwwwzx/3DSRNGTool/blob/master/3DSRNGTool/Gen6/DexNav.cs). The game uses Gen III Pokémon data and mechanics, so the resulting overall Shiny odds differ slightly from the remakes.

The radar gradually reveals the target's level, IV potential, and either an Egg Move or its regular Ability. Pokémon use their Gen III Abilities.

## Controls

| In NAVI-DEX | Action |
| --- | --- |
| Up / Down | Select a species |
| Left / Right | Move through the list one page at a time |
| A | Track the selected species |
| B or START | Return to the field |
| SELECT | Cancel the current signal and return to the field |

## Testing

The radar menu and field indicators draw at the window's resolution. Text uses the active game's native font, scaled with the viewport.

The entire Navi-Dex window, including its outer border and panels, follows the frame style selected in the game's options. Its background uses the game's native window fill color, with text and selection colors adjusted for readability.

Headless tests use Gen1Recomp v0.4.20's encounter, event, and menu code with simulated maps and battles. Full playthroughs and in-game rendering across all five supported games still need verification.

## Publishing a release

Bump the version in `manifest.json`, then run **Actions → Publish mod release** on `main`. The workflow builds the installable ZIP and attaches it to the release so Gen1Recomp can download it.

In FireRed and LeafGreen, NAVI-DEX appears after the Pokédex because these games have no Poké-nav.

The internal mod ID remains unchanged so existing installations and saves can receive updates.
