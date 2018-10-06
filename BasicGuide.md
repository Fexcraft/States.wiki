First make sure to have installed States [(Installation)](https://github.com/Fexcraft/States/wiki/Installation)

States follows a strict hierarchy of protection layers,
`Chunk -> District -> Municipality -> State`.<br>
Every "claimed" chunk is part of a District, every district is part of a Municipality, every Municipality is part of a State.

To create a Municipality use the following command:
```
/mun create <name...>
```
The command will also create a new district and claim the chunk you are standing on<br>
(by default that district is called "Center", and the ChunkType is changed "Municipial",<br>
as such only accessible by municipality council/mayor).

Remember the ID of the new district as you will need it to claim chunks, if you are unsure which it is, you can find it out by using `/dis info` while standing in the newly claimed chunk.

To claim chunks into your newly made "Municipality", you do assign them into a District.   
Municipalities themself do not "hold" chunks, but districts, and those districts hold the chunks.   
That means that in pure theory a municipality can sell a large piece of land by simply   
selling the district to another municipality, same goes with selling municipalities to other states.

The command to claim/assign chunks is:
```
/ck claim <district-id>
```
It will open up a GUI, with which you can even straight off claim multiple chunks,   
(remember the map is always facing north, not the player rotation/facing).   
To claim, simply do click the chunk on the map.

In case you claimed something wrong or want to assign chunks to another district   
use the `/ck reclaim <district-id>` command, remember though the districts have to be of the same Municipality.
Unclaiming chunks is not an Option in States, unless you are Admin/Operator.
- - - - -
# To be continued, someday.
- - - - -
## Make sure to setup a mailbox for wilderness! See [Mailboxes.](https://github.com/Fexcraft/States/wiki/Sign_Mailbox)
