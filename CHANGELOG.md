# Changelog

## 1.6.12

Profile strings are read as data, and the addon does less in the background.

### Fixed

- Importing a profile string only reads data now. Before, a pasted string ran as Lua code.

### Changed

- The bar stops its per-frame work as soon as the five seconds are over, and ignores casts while the addon is off.

### Removed

- Internal retry timers that were no longer needed.

## 1.6.11

Maintenance release. Nothing changes in play.

### Changed

- The release build uses the current GitHub checkout action.

## 1.6.10

`/fso debug` now prints what the addon sees.

### Fixed

- `/fso debug` turned a flag on but nothing was ever printed. It now names each cast and says whether it spends mana.

### Changed

- Checked the host fields this addon reads against EllesmereUI 10.2.3. No field change.

## 1.6.9

Debug chat has a slash toggle, and settings can be reset.

### Added

- `/fso debug` toggles debug chat. `/fso help` lists commands.
- **Reset settings** in the panel and `/fso reset`.

## 1.6.8

Settings can be copied as a string and pasted on another character or computer.

### Added

- **Export profile** and **Import profile** in settings. Import reloads the UI.

## 1.6.7

Settings no longer indent opacity, edge gap, and color under the minimap button.

### Changed

- Feature rows grey out when the addon is off. They stay full-width. The minimap button is last and stays clickable.

## 1.6.6

The stock mana bar fallback matches the current Forever player frame.

### Fixed

- Without a host resource bar, the highlight finds the stock player mana bar through `PlayerFrame_GetManaBar()`. The `PlayerFrameManaBar` global no longer exists on the current client.

### Changed

- Re-checked against Forever client 1.60.1.70862 and EllesmereUI 9.8.2.

## 1.6.5

The highlight now arms in combat and follows upright resource bars.

### Fixed

- A mana cost hidden in combat now arms the highlight when the cost's resource is readable as mana, instead of the highlight never starting in combat.
- On an upright custom resource bar the highlight shrinks along the height instead of the width.
- A custom resource bar built at zero opacity (a spec with no primary power) no longer captures the highlight instead of the next bar.

### Changed

- **Minimap button** stays active while the addon is off.

## 1.6.4

A spell with no power cost no longer stops the mana highlight.

### Fixed

- A spell whose power cost is missing is ignored, so the highlight does not error.

## 1.6.3

The description names the player mana bar.

### Changed

- The highlight is described as drawing on the player mana bar, including a custom resource bar when one is present.
- The minimap button tooltip says the button opens settings.

## 1.6.2

The highlight checks your power type when it changes, and only the width moves while the five seconds run down.

### Changed

- Mana versus another power type is read on `UNIT_DISPLAYPOWER` and when you enter the world.
- The highlight keeps its anchors and updates its width each frame.

## 1.6.1

The login line shows the addon name and version. The Joipov name color is a brighter violet.

### Changed

- The login line reads Joipov <name> (v<version>). The name and version come from the TOC, so they never drift. The version is a different color.
- Joipov is now a saturated violet.

## 1.6.0

House-style pass. Same highlight, cleaner internals.

### Changed

- Wand shots and auto-repeat are detected through `C_Spell.IsAutoRepeatSpell` instead of spell names, so the check works on every locale.
- The minimap position is stored in LibDBIcon's own table, so dragging the button with LibDBIcon keeps its place, and the built-in button uses the same value.
- The addon loads only on the `forever` game type.
- Modules export only what another file reads.

### Removed

- The unused `ns.TryAttach`, `ns.StartOrReset`, `ns.StopOverlay`, `ns.IsActive`, and `ns.ApplyAppearance` exports.

## 1.5.7

Settings use the same wording as the other Joipov addons.

### Changed

- **Enable Five Second Overlay**, **Minimap button**, **Highlight opacity**, **Edge gap**, and **Highlight color** use the shared labels.
- The other rows grey out while the addon is off.

## 1.5.6

The minimap button is on by default, including saves that still had it off.

### Changed

- **Minimap Button** sits under Enable and starts on. Click opens settings.
- The button uses LibDBIcon when that library is loaded, and the same frame name when it is not, so the default minimap and the addon compartment can show it.

## 1.5.5

Five Second Overlay loads on its own. Chat lines no longer go through another addon. The highlight is unchanged.

### Changed

- Chat lines are printed by this addon. One login line tells you `/fso`.
- The addon list groups this under Joipov Tools. The list name has no Joipov prefix.

## 1.5.4

Subtle 5-second rule highlight on the player mana bar. Saved settings are stored the same way as the other Joipov addons, and the addon compartment opens settings. The highlight is unchanged.

### Changed

- SavedVariables are assigned on `_G.FiveSecondOverlayDB`.
- The addon compartment button opens settings.
