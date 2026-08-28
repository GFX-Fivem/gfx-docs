# GFX Racing

Player-created street races: a corona you drive into to join, owner-managed lobbies, laps and circuits, server-checked vehicle rules, routes drawn on the map or driven for real height, solo time trials with a ghost car, and track codes that let a route leave the server it was drawn on.

**[Get it on gfxscripts.com](https://gfxscripts.com/package/5706043)**

---

## Info

| Key | Value |
|-----|-------|
| **Resource name** | `gfx-racing` |
| **Version** | `2.1.0` |
| **Frameworks** | ESX / QBCore / Standalone (detected via `gfx-lib`) |
| **Database** | MySQL (oxmysql / ghmattimysql / mysql-async, via `gfx-lib`) |
| **Lua version** | 5.4 |
| **Sides** | Client + Server |
| **NUI** | Yes |
| **Escrow** | Yes — `config.lua`, `server/server-config.lua`, `client/client_open.lua`, `sql.sql` and `*.md` ship readable; the race/route/time-trial logic is escrowed |

---

## Dependencies

| Dependency | Purpose |
|------------|---------|
| **gfx-lib** | The only dependency. Framework/inventory/money/database detection, admin/job permission checks, item registration and player identity — nothing in this resource talks to `es_extended`/`qb-core` directly |
| `/assetpacks` | FiveM's built-in asset-pack system, declared as a manifest dependency; nothing to install |

There is **no ox_lib requirement**. The old `Config.Framework` / `Config.Database` / `Config.ImageType` settings that had to be kept in step with the server by hand are gone — the bridge detects all of it.

---

## Installation

### 1. Import the SQL tables (optional)

The resource creates all four tables itself on first start. `sql.sql` is included so an owner can read the schema before buying, or create the tables by hand — every statement is `IF NOT EXISTS`, so importing it against a live database is safe.

```sql
-- gfx_racing         -- per-player stats: routes, race history, win/lose, distance, favourite car, photo
-- races              -- active/scheduled race definitions: owner, reward, route, players, start time
-- gfx_racing_refunds -- a prize that couldn't be handed back because the owner was offline; paid on next login
-- gfx_racing_times   -- time-trial records, keyed by (routehash, identifier), with the ghost recording
```

See `sql.sql` in the resource root for the full column list.

### 2. Copy files

Place the `gfx-racing` folder into your `resources` directory.

### 3. server.cfg

```cfg
ensure gfx-lib
ensure gfx-racing
```

`gfx-lib` must start first.

### 4. Configure

Edit `config.lua` for race rules, the start corona, checkpoint lights, vehicle rules and text strings. Edit `server/server-config.lua` only if you use a custom Discord bot token path — the player-photo source itself now comes from `gfx-lib`, nothing in this resource reads `SERVERCONFIG.DISCORDTOKEN` any more.

---

## Configuration

All configuration is in `config.lua`.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Config.Debug` | boolean | `false` | Debug prints. Ships `false` for release; re-enable on a live server without a rebuild with `setr gfx-racing_dev 1` |
| `Config.ServerName` | string | `"GFX"` | Shown in the menu headings |
| `Config.Notify` | `fun(source, message)\|nil` | `nil` | Custom notification hook. Leave `nil` to use the script's own NUI toast |
| `Config.Usecommand` | boolean | `true` | Enables the `/race` command to open the UI |
| `Config.Usekey` | boolean | `true` | Enables the rebindable keybind (FiveM key settings) to open the UI |
| `Config.PlayerWaitTime` | number | `0.5` | Grace period between a race being called and the countdown, in minutes |
| `Config.MinPlayersForStart` | number | `2` | Below this the race is cancelled and the prize refunded |
| `Config.MaxPlayersPerRace` | number | `32` | Maximum entrants per race |
| `Config.VehicleCollision` | boolean | `true` | Default for the per-race ghost toggle. `true` = racers pass through each other. **Applies between racers only** — anyone outside the race is always solid, so a police PIT still connects |
| `Config.MaxLaps` | number | `20` | Ceiling on laps a creator may set. 1 lap = a sprint from first checkpoint to last; more turns the route into a circuit |
| `Config.ShowPlayerNamesInRace` | boolean | `true` | Draws name tags above other racers during a race |
| `Config.MinRaceDelay` | number | `1` | Minimum minutes ahead a race may be scheduled |
| `Config.MaxRaceDelay` | number | `1440` | Maximum minutes ahead a race may be scheduled (24 hours) |
| `Config.MinReward` | number | `0` | Minimum prize, enforced server-side |
| `Config.MaxReward` | number | `1000000` | Maximum prize, enforced server-side |
| `Config.RaceLifetime` | number | `3600` | Seconds a started race is kept in memory before the server forgets it |
| `Config.CreateCooldown` | number | `3000` | Milliseconds between two race/route creations from the same player |
| `Config.CreatePermission.mode` | string | `"everyone"` | Who may create a race: `"everyone"`, `"job"` (see `.jobs`), or `"admin"` (via `gfx-lib`'s `IsPlayerAdmin`, which also answers for Qbox/txAdmin through the ACE principal). Joining is never gated — this is only about who may put one on |
| `Config.CreatePermission.jobs` | table | `{ 'mechanic' }` | Job names allowed to create a race when `mode = 'job'` |
| `Config.CreatePermission.adminGroups` | table | `{ 'admin', 'god', 'superadmin' }` | Admin groups allowed to create a race when `mode = 'admin'` |
| `Config.VehicleRules.enabled` | boolean | `true` | Turns on server-side vehicle-type checks for race entry |
| `Config.VehicleRules.types` | table | cars/bikes/bicycles/quads/boats/helis/planes | What a creator may pick from and its menu label. Checked server-side with `GetVehicleType`/`GetEntityModel` (not the client-only `GetVehicleClass`), so a modified client can't lie about what it's driving |
| `Config.VehicleRules.blacklist` | table | `{}` | Spawn names never allowed in a race, regardless of the type picked |
| `Config.MaximumRouteCount` | number | `200` | Maximum checkpoints in a single route |
| `Config.MinimumRouteCountForAddRoute` | number | `5` | Minimum checkpoints required to save a route |
| `Config.MaxSavedRoutes` | number | `50` | Routes one player may keep saved |
| `Config.MaxRaceDistance` | number | `50` | Ceiling (miles) on the distance a client may claim to have driven in one race, before it lands on the lifetime distance leaderboard |
| `Config.StartCorona.enabled` | boolean | `true` | GTA:Online-style corona at the start of every joinable race — drive in and press E to join, no menu |
| `Config.StartCorona.type` | number | `1` | Marker type (`1` = vertical cylinder) |
| `Config.StartCorona.radius` | number | `6.0` | Corona radius |
| `Config.StartCorona.height` | number | `3.0` | Corona height |
| `Config.StartCorona.color` | vector4 | `(255,200,0,120)` | Corona colour/alpha |
| `Config.StartCorona.drawDistance` | number | `150.0` | Distance the corona starts rendering |
| `Config.StartCorona.interactDistance` | number | `6.0` | Distance the join prompt appears |
| `Config.StartCorona.bobUpAndDown` | boolean | `false` | Bob animation |
| `Config.StartCorona.faceCamera` | boolean | `false` | Face-camera animation |
| `Config.StartCorona.rotate` | boolean | `false` | Rotate animation |
| `Config.StartCorona.blipSprite` | number\|false | `38` | Map blip sprite for the corona; `false` for no blip |
| `Config.StartCorona.blipColour` | number | `5` | Map blip colour (5 = yellow) |
| `Config.StartCorona.blipScale` | number | `0.9` | Map blip scale |
| `Config.CheckpointLights.enabled` | boolean | `true` | Lights checkpoints after dark so they're visible at night |
| `Config.CheckpointLights.fromHour` | number | `20` | Hour lights switch on |
| `Config.CheckpointLights.toHour` | number | `6` | Hour lights switch off |
| `Config.CheckpointLights.color` | vector3 | `(255,60,90)` | Checkpoint light colour |
| `Config.CheckpointLights.range` | number | `14.0` | Light range |
| `Config.CheckpointLights.intensity` | number | `3.0` | Light intensity |
| `Config.CheckpointLights.nightAlpha` | number | `255` | Marker opacity at night |
| `Config.MarkerSettings.finishStartMarker` | table | type 4, white | Marker drawn at the last checkpoint |
| `Config.MarkerSettings.routeMarker` | table | type 2, red | Marker drawn at every other checkpoint |
| `Config.Texts` | table | see `config.lua` | Every UI/notification string, plus `Texts.openui = { key, text, command, item }` — the keybind key, keybind label, `/race` command name, and the usable item that opens the menu (`item = false` disables item-opening) |

---

## Exports

**This resource has no exports.** There is no `exports('...')` anywhere in `client/` or `server/` — every interaction goes through NUI callbacks and the net events listed below. If you need to hook into races from another resource, use the net events (e.g. listen for `gfx-racing-FinishRace` server-side) rather than looking for an export.

---

## Events

All events below are internal to the resource's own client↔server/NUI communication; none are documented as a public integration API.

### Server → Client

| Event | Description |
|-------|-------------|
| `gfx-racing:client:OpenNui` / `gfx-racing:updatenui` | Opens/refreshes the NUI with the player's data, active races, leaderboard, favourite car and bank balance |
| `gfx-racing-client:CreateRace` | Announces a newly created race to everyone (NUI list + toast) |
| `gfx-racing-client:RefreshActiveRaces` | Pushes the current active-races list to the NUI |
| `gfx-racing:StartRace` | Starts the race sequence for an entrant (prep, countdown, go) |
| `gfx-racing:Client:FinishRace` | Tells the client its final rank |
| `gfx-racing:SetRaceLeaderBoard` | Updates the in-race leaderboard overlay |
| `gfx-racing:SetMarker` | Sets a GPS waypoint at the race's first checkpoint |
| `gfx-racing:UpdateRacers` | Removes a player from the active racers/ghost list |
| `gfx-racing:RemoveRacing` | Removes a race entry from the NUI (cancelled/finished/expired) |
| `gfx-racing:AbortRace` | Pulls a player out of a race with a reason (kicked, cancelled, not enough racers) |
| `gfx-racing:notify` | In-UI toast notification |
| `gfx-racing:client:SetMyRace` | Tells the client which race (if any) is theirs, for the start-corona prompt |
| `gfx-racing:client:SyncStarts` | Syncs the list of joinable start coronas |
| `gfx-racing:client:Roster` | Sends the entrant list to the race-owner's "Manage race" panel |
| `gfx-racing:client:RouteCode` | Returns a generated track code string to export |
| `gfx-racing:client:BeginTimeTrial` / `Times` / `TimeResult` | Time-trial start payload, records list, and a submitted-run result (incl. new-best) |

### Client → Server

| Event | Description |
|-------|-------------|
| `gfx-racing-ServerOpenNUI` | Opens the menu (fired by `/race`, the keybind, or the usable item) |
| `gfx-racing-server:CreateRace` | Creates a race — server validates and deducts the prize |
| `gfx-racing-server:JoinRace` | Joins a race lobby, via the menu or the start corona |
| `gfx-racing-server:leaverace` | Leaves the current race (owner leaving cancels and refunds it) |
| `gfx-racing-server:AddRoute` | Saves a route (map-drawn or driven-with-real-height) |
| `gfx-racing:Server:DeleteRoute` | Deletes a saved route |
| `gfx-racing-FinishRace` | Reports the client finishing the race |
| `gfx-racing-SetRaceLeaderBoard` | Reports checkpoint/distance progress for the live leaderboard |
| `gfx-racing:ClearRaceData` | Owner cancels/clears an active race |
| `gfx-racing:SetFavCar` | Records the vehicle model raced, for favourite-car stats |
| `gfx-racing-server:RequestRoster` / `KickFromRace` / `StartRaceNow` | Owner-only race controls: view entrants, remove one, or start the race early |
| `gfx-racing-server:ExportRoute` / `ImportRoute` | Turn a saved route into a track code, or validate and import one pasted in |
| `gfx-racing-server:StartTimeTrial` / `SubmitTime` / `RequestTimes` | Start a solo time trial on a route, submit a completed run, or request the leaderboard/ghost for a route |

---

## Commands

| Command | Side | Access | Description |
|---------|------|--------|-------------|
| `/race` | Client | All players (name/enable configurable via `Config.Texts.openui.command`, `Config.Usecommand`) | Opens the racing NUI |
| Keybind (default `G`) | Client | All players (`Config.Usekey`, key via `Config.Texts.openui.key`) | Rebindable in FiveM's own key settings — registered with `RegisterKeyMapping` against the fixed command name, so the binding survives a resource restart |
| Usable item (default `burger`) | Client/Server | All players carrying the item (`Config.Texts.openui.item`, set `false` to disable) | Using the item opens the racing NUI, registered through `Modules.RegisterItem` |

---

## Features

- **Start corona** — a GTA:Online-style corona at the start of every joinable race; drive in and press E to join, no menu needed, with a map blip and a join prompt shown only to players not already in that race
- **Race-owner controls** — a "Manage race" panel lists entrants with name, record and online status; the owner can remove an entrant or start the race early (all three actions re-checked server-side)
- **Laps and circuits** — a route can be run once (sprint) or for multiple laps, looping the last checkpoint back to the first, up to `Config.MaxLaps`
- **Per-race ghost mode** — the creator toggles vehicle collision between racers per race (default from `Config.VehicleCollision`); it only ever ghosts racers against each other, everyone else on the server stays solid
- **Server-checked vehicle rules** — the creator restricts entry to chosen vehicle types (cars, bikes, bicycles, quads, boats, helis, planes) plus a spawn-name blacklist, validated server-side with `GetVehicleType`/`GetEntityModel` so a modified client can't misreport what it's driving
- **Routes with real height** — routes can be drawn on the map (ground-probed) or built by physically driving the track (E drops a checkpoint at your real position, Backspace undoes, Enter saves), so circuits can run over/under bridges and through multi-storey structures
- **Time trials** — pick a saved route and drive it solo against the clock; personal-best and server-wide records are tracked, with a translucent ghost car replaying the fastest run recorded on that track
- **Track codes** — export a saved route as a pasteable text code and import one from another player or server; a route (and the time-trial records tied to its shape) can travel outside the server it was created on
- **Creation permission gate** — race creation can be restricted to everyone, a specific job, or admins only, via `Config.CreatePermission`; joining is never gated
- **Checkpoint lights at night** — checkpoint markers light up and go to full opacity between `Config.CheckpointLights.fromHour`/`toHour`, so they're visible after dark
- **Prize escrow with refunds** — the prize is taken from the creator when the race is made and paid to the winner; a cancelled race or one that never reaches `Config.MinPlayersForStart` is refunded, including to an offline owner via the refunds table
- **Persistent player stats** — wins, losses, distance travelled, favourite car and race history saved per player
- **Multi-framework, no ox_lib** — works on ESX/QBCore/standalone through `gfx-lib` alone; nothing here requires `ox_lib`

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Resource won't start / errors about missing bridge functions | `gfx-racing` depends on `gfx-lib`. Make sure `ensure gfx-lib` appears **before** `ensure gfx-racing` in `server.cfg` |
| You edited/added a file and nothing changed in-game | Adding a **new file** to a running resource needs a `refresh` before the next `restart gfx-racing` — a bare restart won't pick up a file FXServer didn't know about |
| Need dev/debug output without a rebuild | `Config.Debug` ships `false` in the release build. On a live server, run `setr gfx-racing_dev 1` in `server.cfg`/console to re-enable debug prints without editing config or restarting with new files |
| "Database errors" on first start | Not required — the resource creates `gfx_racing`, `races`, `gfx_racing_refunds` and `gfx_racing_times` itself on first start. `sql.sql` is optional and safe to import (all statements are `IF NOT EXISTS`) |
| A police PIT still stops a "ghosted" racer | Expected. Ghost mode only ever disables collision **between racers in the same race** — anyone outside that race, including police, is always solid |
| The menu opens twice / a stray old command still opens it | Make sure you're on 2.1.0+; earlier builds registered the open command in two files and used a random command name for the keybind that changed on every restart |
| Vehicle rejected with "not allowed in this race" | The creator restricted entry via `Config.VehicleRules`, or the vehicle is in the `blacklist`. The check runs server-side on the real vehicle, not the class the client reports |
| A cancelled/finished race's prize seems missing | It is refunded automatically, including to an offline owner (paid out from `gfx_racing_refunds` on their next login) |
| Track code fails to import | Codes are versioned and bounds-checked; `Config.Texts.badtrackcode`/`trackcodeversion` fire if the payload is malformed, from an incompatible version, or outside the map bounds |

---

## Source

- **GitHub:** [https://github.com/gfx-fivem/gfx-racing](https://github.com/gfx-fivem/gfx-racing)
- **Organization:** [GFX-Fivem](https://github.com/gfx-fivem)
