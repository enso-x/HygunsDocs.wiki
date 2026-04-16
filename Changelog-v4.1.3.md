# HyGuns Plugin 4.1.3 Changelog

## Overview

Version `4.1.3` focuses on making item heat and inventory checks more general, more reliable, and easier to reuse from item interaction chains.

The main changes are:

- heat runtime support was moved away from weapon-only assumptions
- new inventory interactions were added for held-item and durability checks
- the heat HUD was reworked and made configurable through reusable bar assets
- heat interaction documentation was updated for the new item-based behavior
- server API warning cleanup and small runtime safety fixes were included

## Added

### Inventory Interactions

Added `Hyguns_Holding` and the short alias `Holding`.

This interaction checks the active item in either hand:

- main hand by default
- utility hand when `Utility` is `true`
- a single accepted item via `ItemId`
- multiple accepted items via `ItemIds`
- selected `InteractionVars` overrides via `Select`

`Select` lets a matched held item override variables before the normal `Next` chain runs. This makes shared interaction chains easier to customize without duplicating the entire chain.

Added `Hyguns_CheckDurability` and the short alias `CheckDurability`.

This interaction checks item durability in either hand:

- current durability by default
- max durability when `Max` is `true`
- numeric expressions through `Amount`, using `>`, `>=`, `=`, `<`, or `<=`

### Shared Numeric Comparison Utility

Added `NumericComparison` as a reusable helper for parsing and evaluating simple numeric comparison expressions.

This is currently used by `CheckDurability` and can be reused by future interactions that need the same expression format.

### Item Heat Runtime Access

Added `RuntimeItemStateAccess` and `HeldItemInteractionContext`.

Heat interactions can now create and use runtime item state for any held item, not only registered weapons. This allows normal items to participate in heat logic when their interactions use `Hyguns_Heat`, `Hyguns_SetHeat`, `Hyguns_AddHeat`, or `Hyguns_CheckHeat`.

### Heat HUD Bar Assets

Added reusable heat bar UI assets:

- `Bars/Circular`
- `Bars/CircularFlame`
- `Bars/HalfCircular`

Each bar set provides:

- `Mask.png`
- `Outline.png`
- `Overlay.png`

## Changed

### Heat Is Now Item-Based

Heat interactions were moved from `interactions.weapon` to `interactions.item`.

The heat flow no longer depends on `WeaponInteractionContext` or weapon-only runtime state. Existing weapons still work, but the heat system is now available to any held item that uses the heat interactions.

Renamed the heat tick system from `WeaponHeatTickSystem` to `HeatTickSystem`.

The system now queries only `HeatDataComponent`, reflecting that heat is a general item runtime component rather than weapon-only behavior.

### Heat HUD

The heat HUD contract was reworked from a static `.ui` file to an inline generated HUD definition.

The new HUD supports:

- configurable root offset
- configurable size
- configurable progress value range
- configurable mask texture
- configurable outline texture
- configurable overlay texture
- configurable offsets for heat, outline, and overlay layers
- configurable gradients through object or array syntax

The old HUD mask assets under `Common/UI/Custom/Hud` were replaced by the new reusable `Common/UI/Custom/Bars` layout.

### Documentation

Updated `docs/hyguns-interactions-wiki.md` for:

- `Hyguns_Heat`
- `Hyguns_CheckHeat`
- `Hyguns_SetHeat`
- `Hyguns_AddHeat`
- `Hyguns_Holding`
- `Hyguns_CheckDurability`

The heat documentation now describes item-based heat behavior and the new HUD `UI` object fields.

### Runtime and API Cleanup

Cleaned up deprecated or unsafe API usage around:

- player reference component access
- item stack metadata access
- projectile asset lookup
- stat lookup
- asset reload hook registration

Runtime persistence and dirty sync paths were adjusted to work with the item-based heat split.

### Developer Workflow

Updated `AGENTS.md` with the current `idea-bridge` workflow and added a Gradle helper for cleaning `run/logs`.

## Fixed

- Fixed heat being tied only to registered weapons.
- Fixed heat interactions updating weapon ammo HUD state even though heat is not ammo-specific.
- Fixed heat runtime component creation for non-weapon held items.
- Fixed heat HUD asset paths after replacing the old static HUD files.
- Fixed project diagnostics and compile warnings related to deprecated server APIs.

## Compatibility Notes

Existing weapon heat interactions keep the same public type names:

- `Hyguns_Heat`
- `Hyguns_CheckHeat`
- `Hyguns_SetHeat`
- `Hyguns_AddHeat`

The implementation package changed, but item JSON interaction type names remain the same.

Any content using old explicit HUD texture paths under `Hud/CircularProgressBarMask.png` or `Hud/CircularProgressBarMaskOutline.png` should move to the new `Bars/...` paths or use `UI.Bar`.

## Platform Release Summary

HyGuns Plugin `4.1.3` makes heat a general item system instead of a weapon-only system. Heat interactions now work on any held item with runtime state, new `Holding` and `CheckDurability` interactions were added, and the heat HUD was rebuilt with configurable circular bar assets, overlays, offsets, value ranges, and gradients. This release also updates the interaction wiki and cleans up several server API warnings.

## Short Version

Heat now works for any item, not just weapons. Added `Holding` and `CheckDurability` interactions, rebuilt the heat HUD with configurable bar assets, and updated the interaction documentation.
