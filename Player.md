```yml
# Data Overview
DataType: Player
Type: Player Data Container
Command: none
Save Location: ./<world>/states/players/<here>.json
```
_States_ Mod appends a custom Forge "Capability" to every player Entity.    
It is to store essential data needed for a player to interact with States    
and in effect, with the **World**.

Among other it does store the following data:
- a link to the FSMM [[Account]] Object
- a link to the [[Municipality]] the player is part of
- custom nickname and color (if present)

A custom nick that will be displayed in chat can be created using the `/nick` command!    
Admins can use that command also to change other player's nicks or reset them.    