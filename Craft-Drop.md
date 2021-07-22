## About
Heads with this source type drop as a by-product when players craft items in their inventory, or using a crafting table.

## Specification
Source Type Key: `CRAFT_DROP`  
Required Permissions: `decorheads.dropheads`  

## Example
```
  myhead:
    name: My Head
    texture: eyJ0ZXh0dXJlcyI6eyJTS0lOI...
    sources:
      my-drop-source:
        source-type: CRAFT_DROP
        drop-rate: 50
```

## Required Filters

### Drop Rate
Tag: `drop-rate`  
Description: Sets the drop rate (as a percentage) for the head to drop. Supports decimal values.  
Example: `drop-rate: 1.5`

## Optional Filters

### Recipe Results
Tag: `recipe-results`  
Description: Sets the resulting item that needs to be crafted for a head to drop  
Example:
```
recipe-results:
- OAK_PLANKS
- OAK_STAIRS
- OAK_SLAB
```
***
### Biomes
Tag: `biomes`  
Description: Sets the biomes crafting must be done in for a head to drop.
Example:
```
biomes:
- Desert
- Desert_Hills
- Desert_Lakes
```
***
### Weather
Tag: `weather`  
Description: Sets the weather crafting must be done in for a head to drop.
Example:
```
weather:
- CLEAR
- RAIN
- THUNDER
- SNOW
```
***
### Worlds
Tag: `worlds`  
Description: Sets the worlds crafting must be done in for a head to drop. These are identified by level name (normally the same as the folder and case-sensitive)  
Example:
```
worlds:
- world
- world_nether
- world_the_end
```
