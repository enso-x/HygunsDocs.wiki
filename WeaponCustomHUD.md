# WeaponCustomHUD User Guide

This guide explains how to add a custom weapon HUD to an item asset, how to place icon files in an asset pack, how presets work, and how to use the WeaponCustomHUD JSON interactions.

The goal is simple: if you have an item with interactions, you can make a HUD for it without writing Java code.

## What WeaponCustomHUD Does

WeaponCustomHUD shows a custom input HUD while the player is holding an item that has a `WeaponCustomHUD` block.

It can show:

- primary fire
- secondary fire / zoom
- ability slots
- reload
- use / attachments
- dodge
- a large signature-style ability
- cooldown progress
- use flashes
- error flashes
- state-dependent icons and visibility

When enabled for an item, WeaponCustomHUD also patches the item's root interactions at runtime. It inserts a tiny generated marker interaction before the original interaction chain. That marker tells the HUD which slot was pressed, then the original interaction chain continues normally.

Generated interactions are refreshed when assets reload. If the original root interaction chain changes, WeaponCustomHUD compares the generated root against the desired chain and rebuilds it only when needed. This avoids stale HUD bindings without causing an infinite asset reload loop.

## Required Setup

You need:

- the `WeaponCustomHUD` plugin installed and enabled on the server
- an asset pack that contains your item asset
- optional icon textures in the asset pack
- optional preset JSON files in the asset pack

If your asset pack uses WeaponCustomHUD item blocks or WeaponCustomHUD interactions, it should depend on the WeaponCustomHUD plugin/pack in its manifest. This keeps load order predictable.

## Minimal Working Item

Add a top-level `WeaponCustomHUD` block to your item JSON:

```json
{
  "Id": "Weapon_TestRifle",
  "TranslationProperties": {
    "Name": "Test Rifle"
  },
  "WeaponCustomHUD": {
    "Enabled": true
  }
}
```

This enables the built-in standard HUD preset.

For most weapons you should use a preset instead:

```json
{
  "Id": "Weapon_TestRifle",
  "TranslationProperties": {
    "Name": "Test Rifle"
  },
  "WeaponCustomHUD": {
    "Enabled": true,
    "Preset": "MyRifleHud"
  }
}
```

## Asset Pack File Layout

Recommended asset pack layout:

```text
YourAssetPack/
  manifest.json
  Server/
    Items/
      Weapon_TestRifle.json
    WeaponCustomHUD/
      Presets/
        MyRifleHud.json
  Common/
    UI/
      Custom/
        Hud/
          WeaponCustomHUD/
            Icons/
              Shoot.png
              Shoot@2x.png
              Reload.png
              Reload@2x.png
              Scope.png
              Scope@2x.png
              Attachments.png
              Attachments@2x.png
```

Use `@2x` versions when you want sharper UI icons. If you provide only one version, use the normal `.png` file first.

## Icon Paths

In JSON, do not write the full filesystem path.

If the file is here:

```text
Common/UI/Custom/Hud/WeaponCustomHUD/Icons/Shoot.png
```

Use this in JSON:

```json
"Icons": "WeaponCustomHUD/Icons/Shoot.png"
```

You can also write:

```json
"Icons": "Hud/WeaponCustomHUD/Icons/Shoot.png"
```

WeaponCustomHUD only adds the `Hud/` prefix when it is missing. It does not add `WeaponCustomHUD/` or `Icons/` for you.

These two values resolve to the same texture path:

```json
"Icons": "WeaponCustomHUD/Icons/Shoot.png"
```

```json
"Icons": "Hud/WeaponCustomHUD/Icons/Shoot.png"
```

This value does not automatically become `WeaponCustomHUD/Icons/Shoot.png`:

```json
"Icons": "Icons/Shoot.png"
```

It becomes:

```text
Hud/Icons/Shoot.png
```

So if your icon is inside `Common/UI/Custom/Hud/WeaponCustomHUD/Icons`, include `WeaponCustomHUD/Icons/...` in the JSON manually.

Do not use:

```text
Common/UI/Custom/Hud/WeaponCustomHUD/Icons/Shoot.png
```

That is the asset pack file location, not the UI texture path.

## Presets

Preset files go here:

```text
Server/WeaponCustomHUD/Presets/<PresetId>.json
```

For example:

```text
Server/WeaponCustomHUD/Presets/MyRifleHud.json
```

Then the item uses:

```json
{
  "WeaponCustomHUD": {
    "Enabled": true,
    "Preset": "MyRifleHud"
  }
}
```

Preset files are already the settings object. Do not wrap a preset in another `WeaponCustomHUD` key.

Correct preset:

```json
{
  "Scale": 0.85,
  "Placement": "BottomRight",
  "Position": [50, 40],
  "Abilities": {
    "Primary": {
      "Display": true,
      "Enabled": true,
      "Icons": "WeaponCustomHUD/Icons/Shoot.png"
    }
  }
}
```

Wrong preset:

```json
{
  "WeaponCustomHUD": {
    "Scale": 0.85
  }
}
```

The wrapper is only used inside item JSON.

## Complete Preset Example

This preset is a good starting point for a rifle with fire, zoom, signature, reload, attachments, and dodge:

```json
{
  "Scale": 0.85,
  "Placement": "BottomRight",
  "Position": [50, 40],
  "Abilities": {
    "Primary": {
      "Display": true,
      "Enabled": {
        "Default": true,
        "Reloading": false,
        "HasAmmo": true
      },
      "Icons": "WeaponCustomHUD/Icons/Shoot.png",
      "Cooldown": "FireDelay"
    },
    "Secondary": {
      "Display": true,
      "Enabled": {
        "Default": false,
        "ZoomAvailable": true,
        "Scoping": true
      },
      "Icons": {
        "Default": "WeaponCustomHUD/Icons/Scope.png",
        "Scoping": "WeaponCustomHUD/Icons/ZoomOut.png"
      }
    },
    "Ability1": {
      "Display": true,
      "Enabled": true,
      "Icons": "WeaponCustomHUD/Icons/Signature.png",
      "Cooldown": "SignatureReady",
      "Signature": true
    },
    "Ability3": {
      "Display": true,
      "Enabled": {
        "Default": true,
        "Reloading": false
      },
      "Icons": "WeaponCustomHUD/Icons/Reload.png",
      "Cooldown": "Reloading"
    },
    "Use": {
      "Display": true,
      "Enabled": {
        "Default": false,
        "AttachmentAvailable": true
      },
      "Icons": "WeaponCustomHUD/Icons/Attachments.png"
    },
    "Dodge": {
      "Display": true,
      "Enabled": true,
      "Icons": "WeaponCustomHUD/Icons/DodgeAbility.png"
    }
  }
}
```

Important: `HasAmmo`, `Reloading`, `FireDelay`, `ZoomAvailable`, `Scoping`, and `AttachmentAvailable` are not built into WeaponCustomHUD itself. They are usually registered by another plugin, such as HyGuns. If no plugin registers them and no `WCHud_SetState` / `WCHud_SetCooldown` runtime override sets them, those state checks return false and those cooldown providers return `0`.

WeaponCustomHUD itself always provides:

- `SignatureReady` as a state
- `SignatureReady` as a cooldown provider

## Item-Level Overrides

Item settings override preset settings.

Example: use the shared preset, but move only this weapon's HUD and replace one icon:

```json
{
  "WeaponCustomHUD": {
    "Enabled": true,
    "Preset": "MyRifleHud",
    "Scale": 0.75,
    "Position": [80, 60],
    "Abilities": {
      "Primary": {
        "Icons": "WeaponCustomHUD/Icons/PlasmaShoot.png"
      }
    }
  }
}
```

Fallback order:

1. item `WeaponCustomHUD` block
2. selected preset
3. built-in standard preset

## Layout Fields

These fields can be used in a preset or directly in an item block:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `Scale` | number | `1.0` | Scales the HUD visual size. Must be positive. |
| `Placement` | string | `BottomRight` | Screen anchor. |
| `Position` | array | `[50, 40]` | Offset from the selected placement. |
| `Abilities` | object | standard preset | Per-slot HUD settings. |

Supported `Placement` values:

- `TopLeft`
- `TopRight`
- `BottomLeft`
- `BottomRight`

`Position` does not get multiplied by `Scale`. It is always an absolute UI offset.

## Ability Slots

For Hytale 0.7, `WeaponCustomHUD.OverrideRuneAbilities` controls whether an item's `Ability2` and `Ability3` roots take precedence over equipped runes. It defaults to `false`, can be inherited from a preset, and can be explicitly disabled with an item-level `false`. It works independently of `WeaponCustomHUD.Enabled`, so a hidden HUD can still preserve custom item inputs.

```json
{
  "WeaponCustomHUD": {
    "Enabled": true,
    "OverrideRuneAbilities": true
  }
}
```

Only types with an item root are overridden. Switching away restores the previous routing. This works for items from any pack and does not require HyGuns settings or a specific category. To cast equipped runes from your custom roots, use `WCHud_UseRuneAbility1` / `WCHud_UseRuneAbility2` below.

Supported ability keys:

- `Primary`
- `Secondary`
- `Ability1`
- `Ability2`
- `Ability3`
- `Ability4`
- `Use`
- `Dodge`

The keys are case-insensitive.

For interaction `Target` fields, these aliases are accepted:

| Slot | Accepted target aliases |
|---|---|
| `Primary` | `Primary`, `Main`, `Left` |
| `Secondary` | `Secondary`, `Alt`, `Right` |
| `Ability1` | `Ability1`, `Q` |
| `Ability2` | `Ability2`, `E` |
| `Ability3` | `Ability3`, `R` |
| `Ability4` | `Ability4`, `H` |
| `Use` | `Use` |
| `Dodge` | `Dodge`, `Shift` |

For config JSON, prefer the official slot names.

## Ability Fields

Each ability can define:

| Field | Type | Meaning |
|---|---|---|
| `Display` | boolean or state map | Whether the slot is visible. |
| `Enabled` | boolean or state map | Whether the slot appears active. |
| `Icons` | string or state map | Texture path for the icon. |
| `Cooldown` | number, provider key, or state map | Cooldown progress source. |
| `Signature` | boolean | Renders the slot as the large signature slot. |
| `Rune` | boolean | Uses the equipped core rune's ability icon without changing the slot layout. |

### Display

Always show a slot:

```json
"Display": true
```

Hide it by default, then show it when a state is true:

```json
"Display": {
  "Default": false,
  "ZoomAvailable": true
}
```

### Enabled

Show a slot as active only when a state is true:

```json
"Enabled": {
  "Default": false,
  "HasAmmo": true
}
```

Disable reload while reloading:

```json
"Enabled": {
  "Default": true,
  "Reloading": false
}
```

### Icons

Use one icon all the time:

```json
"Icons": "WeaponCustomHUD/Icons/Reload.png"
```

Switch icon by state:

```json
"Icons": {
  "Default": "WeaponCustomHUD/Icons/Scope.png",
  "Scoping": "WeaponCustomHUD/Icons/ZoomOut.png"
}
```

### Cooldown

Use no cooldown:

```json
"Cooldown": 0
```

Use a constant progress value:

```json
"Cooldown": 0.5
```

Use a registered cooldown provider:

```json
"Cooldown": "Reloading"
```

To show the first or second equipped core rune's native cooldown, use `RuneAbility1` or `RuneAbility2`. These providers work on any HUD slot and return the remaining fraction: `1.0` when the native Cast cooldown starts, decreasing to `0.0` when ready. The duration comes from the active native cooldown, including support rune modifiers; no extra timer or interaction is needed.

```json
"Ability4": {
  "Display": true,
  "Enabled": true,
  "Rune": true,
  "Cooldown": "RuneAbility1"
}
```

Place this slot under `WeaponCustomHUD.Abilities`. Its interaction should call `WCHud_UseRuneAbility1`. Select `RuneAbility2` for a slot that calls `WCHud_UseRuneAbility2`. Reading a provider does not start or reset a cooldown and does not consume a charge. Missing core runes, interaction managers, or active cooldowns return `0.0`. Changing the equipped rune selects its own Cast cooldown.

Use different cooldown providers by state:

```json
"Cooldown": {
  "Default": 0,
  "Reloading": "Reloading",
  "Overheated": "HeatCooldown"
}
```

Cooldown values are clamped to `0.0` through `1.0`.

Manual cooldowns started by `WCHud_SetCooldown` progress from `0.0` to `1.0` over their duration.

### Signature

Mark a slot as the large signature slot:

```json
{
  "Ability1": {
    "Display": true,
    "Enabled": true,
    "Icons": "WeaponCustomHUD/Icons/Signature.png",
    "Cooldown": "SignatureReady",
    "Signature": true
  }
}
```

Only one signature-style slot is recommended. The layout is designed for `Ability1`.

### Rune

Use `Rune: true` to replace a slot's configured texture with the equipped core rune's ability icon:

```json
"Ability2": {
  "Display": true,
  "Enabled": true,
  "Rune": true,
  "Icons": "WeaponCustomHUD/Icons/UnknownIcon.png"
}
```

The flag defaults to `false`, inherits from a preset, and supports an explicit item-level `false` to disable inheritance. It controls the image only; `Signature`, layout, visibility, enabled state, cooldowns, and input routing keep their existing behavior.

WeaponCustomHUD first finds `WCHud_UseRuneAbility1/2` in the slot's interaction graph, including nested branches and `Replace` interaction variables. This allows rune icons on other keys, such as `Ability4`, when that root calls `WCHud_UseRuneAbility1`. Without an explicit call, `Ability2` selects rune line 1 and `Ability3` selects line 2.

The ability image is resolved as `Icons/Abilities/<RuneItemId>.png` in the common asset registry and rendered with the client's `AssetImage` element. For example, an equipped `Rune_Enrage` uses `Common/Icons/Abilities/Rune_Enrage.png`, independently of the item's inventory `Icon` setting. It refreshes when the player changes the equipped rune, including runes from other asset packs that provide the same path convention. No copied UI texture or hardcoded rune id is needed. Missing core runes/ability images, unresolved graphs, and graphs containing calls to both rune lines use the configured `Icons` fallback. Weapon compatibility does not hide the equipped rune's image; control availability with `Enabled` if needed.

`OverrideRuneAbilities: true`, `Rune: true`, and an explicit `WCHud_UseRuneAbility1/2` call work together. The item owns its input chain, the explicit call starts the equipped rune with native cost and cooldowns, and `Rune` selects the matching ability image for that HUD slot.

## State Maps

`Display`, `Enabled`, `Icons`, and `Cooldown` can use state maps.

State maps are evaluated in JSON order:

1. start with `Default`
2. for every state in order, if the state is true, replace the current value
3. the last matching state wins

Example:

```json
"Icons": {
  "Default": "WeaponCustomHUD/Icons/Scope.png",
  "ZoomAvailable": "WeaponCustomHUD/Icons/ScopeReady.png",
  "Scoping": "WeaponCustomHUD/Icons/ZoomOut.png"
}
```

If both `ZoomAvailable` and `Scoping` are true, `Scoping` wins because it appears later.

## Registered States And Cooldowns

WeaponCustomHUD can use states and cooldowns registered through its API. JSON interactions can also set per-player runtime state and cooldown overrides.

Built-in:

| Key | Type | Meaning |
|---|---|---|
| `SignatureReady` | state | True when the held item's signature is ready. |
| `SignatureReady` | cooldown | Signature charge progress. |
| `RuneAbility1` | cooldown | Remaining native Cast cooldown fraction for the equipped core rune in line 1. |
| `RuneAbility2` | cooldown | Remaining native Cast cooldown fraction for the equipped core rune in line 2. |

Common keys registered by HyGuns:

| Key | Type | Typical meaning |
|---|---|---|
| `HasAmmo` | state | The held weapon can fire with current ammo. |
| `Reloading` | state and cooldown | The held weapon is reloading; cooldown is reload progress. |
| `FireDelay` | cooldown | Temporary fire delay progress. |
| `Scoping` | state | The player is currently scoped. |
| `ZoomAvailable` | state | The held weapon can zoom. |
| `AttachmentAvailable` | state | The held weapon has attachment slots or the requested attachment type is available. |

If you are writing another plugin, register your own:

```java
import com.ensox.wchud.api.WCHudApi;
import com.ensox.wchud.api.WCHudApiProvider;

WCHudApi api = WCHudApiProvider.require();

api.registerState("Overheated", context -> isOverheated(context.playerRef()));
api.registerCooldown("HeatCooldown", context -> heatCooldownProgress(context.playerRef()));
```

## Interaction Patching

When `WeaponCustomHUD.Enabled` is true, WeaponCustomHUD looks at the item's `Interactions` map.

For each supported interaction type:

- `Primary`
- `Secondary`
- `Ability1`
- `Ability2`
- `Ability3`
- `Ability4`
- `Use`
- `Dodge`

WeaponCustomHUD generates:

- a `WCHud_UseKey/...` marker interaction
- a `WCHud_UseKeyRoot/...` root interaction

The generated root runs the marker first, then runs your original root interaction chain.

This is why use flashes can work without manually adding `WCHud_UseKey` to every interaction.

Latest behavior:

- generated roots are refreshed when the original root chain changes
- unchanged generated roots are not reloaded
- stale generated marker/root assets are removed
- original pack assets are not deleted by WeaponCustomHUD

If a slot has no root interaction, WeaponCustomHUD can still display the slot, but it cannot automatically detect that the slot was pressed.

## JSON Interactions

WeaponCustomHUD provides several interactions for asset authors.

These interactions are server-side, per-player, and runtime-only. They do not permanently modify item assets.

### WCHud_UseRuneAbility1 / WCHud_UseRuneAbility2

Use these interactions to explicitly request a rune cast from any custom item chain, including an item with `OverrideRuneAbilities: true`:

```json
{
  "Type": "WCHud_UseRuneAbility1",
  "Failed": "Your_NoRuneFallback"
}
```

Use `"Type": "WCHud_UseRuneAbility2"` for the second rune line. Rune 1 corresponds to native `Ability2` (core slot `0`), and rune 2 corresponds to native `Ability3` (core slot `3`), rather than the weapon's `Ability1` / `Ability2` inputs.

The interaction selects the equipped core rune and its `Ability.Cast` root directly. It uses the rune inventory context and snapshots that line's support rune modifiers, preserving native mana cost and cooldown behavior. Native main-hand weapon compatibility, world restrictions, and root interaction rules still apply. No HyGuns registration is required.

`Next` continues once the cast is queued; it does not wait for the rune chain to finish. `Failed` runs for a missing or incompatible rune, a missing cast root, an active rune cooldown, a world restriction, or a recursive invocation of the same rune. The queued cast rechecks equipment and rules at actual start, and its own interactions decide whether the mana cost can be paid.

### WCHud_SetState

Sets a runtime state for the current player.

```json
{
  "Type": "WCHud_SetState",
  "State": "Overheated",
  "Value": true
}
```

Fields:

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `State` | string | Yes | State key to override. |
| `Value` | boolean | Yes | State value. |

Use this when your interaction chain already knows a condition.

Example:

```json
{
  "Type": "WCHud_SetState",
  "State": "Overheated",
  "Value": true,
  "Next": {
    "Type": "WCHud_Error",
    "Target": "Primary"
  }
}
```

### WCHud_SetCooldown

Starts a manual cooldown for the current player.

```json
{
  "Type": "WCHud_SetCooldown",
  "Target": "Ability3",
  "Duration": 6.0
}
```

Fields:

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `Target` | string | Yes | Slot name or custom cooldown key. |
| `Duration` | number | Yes | Duration in seconds. Must be greater than `0`. |

If `Target` is a slot alias, WeaponCustomHUD also stores the cooldown under the normalized slot name.

You can display a manual cooldown without a custom provider:

```json
{
  "Ability3": {
    "Display": true,
    "Enabled": true,
    "Icons": "WeaponCustomHUD/Icons/Vent.png"
  }
}
```

Then run:

```json
{
  "Type": "WCHud_SetCooldown",
  "Target": "Ability3",
  "Duration": 6.0
}
```

If no explicit `Cooldown` is configured for the slot, the slot automatically uses its manual slot cooldown.

You can also use a custom key:

```json
{
  "Ability3": {
    "Display": true,
    "Icons": "WeaponCustomHUD/Icons/Vent.png",
    "Cooldown": "VentCooldown"
  }
}
```

```json
{
  "Type": "WCHud_SetCooldown",
  "Target": "VentCooldown",
  "Duration": 6.0
}
```

### WCHud_ResetCooldown

Clears a manual cooldown.

```json
{
  "Type": "WCHud_ResetCooldown",
  "Target": "Ability3"
}
```

Fields:

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `Target` | string | Yes | Slot name or custom cooldown key. |

### WCHud_HasCooldown

Checks whether a manual cooldown exists.

```json
{
  "Type": "WCHud_HasCooldown",
  "Target": "Ability3",
  "Value": false,
  "Next": {
    "Type": "Your_Interaction"
  },
  "Failed": {
    "Type": "WCHud_Error",
    "Target": "Ability3"
  }
}
```

Fields:

| Field | Type | Required | Default | Meaning |
|---|---|---:|---|---|
| `Target` | string | Yes | none | Slot name or custom cooldown key. |
| `Value` | boolean | No | `true` | Expected cooldown state. |

Use `Value: false` to allow an action only when the cooldown is not active.

### WCHud_Error

Flashes a red error overlay on a slot.

```json
{
  "Type": "WCHud_Error",
  "Target": "Primary"
}
```

Fields:

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `Target` | string | Yes | Slot to flash. |

Put this in a `Failed` branch when an action is blocked.

### WCHud_UseKey

Marks a slot as used.

```json
{
  "Type": "WCHud_UseKey",
  "Slot": "Primary"
}
```

Fields:

| Field | Type | Required | Meaning |
|---|---|---:|---|
| `Slot` | string | Yes | Slot to flash as used. |

Most asset authors do not need to add this manually. WeaponCustomHUD generates it automatically when patching item root interactions.

Use it manually only for custom chains that are not attached through the item's normal interaction root.

## Full Weapon Example

Item file:

```json
{
  "Id": "Weapon_ExampleRifle",
  "TranslationProperties": {
    "Name": "Example Rifle"
  },
  "Interactions": {
    "Primary": "ExampleRifle_PrimaryRoot",
    "Secondary": "ExampleRifle_ZoomRoot",
    "Ability3": "ExampleRifle_ReloadRoot",
    "Use": "ExampleRifle_AttachmentsRoot"
  },
  "WeaponCustomHUD": {
    "Enabled": true,
    "Preset": "ExampleRifleHud"
  }
}
```

Preset file:

```json
{
  "Scale": 0.85,
  "Placement": "BottomRight",
  "Position": [50, 40],
  "Abilities": {
    "Primary": {
      "Display": true,
      "Enabled": {
        "Default": true,
        "HasAmmo": true,
        "Reloading": false
      },
      "Icons": "WeaponCustomHUD/Icons/Shoot.png",
      "Cooldown": "FireDelay"
    },
    "Secondary": {
      "Display": true,
      "Enabled": {
        "Default": false,
        "ZoomAvailable": true,
        "Scoping": true
      },
      "Icons": {
        "Default": "WeaponCustomHUD/Icons/Scope.png",
        "Scoping": "WeaponCustomHUD/Icons/ZoomOut.png"
      }
    },
    "Ability3": {
      "Display": true,
      "Enabled": {
        "Default": true,
        "Reloading": false
      },
      "Icons": "WeaponCustomHUD/Icons/Reload.png",
      "Cooldown": "Reloading"
    },
    "Use": {
      "Display": true,
      "Enabled": {
        "Default": false,
        "AttachmentAvailable": true
      },
      "Icons": "WeaponCustomHUD/Icons/Attachments.png"
    }
  }
}
```

Interaction example for a manual cooldown:

```json
{
  "Type": "WCHud_HasCooldown",
  "Target": "Ability3",
  "Value": false,
  "Next": {
    "Type": "Your_VentWeapon",
    "Next": {
      "Type": "WCHud_SetCooldown",
      "Target": "Ability3",
      "Duration": 6.0
    }
  },
  "Failed": {
    "Type": "WCHud_Error",
    "Target": "Ability3"
  }
}
```

## Troubleshooting

### The HUD does not appear

Check:

- the item has `"WeaponCustomHUD": { "Enabled": true }`
- the player is actually holding that item
- the item id matches the item asset that contains the settings
- the preset id is correct
- the preset JSON is in `Server/WeaponCustomHUD/Presets`
- the server log has no JSON parse errors

### The icon is missing

Check:

- the texture file is under `Common/UI/Custom/Hud`
- the JSON path does not include `Common/UI/Custom/Hud`
- the file extension is correct
- the path uses `/`, not `\`
- the asset pack is loaded by the client/server

Correct:

```json
"Icons": "WeaponCustomHUD/Icons/Shoot.png"
```

File:

```text
Common/UI/Custom/Hud/WeaponCustomHUD/Icons/Shoot.png
```

### A state never becomes true

WeaponCustomHUD does not know most gameplay states by itself.

If you use this:

```json
"Enabled": {
  "Default": false,
  "ZoomAvailable": true
}
```

then some plugin must register `ZoomAvailable`.

If no plugin registers it and no interaction sets it with `WCHud_SetState`, it is always false.

### A cooldown does not move

Check:

- the `Cooldown` value is a number, a registered provider key, or a manual cooldown target
- `WCHud_SetCooldown` has a positive `Duration`
- `Target` matches the slot or provider key used by the ability
- if using a plugin provider, the provider is registered and returns progress from `0.0` to `1.0`

### The slot flashes use, but the real interaction does not run

The generated `WCHud_UseKey` marker only marks the HUD. It does not replace your original interaction.

Check that the item's original root interaction still exists and works.

### I changed the original interaction chain, but the HUD still behaves like the old chain

Current WeaponCustomHUD refreshes generated roots when original root chains change. Save the changed asset and wait for asset reload.

If it still uses the old chain, check:

- the item asset actually reloaded
- the root interaction id in the item is the one you edited
- the server log has no `WeaponCustomHUD root refresh failed` warning
- no other pack overrides the same item/root id later

### Generated interactions stay in runtime

WeaponCustomHUD removes stale generated marker/root interactions for ids it owns:

- `WCHud_UseKey/...`
- `WCHud_UseKeyRoot/...`

It does not delete your original asset pack interactions. If you remove an original interaction asset from your pack, normal asset reload rules decide when that original asset disappears.

## Quick Checklist

- [ ] Add `WeaponCustomHUD.Enabled: true` to the item.
- [ ] Add a preset in `Server/WeaponCustomHUD/Presets`.
- [ ] Put icons under `Common/UI/Custom/Hud/WeaponCustomHUD/Icons`.
- [ ] Use icon paths like `WeaponCustomHUD/Icons/MyIcon.png`.
- [ ] Remember: WeaponCustomHUD adds only `Hud/`; it does not add `WeaponCustomHUD/Icons/`.
- [ ] Use official ability names in config: `Primary`, `Secondary`, `Ability1`, `Ability2`, `Ability3`, `Use`, `Dodge`.
- [ ] Use `WCHud_Error` in failed interaction branches.
- [ ] Use `WCHud_SetCooldown` for manual cooldowns.
- [ ] Do not rely on HyGuns states unless HyGuns is installed and registers them.
- [ ] Save assets and check the server log for parse/refresh warnings.
