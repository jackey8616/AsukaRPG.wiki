# Introduction
AsukaRPG have to different format to config item's setup.  
Which is `Asuka` and `Kycraft` format,  
Be advised that using `Kycraft` format `may not` support some features.  
So if you encountered any issue like that, make sure you do using `Asuka` format.  

# Basic Structure
A very basic configuration of an item is like below.
## Asuka
```yml
AsukaRPG:
  ItemAsukaTestKey: # <-- ItemKey name is required.
    DisplayName: ItemAsukaTestName # <-- 
    ItemID: stone:0
    ItemRecipe:
    - stone:0 ItemAsukaTestName
```

## Kycraft
```yml
```