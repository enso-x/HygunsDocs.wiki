# HyGuns Plugin 6.0.0 Changelog

## Overview

Version `6.0.0` updates HyGuns Plugin for Hytale `0.6.x`, adds asset-defined combat states for ADS and other temporary weapon modes, migrates scope zoom to explicit magnification steps, and hardens the existing NPC weapon runtime. It also adopts the current Hytale durability, projectile-impact, camera, and interaction lifecycle APIs.

## Added

### Asset-Defined Combat States

Added combat state definitions under `Server/HyGuns/CombatStates` with optional `Name`, `Description`, and `SettingsModifiers` fields.

A state's modifiers are applied to player weapon settings after installed-attachment and loaded-ammo modifiers. State ids are normalized and matched case-insensitively.

Added three interactions:

- `Hyguns_SetCombatState` enables or disables one named state.
- `Hyguns_CombatStateWielding` keeps a state active for the lifetime of a normal Hytale `Wielding` interaction.
- `Hyguns_CheckCombatState` branches through `True`, `False`, or `Failed` and checks any or all ids from `States` through `RequireAll`.

The `Aiming` state and every additional loaded combat state are exposed as WeaponCustomHUD state providers.

### Combat State Runtime

Added a player ECS component and manager that keep active combat states available to interactions, effective weapon settings, and HUD providers. Combat-state assets are refreshed together with the other HyGuns registries.

## Changed

### Scope Zoom

Replaced the old distance/range zoom configuration with explicit magnification steps:

- `Steps`
- `TransitionDurationMs`
- `TransitionEasing`
- `OverlayTexturePath`
- `OverlaySideFillColor` (`SideFillColor` remains an alias)

Zoom now changes the first-person camera FOV and look sensitivity from the selected multiplier, supports eased transitions between steps, refreshes the server camera while active, and renders configurable fill around the scope texture.

### Durability

Weapon and attachment durability loss on a successful shot now uses each item's native `DurabilityLossOnHit` value. Player weapons and installed attachments no longer lose durability in Creative mode.

### Reload and Ammo Synchronization

`Hyguns_Reload` now stays active until the wall-clock reload system commits the ammo change, preventing an interaction chain from finishing before the magazine is updated. Held-ammo synchronization uses Hytale's current item-change behavior and ignores the metadata replacement it performs itself.

### HUD Ownership

The HyGuns ammo/heat HUD no longer hides or restores Hytale's base input-binding component. Input-overlay presentation remains owned by WeaponCustomHUD.

### NPC Weapon Runtime Isolation

Existing NPC weapon support now tracks one transient runtime stack per NPC. Switching weapons or removing the NPC clears the old runtime item and reload registration, while ammo metadata remains outside player inventory persistence.

### Hytale 0.6 Platform APIs

Projectile impacts now receive the platform's exact block position, and ammo impact teleport effects use the current teleport component path. The scope camera, overlay UI, item durability, and interaction item-change integrations were updated for Hytale `0.6.x`.

### Versions and Dependencies

Updated HyGuns Plugin to `6.0.0`, the supported server range to `>=0.6.0 <0.7.0`, WeaponCustomHUD compile compatibility to `1.1.0`, and the embedded EnsCore library to `1.1.0`.

## Fixed

- Fixed aimed-fire chains having no server-side branch for the active `Aiming` state by adding `Hyguns_CheckCombatState`.
- Fixed NPC weapon appearance and state instability caused by recreating or persisting the held runtime stack through player-oriented paths.
- Fixed NPC reload completion leaving dirty ammo metadata intended for player inventory synchronization.
- Fixed reload interactions finishing before their scheduled ammo commit.
- Fixed the ammo HUD competing with WeaponCustomHUD over base input-binding visibility.
- Fixed weapon and attachment durability always subtracting a hard-coded value instead of using `DurabilityLossOnHit`.
- Fixed ammo block-hit interactions losing the exact impacted block coordinate under the Hytale `0.6.x` projectile callback.
- Fixed scope zoom and overlay rendering against the Hytale `0.6.x` camera/UI APIs.
- Fixed development resource and embedded-library version resolution for the `6.0.0` build.

## Compatibility Notes

- Requires Hytale Server `>=0.6.0 <0.7.0` and Java `25`.
- Requires the separate `EnsoX:WeaponCustomHUD` plugin; HyGuns Plugin is compiled against WeaponCustomHUD `1.1.0`.
- EnsCore `1.1.0` is embedded and does not need to be installed separately.
- Scope assets and zoom interactions must migrate from `MaxDistance`, `MinDistance`, `DefaultZoomMultiplier`, `MaxZoomMultiplier`, and `ZoomMultiplierStep` to a `Steps` array. Optional transitions use `TransitionDurationMs` and `TransitionEasing`.
- Combat-state `SettingsModifiers` affect players and are the final modifier layer after attachments and loaded ammo.
- HyGuns Plugin and the HyGuns content pack should both be updated to `6.0.0`.
