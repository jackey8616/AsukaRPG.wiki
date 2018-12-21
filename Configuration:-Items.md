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
This is a string support color character [`§`](https://minecraft.gamepedia.com/Formatting_codes) shows in game.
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
`Asuka` has it's [own key(ItemColor)](https://github.com/jackey8616/AsukaRPG/wiki/Configuration:-Items#itemcolor-optional) to define item color like leather or wool.  
But `Kycraft` define color with ItemID.  
Be noticed that `Kycraft` item color only work on `LEATHER_[HELMET/CHESTPLATE/LEGGING/BOOTS]`  
```yml
  ItemID: 'id:color_R,color_G,color_B'
```

## ItemColor (Optional)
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
You can only make one recipe for certain item.

### Asuka
```yml
  ItemRecipe:
  - 
```
### Kycraft
Under `Kycraft` is called `Materials`.
```yml
```