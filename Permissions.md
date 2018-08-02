States is currently using an internal permissions system, only exception being the `states.external.admin` permission node which works with the Forge Permissions API.<br>
For the rest, check out this:
https://github.com/Fexcraft/States/blob/1.12.2/src/main/java/net/fexcraft/mod/states/util/StatesPermissions.java#L119

****
## Data bellow may be outdated.
`null` - means it's impossible or someone else's task<br>
`true` - means it's allowed or permitted<br>
`false` - means the opposite of the above

# Chunks
All tables are based on the [`ChunkType`](https://github.com/Fexcraft/States/blob/1.12.2/src/main/java/net/fexcraft/mod/states/api/ChunkType.java)

Be aware if it's written
- `Player` - it's meant if the player is the actual owner of the Chunk.
- `Company` - the company executive
- `District` - the district manager
- `Municipality` - the mayor of the municipality
- `State` - either a council member or the leader

unless otherwise stated.

## Table of access to the `sell` and `set` function of a Chunk.

| Chunk Type | Player | Company | District | Municipality | State |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| NORMAL | `null` | `null` | `true` | `true` | `null` |
| PUBLIC | `null` | `null` | `true` | `true` | `true` |
| PRIVATE | `true` | `null` | `false` | `true` | `true` |
| COMPANY | `null` | `true` | `false` | `false` | `true` |
| DISTRICT | `null` | `null` | `true` | `true` | `true` |
| MUNICIPAL | `null` | `null` | `false` | `true` | `true` |
| STATE OWNED | `null` | `null` | `false` | `false` | `true` |

## Table of access to the `link` and `whitelist` function of a Chunk.

| Chunk Type | Player | Company | District | Municipality | State |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| NORMAL | `null` | `null` | `true` | `true` | `true` |
| PUBLIC | `null` | `null` | `null` | `null` | `null` |
| PRIVATE | `true` | `null` | `false` | `true` | `false` |
| COMPANY | `null` | `true` | `false` | `false` | `false` |
| DISTRICT | `null` | `null` | `true` | `true` | `false` |
| MUNICIPAL | `null` | `null` | `false` | `true` | `false` |
| STATE OWNED | `null` | `null` | `false` | `false` | `true` |