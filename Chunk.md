A `Chunk` is kind of the "base" unit in `States`. Districts consist of Chunks, Municipalities consist of Districts, and States consist of Municipalities, as such, Chunks being the Root.<br>
States does append a custom data compound (custom forge capabilities) to every (Vanilla-)Chunk which does get loaded into the World.

With chunks you can:
- a chunk can be claimed, beware though that there are no means for a normal player to `unclaim`, once claimed, a chunk remains claimed, you can "reclaim" them into another district though, implying the district has the same municipality.
- a chunk can be temporarily claimed, that means if you claim it, it will be accessible for 1 day, after that period it unclaims automatically, temporary claimed chunk are also limited to specific block levels (configurable) so that people cannot exploit it to mine/etc. (temporary claims can be disabled in config, and are disabled if wilderness isn't protected), a temporary claim costs 10% of the chunk's price!
- chunks can be bought and sold! (who can and who cannot depends on the buyers permissions / district settings)
- < it is planned to make chunks rentable >
- chunk can be linked to each other! Changes to the main chunk the others been linked to will apply to the linked chunks, such as change of the owner or chunk type
- chunks have a `whitelist` of which players (eventually [Companies](https://github.com/Fexcraft/States/wiki/Company)) can access it.
- chunks can be force-loaded, for a by the server specified fee (the municipality has to pay it)
- **chunks are taxable**, the tax is either the default district tax, or a custom tax (set by district manager/municipality mayor)
- chunks have various **Types** (see bellow)
- a chunk can be owned by any of the `Types`, this also includes player or company owned chunks!

## Chunk Types
As of now they are:
- NORMAL - accessible by municipality members (default state)
- PUBLIC - accessible by anyone
- PRIVATE - accessible by the owner/whitelist
- COMPANY - accessible by the company (members/employees)
- DISTRICT - accessible by the district manager / municipality council / state council
- MUNICIPALITY - accessible by the municipality council / state council
- STATEOWNED - accessible by the state council
(See: [ChunkTypes](https://github.com/Fexcraft/States/blob/1.12.2/src/main/java/net/fexcraft/mod/states/api/ChunkType.java))

## Command
The default command to manage chunks and get their info is `/ck`.
Information on how to use it you can figure out in-game by using it!