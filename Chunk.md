```yml
# Data Overview
DataType: Chunk
Type: Protection Layer
Command: /ck
Save Location: ./<world>/states/chunks/<region>/<here>.json
```
_Chunks_ are the "base" unit of _States_. [[District]]s consist of Chunks,    
[[Municipality]]/ies consits of Districts, and [[State]]s consist of Municipalities.    
Chunks are the root.

The _States_ Mod appends custom ForgeCapabilities to every (vanilla) chunk    
which does get loaded into the world.

A chunk can be:
 - `claimed`, beware though, chunks in states cannot be unclaimed (unless admin)    
once claimed, the chunk remains claimed, you can although "reclaim" it into another    
district - it must be of the same municipality though
- `temporary claimed`, a temporary claim costs 10% of the chunks claim price and    
is automatically unclaimed the next day, for grief prevention or exploits it gives    
only access to a specific block level - configured in config    
temporary claims are useful if you want - for example - to build roads to places    
which are a distance a part, which is unclaimed/wilderness
- `bought & sold`
- _`renting is planned`_
- `linked` - chunks cann be linked to other chunks, if the "core" chunk's owner    
changes, so does the owner of the linked chunks, same goes with tax and other
- `have a whitelist` - you can list which players (eventually [[Company]]/ies)    
can have access to your chunk (break/place/interact with blocks)
- `force-loaded` - chunks can be force-loaded for a by the server specified fee    
(the municipality has to pay it, and the server config can set a max per municipality)
- `taxed` - chunks are taxable, the tax is either dependent on the district's    
tax settings, or a custom tax for the specific chunk can be set    
(by district manager or municipality mayor)
- `type changed` - chunks have various types, see bellow, a chunk can be owned by    
any of the _Protection Layers_, by Players, or Companies.

## Chunk Types
As of now they are:
- `NORMAL`
  - accessible by municipality members (default chunk type)
  - when `interact only` is true, municipality members can only interact with blocks
- `PUBLIC`
  - accessible by anyone
  - when `interact only` is true, blocks can be only interacted with
- `PRIVATE`
  - accessible by the owner and/or whitelist
  - when `allow interact` is true, municipality members can interact with blocks
- `COMPANY`
  - accessible by the company (members/employees)
  - when `allow interact` is true, any one can interact with blocks
- `DISTRICT`
  - accessible by the district manager / municipality council / state council
  - when `allow interact` is true, municipality members can interact with blocks
- `MUNICIPALITY`
  - accessible by the municipality council / state council
  - when `allow interact` is true, municipality members can interact with blocks
- `STATEOWNED`
  - accessible by the state council
  - when `allow interact` is true, state members can interact with blocks
- `STATEPUBLIC`
  - accessible by any state member
  - when `interact only` is true, statemembers can only interact with blocks

(See: [ChunkType.class](https://github.com/Fexcraft/States/blob/1.12.2/src/main/java/net/fexcraft/mod/states/data/ChunkType.java))

## Command
The default command to manage chunks and get their info is `/ck`.    
Information on how to use it you can find out in-game by using it!