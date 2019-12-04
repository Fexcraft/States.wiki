```yml
# Data Overview
DataType: District
Type: Protection Layer
Command: /dis
Save Location: ./<world>/states/districts/<here>.json
```
_Districts_ are the second protection layer of _States_.    
A [[District]] consist of [[Chunk]]s, and [[Municipality]]/ies consits of Districts,    
and [[State]]s consist of Municipalities. Districts are also essential.    

The _States_ Mod for convenience and organization of Municipalities    
holds chunks in Districts, Districts are a compound of chunks.    

A district can:
- `be bought & sold` - you can sell districts to other municipalities that border it    
- `be taxed` - chunk tax can be set per-district, and eventually set custom tax for    
specific chunks (e.g. linked chunks on which a factory stands)
- `have the type changed` - districts can have various types (see bellow)
- `have custom chunk prices` - overrides the global chunk price
- ~~other things I forgot~~

District types will get essential once [[Company]]/ies get implemented.    
So for example a company of the "indutrial" type cannot buy chunks in    
"residental" or "commercial"-type districts.

Every District Holds it's own [[RuleSet]]!

## District Attributes
- `HOUSING`,
- `COMMERCE`,
- `INDUSTRY`,
- `CULTIVATION`,
- `EXPLOITATION`;

## District Types
Currently default are:
- `WILDERNESS` - attribute-less
- `AGRICULTURAL` - _cultivation_
- `MINERAL` - _industry, exploitation_
- `VILLAGE` - _housing, cultivation_
- `RESIDENTAL` - _housing, commerce_
- `COMMERCIAL` - _commerce, cultivation_
- `INDUSTRIAL` - _industry_
- `WASTELAND` - _exploitation_
- `MUNICIPIAL` - _housing, commerce_

(See: [DistrictType.class](https://github.com/Fexcraft/States/blob/1.12.2/src/main/java/net/fexcraft/mod/states/data/DistrictType.java))

## Command
The default command to manage districts and get their info is `/dis`.     
Information on how to use it you can find out in-game by using it!