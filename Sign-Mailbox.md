Mailboxes are a new feature in States added in version `1.3.0` replacing the old "mail" system.

Every State, Municipality, District or Player can have a mailbox, or rather, they should.   
A Mailbox is setup as simple as that:
1. Place a sign on a Block which can hold an inventory, it must not be a chest.
  (note: in States 1.4.0 a block with inventory is no longer required!)
2. Write this on the sign:
```
[st-mailbox]
<type> (can be "state", "municipality" or "district")


```
or for a player mailbox:
```
[st-mailbox]
player
<playername>

```
3. As next right-click the sign, if all gone well it should have changed the top text into `[Mailbox]`
4. You can check if changes applied via `/dis info`, `/mun info` or `/st info` respectively,   
for players it is accessed via the `/mail` command.
5. That's all!
- - - - - -
## Note
You should setup at least one mailbox for "wilderness" (and preferably per-state/per-municipality),   
as any mail which couldn't be delivered elsewhere will fallback there.   
For doing that, setup a mailbox in the wilderness, or place a mailbox anywhere in the world   
and set as `type` (see above) either "central" or "fallback".
## Note 2
You may want to connect hoppers or (modded) pipes to a mailbox to prevent mail not getting delivered due to the box beign full!    
**SIDE NOTE: Not Required anymore in States 1.4.0!**
## Note 3
See https://youtu.be/Sl-Ixy4u9H4