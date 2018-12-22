# Introduction
AsukaRPG have to different format to config item's setup.  
Which is `Asuka` and `Kycraft` format,  
Be advised that using `Kycraft` format `may not` support some features.  
So if you encountered any issue like that, make sure you do using `Asuka` format.  

# Basic Structure
The following instruction is base on `Asuka`, if `Kycraft` is support it.  
It will also show out.

## Tree structure
```yml
# AsukaRPG
AsukaRPG:
  [Here_Is_Unique_ItemKey]:
    [Key_A]: [Value_A]
    [Key_B]: [Value_B]
    ...
    [Key_N]: [Value_N]
  [Here_Is_Unique_ItemKey_2]:
    [Key_A]: [Value_A]
    [Key_B]: [Value_B]
    ...
    [Key_N]: [Value_N]
# Kycraft
CustomCrafterEx:
  [Here_Is_DisplayName]:
    [Key_A]: [Value_A]
    [Key_B]: [Value_B]
    ...
    [Key_N]: [Value_N]
  [Here_Is_DisplayName_2]:
    [Key_A]: [Value_A]
    [Key_B]: [Value_B]
    ...
    [Key_N]: [Value_N]
```
## ItemKey (Required)
This is a unique key name for plugin to recognize it in game.
It's `required` field must have value,  
or plugin will throw out `ItemConfigException` to abort this config to load into memory.  
`Asuka` ItemKey is already define under node `AsukaRPG`.  
`Kycraft` ItemKey is define under node `CustomCrafterEx` with `ItemDisplayName` key.  

## DisplayName (Asuka Optional, Kycraft Required)
Support color character [`§`](https://minecraft.gamepedia.com/Formatting_codes).  
`Asuka` defined under node `AsukaRPG` with `DisplayName` key.  
`Kycraft` is already defined under node `CustomCrafterEx`.  
Be noticed that, under `Kycraft` config, this is key should also contain a unique value.  
If you provide duplicated value in same config file, plugin may not produce the right item.

## ItemID (Required)
This is a string to define a item's icon and material in game.
Support item name string (ex. stone or leather_helmet) or direct id (and sub id if needed).
```yml
  ItemID: 'stone:0'
  ItemID: '1'
  ItemID: '1:1'
```
### About Color
Support color character [`§`](https://minecraft.gamepedia.com/Formatting_codes).  
`Asuka` has it's [own key(ItemColor)](https://github.com/jackey8616/AsukaRPG/wiki/Configuration:-Item#itemcolor-optional) to define item color like leather or wool.  
But `Kycraft` define color with ItemID.  
Be noticed that `Kycraft` item color only work on `LEATHER_[HELMET/CHESTPLATE/LEGGING/BOOTS]`  
```yml
  ItemID: 'id:color_R,color_G,color_B'
```

## ItemColor (Optional)
Support color character [`§`](https://minecraft.gamepedia.com/Formatting_codes).  
This key only effect at `Asuka` config with colorable items.
Like `LEATHER` or `WOOL`.
```yml
  Colors:
    R: 0-255
    G: 0-255
    B: 0-255
```

## ItemRecipe (Optional)
This is craft recipe of item.
In `Kycraft` is called `Material`.  
You can only make one recipe for certain item.

```yml
  ItemRecipe:
  - [id:sub_id] [display name] [quantity]
  - [id:sub_id] 0 [quantity]
  - [id:sub_id] 
```

## ItemLore (Optional)
Support color character [`§`](https://minecraft.gamepedia.com/Formatting_codes).  
In `Kycraft` is called `ItemLores`.  
```yml
  ItemLore:
  - First line.
  - Second line.
  - ...
  - Last Line.
```

## ItemEnchant (Optional)
Add [Minecraft vanilla enchantments](https://minecraft.gamepedia.com/Enchanting).
In `Kycraft` is called `Enchants`.
```yml
  ItemEnchant:
  - [Enchant Name] [Level]
```

Here is available value to use.
```
PROTECTION_ENVIRONMENTAL
PROTECTION_EXPLOSIONS
PROTECTION_PROJECTILE
PROTECTION_FIRE
PROTECTION_FALL
ARROW_INFINITE
ARROW_DAMAGE
ARROW_FIRE
ARROW_KNOCKBACK
DAMAGE_UNDEAD
DAMAGE_ALL
DAMAGE_ARTHROPODS
OXYGEN
DURABILITY
LOOT_BONUS_BLOCKS
LOOT_BONUS_MOBS
SILK_TOUCH
WATER_WORKER
DIG_SPEED
KNOCKBACK
FIRE_ASPECT
```

## ItemExEnchant (Optional)
This is Extra Enchant defined by `Kycraft`, and `Asuka` rewrote its implementation logic.
Under `Kycraft` is called `SpecialEffects`.
```
  ItemExEnchant:
  - [ExEnchant Name] [argument 0] [argument 1]
```

ExEnchant may have two argument to define `ability` and `effect value`.  
Not every ExEnchants have two argument, before use it.  
Be sure you know what each ExEnchant represents.

```
Weapon (Only effect when held item)
RESTORED_HP_HIT X Y : X% restore Y point health when hit.
RESTORED_HP_P_HIT X Y : X% restore Y% health when hit.
RESTORED_HP_VAMPIRE X Y : X% restore Y% health from enemy entity when hit.
HIT_FLY_HIT X : X% let enemy entity fly up when hit.
       
Amor (Only effect when equip)
REDUCE_DAMAGE X : reduce X point damage when get hit.
REDUCE_DAMAGE_P X : reduce X% damage when get hit.
RESTORED_HP X Y : X% recover Y point health when get hit.
RESTORED_HP_P X Y : X% recover Y% health when get hit.
REBOUND_DAMAGE X Y : X% rebound Y point damage when get hit.
REBOUND_DAMAGE_P X Y : X% rebound Y% damage when get hit.
REMOVAL_DAMAGE X : X% block damage when get hit.
```

## Quantity (Optional)
Effect at crafting result.  
Default is `1`.

## Unbreakable (Optional)
Effect item will break or not.  
Default is `false`.

## HideEnchants (Optional)
Effect item will hide it's enchant information or not.  
Default is `false`.