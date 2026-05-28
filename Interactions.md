# HyGuns Custom Interactions

This page documents every custom interaction registered by HyGuns.

The goal is simple:

- find the interaction by name
- see every supported field
- understand the field type and accepted values
- copy a full JSON example and adjust it

## Table of Contents

- [Interaction Naming](#interaction-naming)
- [Hyguns_Shoot](#hyguns_shoot)
- [Hyguns_Reload](#hyguns_reload)
- [Hyguns_ReloadCheck](#hyguns_reloadcheck)
- [Hyguns_ShootCheck](#hyguns_shootcheck)
- [Hyguns_CanShoot](#hyguns_canshoot)
- [Hyguns_Heat](#hyguns_heat)
- [Hyguns_CheckHeat](#hyguns_checkheat)
- [Hyguns_SetHeat](#hyguns_setheat)
- [Hyguns_AddHeat](#hyguns_addheat)
- [Hyguns_UseAmmo](#hyguns_useammo)
- [Hyguns_CheckAmmo](#hyguns_checkammo)
- [Hyguns_CheckAmmoType](#hyguns_checkammotype)
- [Hyguns_SetAmmoType](#hyguns_setammotype)
- [Hyguns_SetAmmo](#hyguns_setammo)
- [Hyguns_AddAmmo](#hyguns_addammo)
- [Hyguns_SyncAmmo](#hyguns_syncammo)
- [Hyguns_OpenAttachments](#hyguns_openattachments)
- [Hyguns_AttachmentsInstalled](#hyguns_attachmentsinstalled)
- [Hyguns_PlayWeaponFireSound](#hyguns_playweaponfiresound)
- [Hyguns_SetItemState](#hyguns_setitemstate)
- [Hyguns_CheckZoom](#hyguns_checkzoom)
- [Hyguns_SetZoom](#hyguns_setzoom)
- [Hyguns_ResetZoom](#hyguns_resetzoom)
- [Hyguns_CheckReloading](#hyguns_checkreloading)
- [Hyguns_CancelReload](#hyguns_cancelreload)
- [Hyguns_UpdateHud](#hyguns_updatehud)
- [Hyguns_HideHud](#hyguns_hidehud)
- [Hyguns_Holding](#hyguns_holding)
- [Hyguns_CheckDurability](#hyguns_checkdurability)
- [Scope_Zoom](#scope_zoom)
- [Scope_Step_Zoom](#scope_step_zoom)
- [Scope_Zoom_In](#scope_zoom_in)
- [Scope_Zoom_Out](#scope_zoom_out)

## Interaction Naming

Most HyGuns interactions use the `Hyguns_` prefix at runtime.

Examples:

- `Hyguns_Shoot`
- `Hyguns_Reload`
- `Hyguns_SetAmmo`

Scope interactions use plain string keys:

- `Scope_Zoom`
- `Scope_Step_Zoom`
- `Scope_Zoom_In`
- `Scope_Zoom_Out`

---

## Hyguns_Shoot

Shoots the current weapon, consumes loaded ammo, resolves effective weapon settings, spawns projectiles, cancels reload, and may apply ammo-based fire delay.

Effective settings include base `HyGuns.WeaponSettings`, this interaction's optional `SettingsOverrides`, installed attachment `SettingsModifiers`, and selected/loaded ammo `SettingsModifiers`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_Shoot"` |
| `SettingsOverrides` | object | No | omitted | One-off partial weapon settings merged before attachment and ammo modifiers |
| `SettingsOverrides.Projectiles.Count` | integer | No | weapon default | Projectile count for this use |
| `SettingsOverrides.Projectiles.Spread` | number | No | weapon default | Projectile spread |
| `SettingsOverrides.Projectiles.Damage` | integer | No | weapon default | Per-projectile damage |
| `SettingsOverrides.Projectiles.ProjectileId` | string | No | weapon default | Projectile asset id |
| `SettingsOverrides.Projectiles.ConfigId` | string | No | weapon default | Projectile config id |
| `SettingsOverrides.Ammo.Capacity` | integer | No | weapon default | Max ammo override |
| `SettingsOverrides.Fire.Cooldown` | number | No | weapon default | Fire override if you still use it in this chain context |
| `SettingsOverrides.DealLethalDamage` | boolean | No | `false` | Whether this shot can deal lethal damage |

### Full Example

```json
{
  "Type": "Hyguns_Shoot",
  "SettingsOverrides": {
    "Projectiles": {
      "Count": 8,
      "Spread": 0.16,
      "Damage": 5,
      "ProjectileId": "Projectile_ShotgunPellet",
      "ConfigId": "Shotgun"
    },
    "Ammo": {
      "Capacity": 8
    },
    "Fire": {
      "Cooldown": 0.25
    },
    "DealLethalDamage": false
  }
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CanShoot",
  "Next": {
    "Type": "Hyguns_Shoot"
  }
}
```

---

## Hyguns_Reload

Starts a reload on the held weapon. The actual completion is handled later by the runtime reload system.

Reload uses the same effective settings resolver as shooting, so attachment and ammo modifiers can change capacity, reload amount, reload time, and ammo item id.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_Reload"` |
| `SettingsOverrides` | object | No | omitted | One-off partial weapon/ammo settings merged before attachment and ammo modifiers |
| `SettingsOverrides.Ammo.ItemId` | string | No | weapon default | Exact ammo item id to use for reload |
| `SettingsOverrides.Ammo.Capacity` | integer | No | weapon default | Override runtime max ammo |
| `SettingsOverrides.Ammo.Reload.Amount` | integer | No | weapon default / full mag | How much ammo is loaded by one reload |
| `SettingsOverrides.Ammo.Reload.Time` | number | No | `1.5` | Reload duration in seconds |

### Full Example

```json
{
  "Type": "Hyguns_Reload",
  "SettingsOverrides": {
    "Ammo": {
      "ItemId": "Ammo_Bullet_Base",
      "Capacity": 30,
      "Reload": {
        "Amount": 10,
        "Time": 0.85
      }
    }
  }
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_ReloadCheck",
  "Next": {
    "Type": "Hyguns_Reload"
  }
}
```

---

## Hyguns_ReloadCheck

Checks whether the held weapon can be reloaded right now.

Fails when:

- player is already reloading
- weapon is full
- compatible ammo is not available
- held item cannot be resolved properly

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_ReloadCheck"` |

### Full Example

```json
{
  "Type": "Hyguns_ReloadCheck"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_ReloadCheck",
  "Next": {
    "Type": "Hyguns_Reload"
  }
}
```

---

## Hyguns_ShootCheck

Checks whether the held weapon has initialized ammo and can currently shoot.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_ShootCheck"` |

### Full Example

```json
{
  "Type": "Hyguns_ShootCheck"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_ShootCheck",
  "Next": {
    "Type": "Hyguns_Shoot"
  }
}
```

---

## Hyguns_CanShoot

Checks whether the weapon is currently blocked by runtime fire delay.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CanShoot"` |

### Full Example

```json
{
  "Type": "Hyguns_CanShoot"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CanShoot",
  "Next": {
    "Type": "Hyguns_Shoot"
  }
}
```

---

## Hyguns_Heat

Marks the held item as actively heating for the heat runtime.

The heat runtime system then handles:

- heat gain while the interaction keeps being triggered
- passive cooling after the item stops heating
- forced cooling while the item is overheated

This interaction itself does not directly cool the item. It updates active heat state and fails while the item is still overheated.

### Fields

| Field | Type | Required | Default                          | Accepted Values / Meaning |
|---|---|---:|----------------------------------|---|
| `Type` | string | Yes | none                             | Must be `"Hyguns_Heat"` |
| `OverheatEnabled` | boolean | No | `true`                           | `true` or `false` |
| `OverheatTime` | number | No | `10.0`                           | Time in seconds to go from `0.0` heat to `1.0` heat while continuously firing |
| `CooldownTime` | number | No | `10.0`                           | Time in seconds to go from `1.0` heat to `0.0` heat while cooling |
| `UI` | object | No | default heat HUD style           | Optional heat HUD visual style applied by this interaction |
| `UI.Bar` | string | No | `"Bars/HalfCircular"`            | Folder path relative to `Common/UI/Custom`. The folder must contain `Mask.png`, `Outline.png`, and `Overlay.png`. `UI.BarPath` is also accepted as an alias |
| `UI.Offset` | number array | No | `[0, 0]`                         | Root offset as `[Left, Top]`. Use this to move the whole heat HUD |
| `UI.Size` | number or number array | No | `[128, 128]`                     | Shared size applied to the progress bar and outline. Prefer `[Width, Height]`; a single number is treated as square size for compatibility |
| `UI.ValueRange` | number array | No | `[0.25, 0.75]`                   | Maps heat progress `0.0..1.0` into this progress bar value range |
| `UI.Heat.TexturePath` | string | No | `"<UI.Bar>/Mask.png"`            | Optional explicit mask texture override for `#OverheatProgress`. Path is relative to `Common/UI/Custom`; if set, it has priority over `UI.Bar` for the mask only |
| `UI.Heat.Offset` | number array | No | `[0, 0]`                         | Progress bar anchor offset as `[Left, Top]` |
| `UI.HeatOutline.TexturePath` | string | No | `"<UI.Bar>/Outline.png"`         | Optional explicit outline texture override for `#OverheatProgressOutline.Background`. Path is relative to `Common/UI/Custom`; if set, it has priority over `UI.Bar` for the outline only |
| `UI.HeatOutline.Offset` | number array | No | `[0, 0]`                         | Outline background anchor offset as `[Left, Top]`. Use only when a specific outline asset needs compensation |
| `UI.HeatOverlay.TexturePath` | string | No | `"<UI.Bar>/Overlay.png"`         | Optional explicit overlay texture override for `#OverheatProgressOverlay.Background`. Path is relative to `Common/UI/Custom`; if set, it has priority over `UI.Bar` for the overlay only |
| `UI.HeatOverlay.Offset` | number array | No | `[0, 0]`                         | Overlay anchor offset as `[Left, Top]` |
| `UI.Gradient` | object or string array | No | white -> yellow -> orange -> red | Color gradient for heat progress. Object keys are stops `0.0..1.0`; arrays can contain any number of colors and are distributed evenly |

### Full Example

```json
{
  "Type": "Hyguns_Heat",
  "OverheatEnabled": true,
  "OverheatTime": 4.0,
  "CooldownTime": 2.0,
  "UI": {
    "Bar": "Bars/CircularFlame",
    "Offset": [-12, 0],
    "Size": [128, 128],
    "ValueRange": [0.25, 1.0],
    "Heat": {
      "TexturePath": "Bars/CircularFlame/Mask.png", // This value overrides `Bar`
	  "Offset": [0, 0]
	},
    "HeatOutline": {
      "TexturePath": "Bars/CircularFlame/Outline.png", // This value overrides `Bar`
      "Offset": [0, 0]
    },
    "HeatOverlay": {
      "TexturePath": "Bars/CircularFlame/Overlay.png",
      "Offset": [0, 0]
    },
    "Gradient": {
      "0": "#FF8800",
      "0.25": "#FF0000",
      "0.5": "#FFFF00",
      "1": "#FF00FF"
    }
  }
}
```

Hybrid bar example. This uses `Bars/CircularFlame/Mask.png` from `UI.Bar`, but overrides only the outline:

```json
{
  "UI": {
    "Bar": "Bars/CircularFlame",
    "HeatOutline": {
      "TexturePath": "Bars/Circular/Outline.png"
    }
  }
}
```

Array gradient shorthand:

```json
{
  "Gradient": ["#FF0000", "#00FF00", "#0000FF"]
}
```

The array can contain any number of colors. With three colors, stops are generated as `0.0`, `0.5`, and `1.0`. With four colors, stops are generated as approximately `0.0`, `0.333`, `0.666`, and `1.0`. With five colors, stops are `0.0`, `0.25`, `0.5`, `0.75`, and `1.0`, and so on.

### Typical Usage

```json
{
  "Type": "Hyguns_Heat",
  "OverheatEnabled": true,
  "OverheatTime": 10.0,
  "CooldownTime": 4.0,
  "UI": {
    "ValueRange": [0.25, 1.0],
    "Gradient": ["#FFFFFF", "#FFFF00", "#FF8000", "#FF0000"]
  },
  "Next": {
    "Type": "Hyguns_UseAmmo",
    "Amount": 1
  }
}
```

---

## Hyguns_CheckHeat

Checks current runtime heat without changing it.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CheckHeat"` |
| `Overheated` | boolean | No | omitted | `true` or `false`; if omitted, overheated state is not checked |
| `MinHeat` | number | No | omitted | Minimum current heat value in range `0.0..1.0` |
| `MaxHeat` | number | No | omitted | Maximum current heat value in range `0.0..1.0` |

### Full Example

```json
{
  "Type": "Hyguns_CheckHeat",
  "Overheated": false,
  "MinHeat": 0.25,
  "MaxHeat": 0.75
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CheckHeat",
  "Overheated": false,
  "MinHeat": 0.25,
  "MaxHeat": 0.75,
  "Next": {
    "Type": "Hyguns_AddHeat",
    "Amount": 0.1
  }
}
```

---

## Hyguns_SetHeat

Sets held item heat directly as a normalized heat value.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_SetHeat"` |
| `Amount` | number | No | `0.0` | Target heat value in range `0.0..1.0` |

### Full Example

```json
{
  "Type": "Hyguns_SetHeat",
  "Amount": 0.5
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_SetHeat",
  "Amount": 0.0
}
```

---

## Hyguns_AddHeat

Adds to current held item heat directly as a normalized heat value.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_AddHeat"` |
| `Amount` | number | No | `0.0` | Heat to add in range `0.0..1.0` |

### Full Example

```json
{
  "Type": "Hyguns_AddHeat",
  "Amount": 0.15
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_AddHeat",
  "Amount": 0.1
}
```

---

## Hyguns_UseAmmo

Consumes ammo without firing a projectile.

When this interaction changes loaded ammo on a held weapon, HyGuns now schedules metadata sync automatically on chain completion.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_UseAmmo"` |
| `Amount` | integer | No | `1` | Ammo amount to consume |
| `Available` | boolean | No | `false` | If `true`, consumes compatible ammo from inventory instead of loaded ammo |

### Full Example

```json
{
  "Type": "Hyguns_UseAmmo",
  "Amount": 3,
  "Available": true
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_UseAmmo",
  "Amount": 1
}
```

---

## Hyguns_CheckAmmo

Checks whether enough ammo exists.

By default it checks loaded ammo. If `Available = true`, it checks compatible inventory ammo.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CheckAmmo"` |
| `Amount` | integer | No | `1` | Minimum required ammo |
| `Available` | boolean | No | `false` | `false` = loaded ammo, `true` = inventory ammo |

### Full Example

```json
{
  "Type": "Hyguns_CheckAmmo",
  "Amount": 10,
  "Available": true
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CheckAmmo",
  "Amount": 1,
  "Available": false,
  "Next": {
    "Type": "Hyguns_Shoot"
  }
}
```

---

## Hyguns_CheckAmmoType

Checks currently loaded or selected ammo type.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CheckAmmoType"` |
| `AmmoItemId` | string | Yes | none | Ammo asset id, for example `"Ammo_Bullet_Base_Incendiary"` |
| `Selected` | boolean | No | `false` | `false` = check loaded ammo type, `true` = check selected ammo type |

### Full Example

```json
{
  "Type": "Hyguns_CheckAmmoType",
  "AmmoItemId": "Ammo_Bullet_Base_Incendiary",
  "Selected": true
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CheckAmmoType",
  "AmmoItemId": "Ammo_Bullet_Base_Incendiary",
  "Selected": false,
  "Next": {
    "Type": "Hyguns_SetAmmo",
    "ToMax": true
  }
}
```

---

## Hyguns_SetAmmoType

Sets the weapon ammo type from the ammo registry.

This writes:

- selected ammo item id
- loaded ammo item id
- loaded ammo icon

The interaction fails if the ammo type is not compatible with the held weapon.

When this interaction changes loaded ammo on a held weapon, HyGuns now schedules metadata sync automatically on chain completion.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_SetAmmoType"` |
| `AmmoItemId` | string | Yes | none | Ammo asset id, for example `"Ammo_Bullet_Base_Incendiary"` |

### Full Example

```json
{
  "Type": "Hyguns_SetAmmoType",
  "AmmoItemId": "Ammo_Bullet_Base_Incendiary"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_SetAmmoType",
  "AmmoItemId": "Ammo_Bullet_Base_Incendiary",
  "Next": {
    "Type": "Hyguns_SetAmmo",
    "ToMax": true
  }
}
```

---

## Hyguns_SetAmmo

Sets loaded ammo amount directly.

No inventory items are added or removed.

When this interaction changes loaded ammo on a held weapon, HyGuns now schedules metadata sync automatically on chain completion.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_SetAmmo"` |
| `Amount` | integer | No | `0` | Exact ammo amount to set when `ToMax` is `false` |
| `ToMax` | boolean | No | `false` | If `true`, fills ammo to max and ignores `Amount` |

### Full Example

```json
{
  "Type": "Hyguns_SetAmmo",
  "Amount": 5,
  "ToMax": false
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_SetAmmo",
  "Amount": 0,
  "ToMax": true
}
```

---

## Hyguns_AddAmmo

Adds to currently loaded ammo and clamps to max ammo.

No inventory items are added or removed.

When this interaction changes loaded ammo on a held weapon, HyGuns now schedules metadata sync automatically on chain completion.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_AddAmmo"` |
| `Amount` | integer | No | `0` | Ammo amount to add when `ToMax` is `false` |
| `ToMax` | boolean | No | `false` | If `true`, fills ammo to max and ignores `Amount` |

### Full Example

```json
{
  "Type": "Hyguns_AddAmmo",
  "Amount": 2,
  "ToMax": false
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_AddAmmo",
  "Amount": 0,
  "ToMax": true
}
```

---

## Hyguns_SyncAmmo

Commits current held weapon ammo runtime state into item metadata immediately.

You usually do not need this after `Hyguns_UseAmmo`, `Hyguns_SetAmmo`, `Hyguns_AddAmmo`, or `Hyguns_SetAmmoType`, because those interactions already schedule ammo sync automatically when the current interaction chain completes.

Use this when you explicitly want to force metadata persistence at a specific point in a chain.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_SyncAmmo"` |

### Full Example

```json
{
  "Type": "Hyguns_SyncAmmo"
}
```

---

## Hyguns_OpenAttachments

Opens the held weapon attachment container. The interaction creates the item-stack container from
`HyGuns.WeaponSettings.SupportedAttachments` and opens the custom attachment inventory page.

The page shows the weapon attachment grid and the player's inventory/hotbar grid. Drag-and-drop respects attachment type filters, wildcard rules, conflicts, and max-count limits.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_OpenAttachments"` |

### Full Example

```json
{
  "Type": "Hyguns_OpenAttachments"
}
```

---

## Hyguns_AttachmentsInstalled

Checks whether the held weapon has valid installed attachments of the requested types. Use this before zoom interactions when a weapon should only zoom with an installed optic.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_AttachmentsInstalled"` |
| `AttachmentTypes` | string array | No | `[]` | Attachment type ids to check |
| `AttachmentsTypes` | string array | No | `[]` | Alias for `AttachmentTypes` |
| `RequireAll` | boolean | No | `false` | `false` = at least one requested type, `true` = all requested types |

### Full Example

```json
{
  "Type": "Hyguns_AttachmentsInstalled",
  "AttachmentTypes": ["Scope"],
  "RequireAll": false,
  "Next": {
    "Type": "Scope_Zoom"
  },
  "Failed": {
    "Type": "Hyguns_ResetZoom"
  }
}
```

If `AttachmentTypes` is omitted or empty, the interaction succeeds when any valid attachment is installed.

---

## Hyguns_PlayWeaponFireSound

Plays weapon fire sound events with volume modified by installed attachments. Use this instead of putting fire sounds in the standard `Effects` block when silencers or other sound-changing attachments should affect the shot.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_PlayWeaponFireSound"` |
| `WorldSoundEventId` | string | No | omitted | 3D sound event heard by nearby players |
| `LocalSoundEventId` | string | No | omitted | first-person sound event for the shooter; falls back to world sound when omitted |

### Full Example

```json
{
  "Type": "Hyguns_PlayWeaponFireSound",
  "WorldSoundEventId": "Barret50_Fire",
  "LocalSoundEventId": "Barret50_Fire"
}
```

Attachment example:

```json
{
  "HyGuns": {
    "AttachmentSettings": {
      "Type": "Silencer",
      "FireSound": {
        "Volume": "*0.05"
      }
    }
  }
}
```

Do not keep the same fire sound in the standard `Effects.WorldSoundEventId` / `Effects.LocalSoundEventId` on the same shot interaction, otherwise both the standard sound and the HyGuns-modified sound will play.

---

## Hyguns_SetItemState

Switches the held item to a Hytale item state while preserving metadata.

This can be used manually in interaction chains, but automatic attachment visual states should usually be configured through `HyGuns.WeaponSettings.SupportedAttachments` with `Visual` and `Index`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_SetItemState"` |
| `State` | string | Yes | none | State id, or `"Default"` to return to the base item |

### Full Example

```json
{
  "Type": "Hyguns_SetItemState",
  "State": "NoScope"
}
```

`Default` restores the base item id. Normal states use Hytale `withState`, so the state must exist in the item JSON `State` block.

The interaction fails if the held item is empty or the requested state does not change the item stack.

---

## Hyguns_CheckZoom

Checks zoom state and zoom step.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CheckZoom"` |
| `Zoomed` | boolean | No | omitted | If set, requires current zoom state to match |
| `MinStep` | integer | No | omitted | Minimum allowed zoom step |
| `MaxStep` | integer | No | omitted | Maximum allowed zoom step |
| `ExactStep` | integer | No | omitted | Exact required zoom step |

### Full Example

```json
{
  "Type": "Hyguns_CheckZoom",
  "Zoomed": true,
  "MinStep": 1,
  "MaxStep": 3,
  "ExactStep": 2
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CheckZoom",
  "Zoomed": true,
  "ExactStep": 2
}
```

---

## Hyguns_SetZoom

Enables zoom and optionally forces an exact zoom step.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_SetZoom"` |
| `OverlayTexturePath` | string | No | omitted | Overlay texture asset path |
| `MaxDistance` | number | No | zoom default | Max camera distance |
| `MinDistance` | number | No | zoom default | Min camera distance |
| `DefaultZoomMultiplier` | number | No | zoom default | Base zoom multiplier |
| `MaxZoomMultiplier` | number | No | zoom default | Max zoom multiplier |
| `ZoomMultiplierStep` | number | No | zoom default | Zoom step size |
| `ExactStep` | integer | No | `0` | Exact zoom step to apply immediately |

### Full Example

```json
{
  "Type": "Hyguns_SetZoom",
  "OverlayTexturePath": "UI/Scope/ScopeOverlay.png",
  "MaxDistance": 18.0,
  "MinDistance": 1.0,
  "DefaultZoomMultiplier": 1.0,
  "MaxZoomMultiplier": 3.0,
  "ZoomMultiplierStep": 0.5,
  "ExactStep": 2
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_SetZoom",
  "ExactStep": 1
}
```

---

## Hyguns_ResetZoom

Disables the current zoom state.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_ResetZoom"` |

### Full Example

```json
{
  "Type": "Hyguns_ResetZoom"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_ResetZoom"
}
```

---

## Hyguns_CheckReloading

Checks whether the player is currently reloading.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CheckReloading"` |
| `Reloading` | boolean | No | `true` | `true` = require active reload, `false` = require no reload |

### Full Example

```json
{
  "Type": "Hyguns_CheckReloading",
  "Reloading": false
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CheckReloading",
  "Reloading": false,
  "Next": {
    "Type": "Hyguns_Reload"
  }
}
```

---

## Hyguns_CancelReload

Cancels the current player reload.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CancelReload"` |

### Full Example

```json
{
  "Type": "Hyguns_CancelReload"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_CancelReload"
}
```

---

## Hyguns_UpdateHud

Refreshes ammo HUD for the current player and held item.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_UpdateHud"` |

### Full Example

```json
{
  "Type": "Hyguns_UpdateHud"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_UpdateHud"
}
```

---

## Hyguns_HideHud

Hides ammo HUD for the current player.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_HideHud"` |

### Full Example

```json
{
  "Type": "Hyguns_HideHud"
}
```

### Typical Usage

```json
{
  "Type": "Hyguns_HideHud"
}
```

---

## Hyguns_Holding

Checks the active item in the main hand by default, independent of the interaction source.

The short type name `Holding` is also registered.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_Holding"` or `"Holding"` |
| `Utility` | boolean | No | `false` | `true` = active utility hand, `false` = active main hand |
| `ItemId` | string | No | omitted | Single accepted item asset id |
| `ItemIds` | string array | No | `[]` | Accepted item asset ids. The check passes if the active item matches any one of them |
| `Select` | object | No | `{}` | Optional map of matched item asset id to InteractionVars overrides. `Select` keys also count as accepted item ids. When the active item matches a key, its vars are overlaid before `Next` runs |

### Full Example

```json
{
  "Type": "Holding",
  "Utility": true,
  "ItemIds": [
    "Ammo_Box_Tier_I",
    "Ammo_Box_Tier_II",
    "Ammo_Box_Tier_III"
  ],
  "Next": {
    "Type": "Hyguns_ReloadCheck",
    "Next": {
      "Type": "Hyguns_Reload"
    }
  },
  "Failed": {
    "Type": "Simple",
    "RunTime": 0.1
  }
}
```

### Select Example

```json
{
  "Type": "Holding",
  "Utility": true,
  "ItemIds": [
    "Furniture_Crude_Torch",
    "Furniture_Ancient_Torch",
    "Furniture_Temple_Emerald_Torch",
    "Furniture_Human_Ruins_Torch"
  ],
  "Select": {
    "Furniture_Temple_Emerald_Torch": {
      "Flamethrower_EffectInteraction": "Hyguns_Flamethrower_Emerald_Effect"
    }
  },
  "Next": "Hyguns_Flamethrower_Common",
  "Failed": {
    "Type": "Simple",
    "RunTime": 0.1
  }
}
```

`Select` does not run a separate branch by itself. It overlays the selected map onto the current `InteractionVars`, then the normal `Next` chain runs. Existing vars stay intact unless the selected map contains the same key.

If only `Select` is provided, its item ids are accepted item ids. If the held item passes `ItemId` / `ItemIds` but has no matching `Select` entry, no vars are changed and `Next` runs with the existing vars.

### Typical Usage

```json
{
  "Type": "Hyguns_Holding",
  "ItemId": "Weapon_Repair_Kit",
  "Next": {
    "Type": "Hyguns_UpdateHud"
  }
}
```

---

## Hyguns_CheckDurability

Checks durability of the active item in the main hand by default.

The short type name `CheckDurability` is also registered.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Hyguns_CheckDurability"` or `"CheckDurability"` |
| `Utility` | boolean | No | `false` | `true` = active utility hand, `false` = active main hand |
| `Max` | boolean | No | `false` | `true` = compare against max durability, `false` = compare against current durability |
| `Amount` | string | No | `">0"` | `NumericOperations.Comparison` expression. Supported operators: `>`, `>=`, `=`, `<`, `<=` followed by a number |

### Full Example

```json
{
  "Type": "CheckDurability",
  "Utility": false,
  "Max": false,
  "Amount": ">0",
  "Next": {
    "Type": "Hyguns_Heat"
  },
  "Failed": {
    "Type": "Simple",
    "RunTime": 0.1
  }
}
```

### Max Durability Example

```json
{
  "Type": "CheckDurability",
  "Utility": false,
  "Max": true,
  "Amount": ">=100",
  "Next": {
    "Type": "Hyguns_Heat"
  }
}
```

### Utility Hand Example

```json
{
  "Type": "Hyguns_CheckDurability",
  "Utility": true,
  "Max": false,
  "Amount": ">=1",
  "Next": {
    "Type": "Hyguns_Holding",
    "Utility": true,
    "ItemId": "Furniture_Crude_Torch"
  }
}
```

---

## Scope_Zoom

Toggles scope zoom mode.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Scope_Zoom"` |
| `OverlayTexturePath` | string | No | omitted | Overlay texture asset path |
| `MaxDistance` | number | No | zoom default | Max camera distance |
| `MinDistance` | number | No | zoom default | Min camera distance |
| `DefaultZoomMultiplier` | number | No | zoom default | Base zoom multiplier |
| `MaxZoomMultiplier` | number | No | zoom default | Max zoom multiplier |
| `ZoomMultiplierStep` | number | No | zoom default | Zoom step size |

### Full Example

```json
{
  "Type": "Scope_Zoom",
  "OverlayTexturePath": "UI/Scope/ScopeOverlay.png",
  "MaxDistance": 20.0,
  "MinDistance": 1.0,
  "DefaultZoomMultiplier": 1.0,
  "MaxZoomMultiplier": 2.5,
  "ZoomMultiplierStep": 0.5
}
```

### Typical Usage

```json
{
  "Type": "Scope_Zoom"
}
```

---

## Scope_Step_Zoom

Cycles to the next zoom step while already scoped.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Scope_Step_Zoom"` |

### Full Example

```json
{
  "Type": "Scope_Step_Zoom"
}
```

### Typical Usage

```json
{
  "Type": "Scope_Step_Zoom"
}
```

---

## Scope_Zoom_In

Increases zoom step while scoped.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Scope_Zoom_In"` |

### Full Example

```json
{
  "Type": "Scope_Zoom_In"
}
```

### Typical Usage

```json
{
  "Type": "Scope_Zoom_In"
}
```

---

## Scope_Zoom_Out

Decreases zoom step while scoped.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | Must be `"Scope_Zoom_Out"` |

### Full Example

```json
{
  "Type": "Scope_Zoom_Out"
}
```

### Typical Usage

```json
{
  "Type": "Scope_Zoom_Out"
}
```
