# HyGuns JSON Assets Guide

This page documents the main HyGuns JSON blocks used in weapon and ammo item assets.

The goal is simple:

- find the block by name
- see every supported field
- understand the field type and accepted values
- copy a full JSON example and adjust it

## Table of Contents

- [Root Layout](#root-layout)
- [HyGuns.Settings](#hygunssettings)
- [HyGuns.Settings.Ammo](#hygunssettingsammo)
- [HyGuns.Settings.Ammo.Reload](#hygunssettingsammoreload)
- [HyGuns.Settings.Ammo.AmmoSave](#hygunssettingsammoammosave)
- [HyGuns.Settings.Fire](#hygunssettingsfire)
- [HyGuns.Settings.Projectiles](#hygunssettingsprojectiles)
- [HyGuns.Settings.DamageModifier](#hygunssettingsdamagemodifier)
- [HyGuns.Settings.DamageModifiers](#hygunssettingsdamagemodifiers)
- [HyGuns.Settings.AutoGuidance](#hygunssettingsautoguidance)
- [HyGuns.Settings.WallPenetration](#hygunssettingswallpenetration)
- [HyGuns.AmmoSettings](#hygunsammosettings)
- [HyGuns.AmmoSettings.SettingsOverrides](#hygunsammosettingssettingsoverrides)
- [HyGuns.AmmoSettings.Interactions](#hygunsammosettingsinteractions)
- [HyGuns.AmmoSettings.Piles](#hygunsammosettingspiles)
- [HyGuns.AmmoSettings.Piles.Variants[]](#hygunsammosettingspilesvariants)
- [HyGuns.AmmoSettings.AmmoBox](#hygunsammosettingsammobox)

## Root Layout

HyGuns reads its custom blocks from the item JSON root under:

- `HyGuns.Settings` for weapons
- `HyGuns.AmmoSettings` for ammo items

Typical weapon root:

```json
{
  "Id": "Weapon_Rifle_Base",
  "TranslationProperties": {
    "Name": "Base Rifle"
  },
  "HyGuns": {
    "Settings": {
      "WeaponIcon": "Weapons/AK47.png"
    }
  }
}
```

Typical ammo root:

```json
{
  "Id": "Ammo_Bullet_Base",
  "TranslationProperties": {
    "Name": "Base Bullets"
  },
  "Quality": "Common",
  "HyGuns": {
    "AmmoSettings": {
      "Family": "Bullet",
      "WeaponClass": "Rifle"
    }
  }
}
```

---

## HyGuns.Settings

Main weapon settings block.

This block is read from:

```json
"HyGuns": {
  "Settings": { ... }
}
```

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `WeaponIcon` | string | No | omitted | Weapon HUD icon path relative to `Common/UI/Custom`, for example `"Weapons/AK47.png"` |
| `DealLethalDamage` | boolean | No | omitted | `true` or `false` |
| `Ammo` | object | No | omitted | Weapon ammo settings block |
| `Fire` | object | No | omitted | Weapon fire settings block |
| `Projectiles` | object | No | omitted | Weapon projectile settings block |
| `DamageModifier` | object | No | omitted | One final damage modifier |
| `DamageModifiers` | object | No | defaults to built-in hit modifiers | Per-hit-part damage modifiers |
| `AutoGuidance` | object | No | omitted | Projectile guidance settings |
| `WallPenetration` | object | No | omitted | Wall penetration settings |

### Full Example

```json
{
  "HyGuns": {
    "Settings": {
      "WeaponIcon": "Weapons/AK47.png",
      "DealLethalDamage": false,
      "Ammo": {
        "Family": "Bullet",
        "WeaponClass": [
          "Rifle",
          "Assault"
        ],
        "ItemId": "Ammo_Bullet_Base",
        "Capacity": 30,
        "Reload": {
          "Time": 1.5,
          "Amount": 30
        },
        "AmmoSave": {
          "Enabled": false,
          "Chance": 0.0
        }
      },
      "Fire": {
        "Cooldown": 0.08
      },
      "Projectiles": {
        "ConfigId": "Rifle",
        "ProjectileId": "Projectile_Bullet_Base",
        "Spread": 0.015,
        "Count": 1,
        "Damage": 8
      },
      "DamageModifier": {
        "Type": "MULTIPLY",
        "Value": 1.0
      },
      "DamageModifiers": {
        "Head": {
          "Type": "MULTIPLY",
          "Value": 1.5
        },
        "Body": {
          "Type": "MULTIPLY",
          "Value": 1.0
        },
        "*": {
          "Type": "MULTIPLY",
          "Value": 1.0
        }
      },
      "AutoGuidance": {
        "Enabled": false,
        "AffectsPlayers": false,
        "ConeDegrees": 25.0,
        "MaxDistance": 80.0,
        "TurnRate": 240.0,
        "EffectId": "MarkedTarget"
      },
      "WallPenetration": {
        "Enabled": false,
        "Blocks": 1.0,
        "DamageReductionModifier": 0.0,
        "DamageReductionDistance": 0.5
      }
    }
  }
}
```

### Typical Usage

```json
{
  "HyGuns": {
    "Settings": {
      "WeaponIcon": "Weapons/DoubleBarrel.png",
      "Ammo": {
        "Family": "Shell",
        "WeaponClass": "Shotgun",
        "ItemId": "Ammo_Shell_Base",
        "Capacity": 8,
        "Reload": {
          "Time": 0.9,
          "Amount": 1
        }
      },
      "Projectiles": {
        "ConfigId": "Shotgun",
        "ProjectileId": "Projectile_Shell_Base",
        "Spread": 0.14,
        "Count": 8,
        "Damage": 5
      }
    }
  }
}
```

---

## HyGuns.Settings.Ammo

Weapon ammo configuration.

This block lives inside `HyGuns.Settings`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Family` | string | No | omitted | Ammo family id, for example `"Bullet"` |
| `WeaponClass` | string or string[] | No | omitted | Compatible weapon class or classes |
| `ItemId` | string | No | omitted | Default ammo item id |
| `Capacity` | integer | No | omitted | Magazine or chamber capacity, must be `> 0` |
| `Max` | integer | No | omitted | Alias for `Capacity` |
| `Reload` | object | No | omitted | Reload settings block |
| `AmmoSave` | object | No | omitted | Ammo save settings block |

### Full Example

```json
{
  "Ammo": {
    "Family": "Bullet",
    "WeaponClass": [
      "Rifle",
      "Assault"
    ],
    "ItemId": "Ammo_Bullet_Base",
    "Capacity": 30,
    "Reload": {
      "Time": 1.25,
      "Amount": 30
    },
    "AmmoSave": {
      "Enabled": true,
      "Chance": 0.2
    }
  }
}
```

### Typical Usage

```json
{
  "Ammo": {
    "Family": "Rocket",
    "WeaponClass": "Launcher",
    "ItemId": "Ammo_Rocket_Base",
    "Capacity": 1,
    "Reload": {
      "Time": 2.0,
      "Amount": 1
    }
  }
}
```

---

## HyGuns.Settings.Ammo.Reload

Reload timing and per-reload amount.

This block lives inside `HyGuns.Settings.Ammo`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Time` | number | No | omitted | Reload duration in seconds |
| `Amount` | integer | No | omitted | Ammo added by one reload action, must be `> 0` |

### Full Example

```json
{
  "Reload": {
    "Time": 1.1,
    "Amount": 5
  }
}
```

### Typical Usage

```json
{
  "Reload": {
    "Time": 0.8,
    "Amount": 1
  }
}
```

---

## HyGuns.Settings.Ammo.AmmoSave

Chance-based ammo preservation settings.

This block lives inside `HyGuns.Settings.Ammo`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Enabled` | boolean | No | omitted | `true` or `false` |
| `Chance` | number | No | omitted | Value from `0.0` to `1.0` |

### Full Example

```json
{
  "AmmoSave": {
    "Enabled": true,
    "Chance": 0.35
  }
}
```

### Typical Usage

```json
{
  "AmmoSave": {
    "Enabled": false,
    "Chance": 0.0
  }
}
```

---

## HyGuns.Settings.Fire

Weapon fire configuration.

This block lives inside `HyGuns.Settings`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Cooldown` | number | No | omitted | Fire cooldown in seconds, must be `> 0` |

### Full Example

```json
{
  "Fire": {
    "Cooldown": 0.15
  }
}
```

### Typical Usage

```json
{
  "Fire": {
    "Cooldown": 0.05
  }
}
```

---

## HyGuns.Settings.Projectiles

Projectile spawn and damage configuration.

This block lives inside `HyGuns.Settings`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `ConfigId` | string | No | omitted | Projectile config id |
| `ProjectileId` | string | No | omitted | Projectile asset id |
| `ProjectileID` | string | No | omitted | Alias for `ProjectileId` |
| `Spread` | number | No | omitted | Projectile spread value |
| `Count` | integer | No | omitted | Projectile count, must be `> 0` |
| `Damage` | integer | No | omitted | Base damage, must be `>= 0` |

### Full Example

```json
{
  "Projectiles": {
    "ConfigId": "Rifle",
    "ProjectileId": "Projectile_Bullet_Base",
    "Spread": 0.02,
    "Count": 1,
    "Damage": 7
  }
}
```

### Typical Usage

```json
{
  "Projectiles": {
    "ConfigId": "Shotgun",
    "ProjectileId": "Projectile_Shell_Base",
    "Spread": 0.14,
    "Count": 8,
    "Damage": 4
  }
}
```

---

## HyGuns.Settings.DamageModifier

One final damage modifier applied before hit-part-specific modifiers.

This block lives inside `HyGuns.Settings`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Type` | string | Yes | none | `ADDITIVE`, `MULTIPLY`, or `STATIC` |
| `Value` | number | Yes | none | Modifier value |

### Full Example

```json
{
  "DamageModifier": {
    "Type": "MULTIPLY",
    "Value": 0.85
  }
}
```

### Typical Usage

```json
{
  "DamageModifier": {
    "Type": "ADDITIVE",
    "Value": 2.0
  }
}
```

---

## HyGuns.Settings.DamageModifiers

Hit-part-specific damage modifiers.

This block lives inside `HyGuns.Settings`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Head` | object | No | built-in default | `DamageModifier` object for head hits |
| `Body` | object | No | built-in default | `DamageModifier` object for body hits |
| `Fallback` | object | No | built-in default | `DamageModifier` object for all other hits |
| `*` | object | No | built-in default | Alias for `Fallback` |

### Full Example

```json
{
  "DamageModifiers": {
    "Head": {
      "Type": "MULTIPLY",
      "Value": 2.0
    },
    "Body": {
      "Type": "MULTIPLY",
      "Value": 1.0
    },
    "*": {
      "Type": "MULTIPLY",
      "Value": 0.75
    }
  }
}
```

### Typical Usage

```json
{
  "DamageModifiers": {
    "Head": {
      "Type": "MULTIPLY",
      "Value": 1.5
    },
    "Body": {
      "Type": "MULTIPLY",
      "Value": 1.0
    },
    "*": {
      "Type": "MULTIPLY",
      "Value": 1.0
    }
  }
}
```

---

## HyGuns.Settings.AutoGuidance

Projectile guidance configuration.

This block lives inside `HyGuns.Settings`.

Legacy note:

- `AmmoGuidance` is still accepted as a legacy key
- `AutoGuidance` is the current key

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Enabled` | boolean | No | omitted | `true` or `false` |
| `AffectsPlayers` | boolean | No | omitted | `true` or `false` |
| `ConeDegrees` | number | No | omitted | Lock cone in degrees, must be `> 0` |
| `MaxDistance` | number | No | omitted | Max targeting distance, must be `> 0` |
| `TurnRate` | number | No | omitted | Guidance turn rate, must be `> 0` |
| `EffectId` | string | No | omitted | Optional effect id used to prioritize marked targets |

### Full Example

```json
{
  "AutoGuidance": {
    "Enabled": true,
    "AffectsPlayers": false,
    "ConeDegrees": 40.0,
    "MaxDistance": 120.0,
    "TurnRate": 300.0,
    "EffectId": "MarkedTarget"
  }
}
```

### Typical Usage

```json
{
  "AutoGuidance": {
    "Enabled": true,
    "ConeDegrees": 25.0,
    "MaxDistance": 80.0,
    "TurnRate": 240.0
  }
}
```

---

## HyGuns.Settings.WallPenetration

Wall penetration configuration.

This block lives inside `HyGuns.Settings`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Enabled` | boolean | No | omitted | `true` or `false` |
| `Blocks` | number | No | omitted | How many blocks can be penetrated, must be `> 0` |
| `DamageReductionModifier` | number | No | omitted | Extra damage reduction modifier, must be `>= 0` |
| `DamageReductionDistance` | number | No | omitted | Added reduction distance factor, must be `> 0` |

### Full Example

```json
{
  "WallPenetration": {
    "Enabled": true,
    "Blocks": 2.0,
    "DamageReductionModifier": 0.25,
    "DamageReductionDistance": 0.5
  }
}
```

### Typical Usage

```json
{
  "WallPenetration": {
    "Enabled": true,
    "Blocks": 1.0,
    "DamageReductionModifier": 0.1,
    "DamageReductionDistance": 0.25
  }
}
```

---

## HyGuns.AmmoSettings

Main ammo item settings block.

This block is read from:

```json
"HyGuns": {
  "AmmoSettings": { ... }
}
```

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Family` | string or string[] | No | omitted | Ammo family id. If an array is used, the first value is taken |
| `WeaponClass` | string or string[] | No | omitted | Ammo weapon class. If an array is used, the first value is taken |
| `Icon` | string or string[] | No | omitted | Ammo HUD icon path relative to `Common/UI/Custom`, for example `"Ammo/Ammo_Pistol.png"`. If an array is used, the first value is taken |
| `SettingsOverrides` | object | No | omitted | Partial `HyGuns.Settings` override block applied when this ammo is used |
| `Interactions` | object | No | omitted | Ammo event interaction lists |
| `Piles` | object | No | omitted | Runtime-generated pile item settings |
| `AmmoBox` | object | No | omitted | Runtime-generated ammo box settings |

Also read from the item root:

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Quality` | string or string[] | No | omitted | Ammo quality id. If an array is used, the first value is taken |

### Full Example

```json
{
  "Quality": "Uncommon",
  "HyGuns": {
    "AmmoSettings": {
      "Family": "Bullet",
      "WeaponClass": "Rifle",
      "Icon": "Ammo/Ammo_Rifle.png",
      "SettingsOverrides": {
        "Projectiles": {
          "ProjectileId": "Projectile_Bullet_Incendiary",
          "ConfigId": "Incendiary",
          "Spread": 0.01,
          "Count": 1,
          "Damage": 10
        },
        "Fire": {
          "Cooldown": 0.25
        },
        "DamageModifier": {
          "Type": "MULTIPLY",
          "Value": 1.25
        }
      },
      "Interactions": {
        "EntityHit": [
          {
            "Type": "ApplyEffect",
            "EffectId": "Burning"
          }
        ],
        "BlockHit": [
          {
            "Type": "SpawnParticles",
            "ParticleSystemId": "Impact_Fire"
          }
        ],
        "Miss": [
          {
            "Type": "SpawnParticles",
            "ParticleSystemId": "Miss_Fire"
          }
        ]
      },
      "Piles": {
        "Generate": true,
        "Variants": [
          {
            "Id": "Small",
            "Categories": [
              "HyGuns.Items"
            ],
            "Model": "Blocks/Piles/Ammo/Pile_Ammo_Base_Small.blockymodel",
            "ModelTexture": "Blocks/Piles/Ammo/Ammo_Bullet_Base.png",
            "Icon": "Icons/ItemsGenerated/Pile_Ammo_Base_Small.png",
            "HitboxType": "Plant_Large",
            "Material": "Solid",
            "IconScale": 3.0,
            "Scale": 1.0,
            "Amount": 5
          }
        ]
      },
      "AmmoBox": {
        "Generate": true,
        "Categories": [
          "HyGuns.Furniture"
        ],
        "Model": "Blocks/AmmoBox/AmmoBox.blockymodel",
        "ModelTexture": "Blocks/AmmoBox/AmmoBox.png",
        "Icon": "Icons/ItemsGenerated/Ammo_Box_Tier_I.png",
        "HitboxType": "AmmoBox",
        "IconScale": 0.8,
        "RefillTime": 1.0,
        "RefillAmount": 5
      }
    }
  }
}
```

### Typical Usage

```json
{
  "Quality": "Rare",
  "HyGuns": {
    "AmmoSettings": {
      "Family": "Rocket",
      "WeaponClass": "Launcher",
      "Icon": "Ammo/Ammo_Rifle.png",
      "SettingsOverrides": {
        "Projectiles": {
          "ProjectileId": "Projectile_Rocket_Base",
          "ConfigId": "Rocket",
          "Damage": 24
        }
      }
    }
  }
}
```

---

## HyGuns.AmmoSettings.SettingsOverrides

Ammo-specific weapon override block.

This block uses the same structure as `HyGuns.Settings`, but it only overrides values while this ammo type is used.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `WeaponIcon` | string | No | omitted | Override weapon HUD icon path relative to `Common/UI/Custom`, for example `"Weapons/AK47.png"` |
| `DealLethalDamage` | boolean | No | omitted | Override lethal damage flag |
| `Ammo` | object | No | omitted | Override weapon ammo settings |
| `Fire` | object | No | omitted | Override fire settings |
| `Projectiles` | object | No | omitted | Override projectile settings |
| `DamageModifier` | object | No | omitted | Override final damage modifier |
| `DamageModifiers` | object | No | omitted | Override hit-part damage modifiers |
| `AutoGuidance` | object | No | omitted | Override guidance settings |
| `WallPenetration` | object | No | omitted | Override wall penetration settings |

### Full Example

```json
{
  "SettingsOverrides": {
    "WeaponIcon": "Weapons/AK47.png",
    "DealLethalDamage": true,
    "Ammo": {
      "ItemId": "Ammo_Bullet_Base_Incendiary",
      "Capacity": 20,
      "Reload": {
        "Time": 1.4,
        "Amount": 20
      }
    },
    "Fire": {
      "Cooldown": 0.3
    },
    "Projectiles": {
      "ConfigId": "Incendiary",
      "ProjectileId": "Projectile_Bullet_Incendiary",
      "Spread": 0.01,
      "Count": 1,
      "Damage": 12
    },
    "DamageModifier": {
      "Type": "MULTIPLY",
      "Value": 1.25
    },
    "DamageModifiers": {
      "Head": {
        "Type": "MULTIPLY",
        "Value": 1.75
      },
      "Body": {
        "Type": "MULTIPLY",
        "Value": 1.1
      },
      "*": {
        "Type": "MULTIPLY",
        "Value": 1.0
      }
    },
    "AutoGuidance": {
      "Enabled": true,
      "AffectsPlayers": true,
      "ConeDegrees": 30.0,
      "MaxDistance": 100.0,
      "TurnRate": 180.0,
      "EffectId": "MarkedTarget"
    },
    "WallPenetration": {
      "Enabled": true,
      "Blocks": 2.0,
      "DamageReductionModifier": 0.2,
      "DamageReductionDistance": 0.5
    }
  }
}
```

### Typical Usage

```json
{
  "SettingsOverrides": {
    "Projectiles": {
      "ProjectileId": "Projectile_Bullet_AP",
      "ConfigId": "ArmorPiercing",
      "Damage": 11
    },
    "WallPenetration": {
      "Enabled": true,
      "Blocks": 3.0,
      "DamageReductionModifier": 0.15,
      "DamageReductionDistance": 0.5
    }
  }
}
```

---

## HyGuns.AmmoSettings.Interactions

Ammo-specific interaction lists.

These interaction lists are appended into the ammo behavior flow when this ammo is used.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `EntityHit` | object[] | No | `[]` | Interactions triggered on entity hit |
| `BlockHit` | object[] | No | `[]` | Interactions triggered on block hit |
| `Miss` | object[] | No | `[]` | Interactions triggered on miss |

### Full Example

```json
{
  "Interactions": {
    "EntityHit": [
      {
        "Type": "ApplyEffect",
        "EffectId": "Burning"
      },
      {
        "Type": "DamageEntity",
        "Amount": 2
      }
    ],
    "BlockHit": [
      {
        "Type": "SpawnParticles",
        "ParticleSystemId": "Impact_Fire"
      }
    ],
    "Miss": [
      {
        "Type": "SpawnParticles",
        "ParticleSystemId": "Miss_Fire"
      }
    ]
  }
}
```

### Typical Usage

```json
{
  "Interactions": {
    "EntityHit": [
      {
        "Type": "ApplyEffect",
        "EffectId": "MarkedTarget"
      }
    ]
  }
}
```

---

## HyGuns.AmmoSettings.Piles

Runtime generation settings for ammo pile items and their drop lists.

If enabled, HyGuns generates:

- `Pile_{AmmoType}_{VariantId}` item ids
- matching drop list ids with the same id

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Generate` | boolean | No | `false` | Must be `true` to generate piles |
| `Variants` | object[] | No | `[]` | List of generated pile variants |

### Full Example

```json
{
  "Piles": {
    "Generate": true,
    "Variants": [
      {
        "Id": "Small",
        "Categories": [
          "HyGuns.Items"
        ],
        "Model": "Blocks/Piles/Ammo/Pile_Ammo_Base_Small.blockymodel",
        "ModelTexture": "Blocks/Piles/Ammo/Ammo_Bullet_Base.png",
        "Icon": "Icons/ItemsGenerated/Pile_Ammo_Base_Small.png",
        "HitboxType": "Plant_Large",
        "Material": "Solid",
        "IconScale": 3.0,
        "Scale": 1.0,
        "Amount": 5
      },
      {
        "Id": "Medium",
        "Categories": [
          "HyGuns.Items"
        ],
        "Model": "Blocks/Piles/Ammo/Pile_Ammo_Base_Medium.blockymodel",
        "ModelTexture": "Blocks/Piles/Ammo/Ammo_Bullet_Base.png",
        "Icon": "Icons/ItemsGenerated/Pile_Ammo_Base_Medium.png",
        "HitboxType": "Plant_Large",
        "Material": "Empty",
        "IconScale": 2.6,
        "Scale": 1.2,
        "Amount": 15
      }
    ]
  }
}
```

### Typical Usage

```json
{
  "Piles": {
    "Generate": true,
    "Variants": [
      {
        "Id": "Small",
        "Model": "Blocks/Piles/Ammo/Pile_Ammo_Base_Small.blockymodel",
        "ModelTexture": "Blocks/Piles/Ammo/Ammo_Bullet_Base.png",
        "Amount": 5
      }
    ]
  }
}
```

---

## HyGuns.AmmoSettings.Piles.Variants[]

One generated pile variant.

This block lives inside `HyGuns.AmmoSettings.Piles.Variants`.

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Id` | string | Yes | none | Variant id used in generated ids |
| `Categories` | string[] | No | generator fallback | Creative categories for the generated item |
| `Model` | string | Yes | none | Block model path |
| `ModelTexture` | string | Yes | none | Model texture path |
| `Icon` | string | No | generator fallback | Item icon path |
| `HitboxType` | string | No | generator fallback | Hitbox asset id |
| `Material` | string | No | `"Solid"` | `"Solid"` or `"Empty"` |
| `IconScale` | number | No | `3.0` | Item icon scale, must be `>= 0` |
| `Scale` | number | No | generator fallback | Model scale, must be `>= 0` |
| `Amount` | integer | Yes | none | Ammo amount represented by this pile, must be `> 0` |

### Full Example

```json
{
  "Id": "Huge",
  "Categories": [
    "HyGuns.Items",
    "HyGuns.Debug"
  ],
  "Model": "Blocks/Piles/Ammo/Pile_Ammo_Base_Huge.blockymodel",
  "ModelTexture": "Blocks/Piles/Ammo/Ammo_Bullet_Base.png",
  "Icon": "Icons/ItemsGenerated/Pile_Ammo_Base_Huge.png",
  "HitboxType": "Plant_Large",
  "Material": "Solid",
  "IconScale": 2.8,
  "Scale": 1.4,
  "Amount": 40
}
```

### Typical Usage

```json
{
  "Id": "Small",
  "Model": "Blocks/Piles/Ammo/Pile_Ammo_Base_Small.blockymodel",
  "ModelTexture": "Blocks/Piles/Ammo/Ammo_Bullet_Base.png",
  "Amount": 5
}
```

---

## HyGuns.AmmoSettings.AmmoBox

Runtime generation settings for a creative/operator ammo refill box.

If enabled, HyGuns generates:

- `AmmoBox_{AmmoType}` item id
- `Refill_AmmoBox_{AmmoType}` interaction id
- `Root_Use_AmmoBox_{AmmoType}` root interaction id

Behavior:

- the box is generated with `MaxStack = 1`
- the block uses `VariantRotation = "NESW"`
- on use it runs `Hyguns_SetAmmoType`
- if that succeeds it runs `Hyguns_SetAmmo` with `ToMax = true`

### Fields

| Field | Type | Required | Default | Accepted Values / Meaning |
|---|---|---:|---|---|
| `Generate` | boolean | No | `false` | Must be `true` to generate the box |
| `Categories` | string[] | No | `["HyGuns.Furniture"]` | Creative categories for the generated item |
| `Model` | string | Yes when enabled | none | Block model path |
| `ModelTexture` | string | Yes when enabled | none | Block model texture path |
| `Icon` | string | No | generator fallback | Item icon path |
| `HitboxType` | string | No | `"AmmoBox"` | Hitbox asset id |
| `IconScale` | number | No | `0.8` | Item icon scale, must be `>= 0` |
| `RefillTime` | number | Yes when enabled | none | Hold time in seconds, must be `> 0` |
| `RefillAmount` | integer | Yes when enabled | none | Stored config value, must be `> 0` |

### Full Example

```json
{
  "AmmoBox": {
    "Generate": true,
    "Categories": [
      "HyGuns.Furniture",
      "HyGuns.Debug"
    ],
    "Model": "Blocks/AmmoBox/AmmoBox.blockymodel",
    "ModelTexture": "Blocks/AmmoBox/AmmoBox.png",
    "Icon": "Icons/ItemsGenerated/Ammo_Box_Tier_I.png",
    "HitboxType": "AmmoBox",
    "IconScale": 0.8,
    "RefillTime": 1.0,
    "RefillAmount": 5
  }
}
```

### Typical Usage

```json
{
  "AmmoBox": {
    "Generate": true,
    "Categories": [
      "HyGuns.Furniture"
    ],
    "Model": "Blocks/AmmoBox/AmmoBox.blockymodel",
    "ModelTexture": "Blocks/AmmoBox/AmmoBox.png",
    "RefillTime": 1.0,
    "RefillAmount": 5
  }
}
```
