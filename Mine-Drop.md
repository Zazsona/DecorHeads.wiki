## About
Heads with this source type can drop whenever a player breaks a block, using Fortune enchantments can even increase the number dropped!  
Players in Creative Mode will not drop heads when breaking blocks.

## Specification
Source Type Key: `MINE_DROP`  
Required Permissions: `decorheads.dropheads`  

## Example
```
  myhead:
    name: My Head
    texture: eyJ0ZXh0dXJlcyI6eyJTS0lOI...
    sources:
      my-drop-source:
        source-type: MINE_DROP
        drop-rate: 50
```

## Required Filters

### Drop Rate
Tag: `drop-rate`  
Description: Sets the drop rate (as a percentage) for the head to drop. Supports decimal values.  
Example: `drop-rate: 1.5`

## Optional Filters

### Blocks
Tag: `blocks`  
Description: Sets the blocks that need to be broken for a head to drop. Leave empty for all blocks.  
Example:
```
blocks:
- Dirt
- Gravel
- Sand
```

***
### Tools
Tag: `tools`  
Description: Sets the tools / items the player must use to break the block for a head to drop. Any item can be used here, including blocks.
Example:
```
tools:
- Iron_Axe
- Wooden_Axe
- Oak_Planks
```

***
### Biomes
Tag: `biomes`  
Description: Sets the biomes the block must be broken in for a head to drop.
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
Description: Sets the weather the block must be in for a head to drop.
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
Description: Sets the worlds the block must be in for a head to drop. These are identified by level name (normally the same as the folder and case-sensitive)  
Example:
```
worlds:
- world
- world_nether
- world_the_end
```
