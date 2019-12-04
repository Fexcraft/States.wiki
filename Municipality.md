```yml
# Data Overview
DataType: Municipality
Type: Protection Layer
Command: /mun
Save Location: ./<world>/states/municipalities/<here>.json
```
_Municipalities_ are the third protection layer of _States_.    
A [[District]] consist of [[Chunk]]s, and [[Municipality]]/ies consits of Districts,    
and [[State]]s consist of Municipalities. Municipalities are the most essential.    

The _States_ Mod for convenience and organization of Municipalities    
holds chunks in Districts, Districts are a compound of chunks.    

A municipality can:
- `be bought & sold` - you can sell municipalities to other states that border it    
- `have citizen` - a municipality is a place to gather players
- `tax citizen` - you can tax your citizens, and kick them of they can't pay
- `tax chunks` - you can tax your citizen's properties, either a default tax    
rate set by the server, a custom district rate, or a custom chunk tax
- `be a capital` - a municipality can be the capital of a state

A Municipality in _States_ Mod will gain new Titles the more Citizen it has,    
and also gain a higher limit of how many districts it can create, and    
most essentially also have a higher chunk claim limit.     
The Chunk limit is `citizen amount * chunk-per-citizen `, it is a server config.

Every Municipality Holds it's own [[RuleSet]]!

## Municipality Types
These are the default ones, but you can create your own on your server!    
(in order: title, citizens, districts)    
```yml
- Hamlet,             0-7,   1
- Village,           8-15,   2
- Small Town,       16-23,   3
- Town,             24-31,   4
- Large Town,       32-39,   6
- City,             40-59,   8
- Large City,      60-119,  10
- Metropolis,     120-159,  12
- <name pending>,    120+,  16
```

(See: [MunicipalityType.class](https://github.com/Fexcraft/States/blob/1.12.2/src/main/java/net/fexcraft/mod/states/data/MunicipalityType.java))

## Command
The default command to manage municipalities and get their info is `/mun`.
Information on how to use it you can find out in-game by using it!