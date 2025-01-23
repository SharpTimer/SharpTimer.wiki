# Player Commands
- `!replaypb` - replay your last pb
- `!replay(sr)` - replay server map record
- `!replaytop [1-10]` - replay a top 10 server map record
- `!replayb(onus) [rank] [bonus]` - replay a top 10 server bonus record
- `!replayb(onus)pb [bonus]` - replay your bonus pb
- `!stop(replay)` - stop the current replay
- `!(st)help` - prints all commands for the player
- `!hud` - toggle the timer hud
- `!keys` - toggle the hud keys
- `!sounds` - toggle sounds
- `!jumpstats` - toggle jumpstats
- `!hideweapon` - hides player weapon
- `!fov [x]` - sets fov
- `!wr` - prints top 10 world records for global servers
- `!replaywr [1-10]` - replays specified world record
- `!gpoints` - prints top 10 global points
- `!(m)top` - prints top 10 players on map
- `!points`/`!top10` - prints top points
- `!topbonus`/`!btop` [bonus] - prints top 10 players on bonus
- `!rank` - prints player rank
- `!sr` - prints server record on map
- `!(r)b [bonus]` - teleports you to bonus start
- `!startpos`/`!setresp`/`!ssp` - save custom respawn point within start zone
- `!stage [stage]` - teleports you to a stage
- `!r` - teleports you to start
- `!end` - teleports you to end
- `!noclip`/`!nc` - noclip
- `!style(s) [int or style]` - sets/lists styles
- `!rs` - restart current stage
- `!timer` - toggle timer
- `!stver` - prints sharptimer version
- `!goto [name]` - teleports you to player
- `!cp`/`!saveloc` - set checkpoint
- `!tp`/`!loadloc` - teleport to most recent checkpoint
- `!prevcp`/`!prevloc` - teleport to previous checkpoint
- `!nextcp`/`!nextloc` - teleport to next checkpoint

# Admin Commands
## @css/root
- `!importpoints` - convert all map records in db into points
- `!resetpoints` - wipe all points
- `!jsontodatabase` - convert legacy json records to database records

## @css/cheats
- `!adminnc`/`!adminnoclip` - admin noclip that allows you to noclip with timer (useful for creating zones)
- `!fakezones` - display fake zoning menu
- `!addbonusrespawnpos` - fake bonus respawnpos tool
- `!addbonusstartzone` - fake bonus startzone tool
- `!addbonusendzone` - fake bonus endzone tool
- `!savebonuszones [bonusX]` - save fake bonus
- `!reloadzones` - reloads zones