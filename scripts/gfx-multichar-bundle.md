# Multichar Bundle — Loading Screen, Multicharacter, Spawn Selector

Three resources that make up one continuous arrival: the player connects, waits on the loading
screen, picks a character, and chooses where to spawn. They are documented together because
they **hand off to each other** — installed alone each works, installed together the seams
between them disappear.

**[Get it on gfxscripts.com](https://gfxscripts.com/package/7632508)**

| Key | Value |
|-----|-------|
| **Resources** | `gfx-loadingscreen`, `gfx-multicharv2`, `gfx-spawnv2` |
| **Author** | GFX Development |
| **Versions** | 1.0.0 / 2.1.0 / 2.1.0 |
| **Game** | GTA5 |
| **UI** | NUI (React + TypeScript), DUI for the spawn map |
| **Framework** | ESX / QBCore — auto-detected through `gfx-lib` |

---

## How the three fit together

```
connect ──► gfx-loadingscreen ──► gfx-multicharv2 ──► gfx-spawnv2 ──► world
            progress, music,      scene, characters,   map on a table,
            changelog, staff      friends, settings    spawn point
```

Two joins are worth understanding, because they are what makes the chain feel like one screen
rather than three:

**Loading screen → character screen.** The exit is one animation split across two resources:
the shutters CLOSE over the loading screen and OPEN over the character scene. The loading
screen asks the selector whether it can play the opening half (`CanPlayIntro`); if it cannot —
not installed, disabled, not ready — the loading screen plays both halves itself and nothing
breaks.

**Character screen → spawn table.** There is no fade to black. The spawn table is built
*behind* the character screen while the player is still browsing, so committing to a character
is a camera flight to a table that already exists.

Each resource also runs standalone. Nothing below is required for the others to work.

---

## Dependencies

| Dependency | Required by | Notes |
|------------|-------------|-------|
| **gfx-lib** | multichar, spawn | Framework / inventory / SQL detection. Must be ensured first |
| **ESX** or **QBCore** | multichar, spawn | Auto-detected at runtime |
| **oxmysql** (or ghmatti / mysql-async) | multichar, spawn | Reached through the bridge, not directly |
| **Discord bot** | loading screen | Optional — changelog and staff roster only |

`gfx-loadingscreen` has no hard dependency: without `gfx-lib` it simply omits the welcome pill.

---

## Installation

### 1. Copy the resources

Drop all three into your resources folder. Keep the folder names as they are — the handoff
between them is by resource name.

### 2. server.cfg — order matters

```cfg
ensure gfx-lib
ensure gfx-loadingscreen
ensure gfx-multicharv2
ensure gfx-spawnv2
```

`gfx-lib` first, always. The other three tolerate any order between themselves.

### 3. Only ONE loading screen may be installed

FiveM does not merge loading screens and does not warn: if two resources declare `loadscreen`,
one wins at random and there is no way to tell which. `gfx-loadingscreen` checks for this at
start and names the conflicting resources in the console. Stop the others.

### 4. Database

Tables are created automatically on first start — nothing to import by hand.

| Table | Created by | Holds |
|-------|-----------|-------|
| `gfx_multichar_friends` | multichar | Friend and partner links |
| `gfx_multichar_settings` | multichar | Per-character screen settings |
| `gfx_multichar_slots` | multichar | Purchased character-slot transactions |

---

## Configuration

Every resource keeps owner settings in `config.lua` (shared) and **secrets in
`serverconfig.lua`** (server-only, never sent to a client).

> `config.lua` is a `shared_script`: every byte of it reaches every player who connects. A bot
> token there is a token published to the internet. That is the entire reason
> `serverconfig.lua` exists.

### gfx-loadingscreen — `config.lua`

| Key | What it controls |
|-----|------------------|
| `Config.Server` | Name, subtitle, join address, logo |
| `Config.Background` | Background images (min. 1920x1080) and their position |
| `Config.Hero` | The headline block players read while waiting |
| `Config.Tips` / `Config.Rules` | The rotating tip and the rules panel |
| `Config.Links` | The row of link buttons |
| `Config.Staff` | Hand-written roster; also the fallback when Discord is unreachable |
| `Config.Changelog` | On/off plus the written entries |
| `Config.Music` | Shipped tracks, default track, volume, YouTube box |
| `Config.Welcome` | The "your last character" pill |
| `Config.Handoff` | Exit style (`shutters` / `fade` / `wipe`), timings, successor |
| `Config.Language` | Default language and whether players may change it |

### gfx-loadingscreen — `serverconfig.lua`

Discord bot token, changelog channel, guild, and the staff role ids. All optional: leave them
empty and the panels fall back to what is written in `config.lua`.

### gfx-multicharv2 — `config.lua`

| Key | What it controls |
|-----|------------------|
| `Config.Characters` | `free`, `locked`, `max` — the slot economy (see below) |
| `Config.CameraTiming` | Intro and switch flight times |
| `Config.Atmosphere` | Weather, hour, depth of field, cinematic bars, photo mode |
| `Config.Social` | Friends and partners standing in the scene |
| `Config.Music` | Tracks and YouTube |
| `Config.Intro` | The opening half of the loading screen's transition |
| `Config.SpawnHandoff` | Where the spawn table is placed inside the scene |
| `Config.NewCharacter` | Starter spawn, models, starter outfit |
| `Config.OwnedVehicles`, `Config.Integrations` | Vehicle preview, motel/apartment integration |

### gfx-spawnv2 — `shared/config.lua`

| Key | What it controls |
|-----|------------------|
| `location`, `pedLocation` | Where the table and its attendant stand (standalone mode) |
| `spawnLocations` | The fixed spawn points on the map |
| `housing` | Owned-property spawns (see below) |
| `map` | `tileUrl` — where the map imagery comes from |
| `dui` | DUI panel resolution |
| `backToCharacters` | Camera flight back to the character screen |

---

## Character slots

Three numbers in `Config.Characters` decide the whole footer:

| Setting | Meaning |
|---------|---------|
| `free` | Slots every player gets, with no purchase and no Discord role |
| `locked` | Padlocked slots offered beyond what a player already has |
| `max` | The ceiling nothing may pass |

With the defaults (`4 / 2 / 10`) a new player sees four usable slots and two padlocks; a player
at the ceiling sees ten and none — the offer withdraws itself.

Slots can be raised two ways, and they stack:

**Discord roles** — `serverconfig.lua` maps role ids (and individual user ids) to slot counts.

**Purchases** — a padlocked slot opens when the player enters the transaction id of an order.
The store registers that id itself, through a command run on a completed order:

```
gfxslot add {transaction} 1
```

`{transaction}` is the store's own placeholder for the order id; the trailing number is how
many slots that package grants. The server never contacts the store and holds no API key: it
trusts only its own table.

> Raising `free` or `max` past 4 shows the extra slots in the footer, but the scenes only place
> four character peds. Add positions to the scenes' `CharacterSlots` before going higher.

---

## Housing integration (gfx-spawnv2)

Players who own a property get it as an extra spawn point. `Config.housing.adapter` selects
how that property list is read:

| Adapter | Reads |
|---------|-------|
| `ps-housing` | Its own table |
| `qbx_properties` | Its own table |
| `rtx_housing` | Its own table |
| `custom` | A table you describe yourself in the `custom` block |
| `auto` | Walks `order` and takes the first started resource |

With no housing resource running, nothing is listed and the table looks exactly as it does
without the feature.

---

## Exports

### gfx-loadingscreen

| Export | Returns | Purpose |
|--------|---------|---------|
| `close()` | – | Tear the screen down now |
| `isOpen()` | `boolean` | Whether the screen is still up |
| `GetExitTransition()` | `table` | Style and timings, so the next screen can match them |

### gfx-multicharv2

| Export | Returns | Purpose |
|--------|---------|---------|
| `CanPlayIntro()` | `boolean` | A promise to play the opening half of the transition |
| `GetIntroStyle()` | `string` | The transition style in force for this player |
| `GetSpawnHandoff()` | `table` or `nil` | Where to put the spawn table, and the camera to fly from |
| `FinishHandoff()` | – | The spawn selector has taken over |
| `ReturnToCharacterSelect(interpMs)` | `table` | Camera transform to fly back to |
| `RebuildCharacterSelect()` | `boolean` | Tear the screen down and rebuild from fresh data |
| `ReleaseScene()` | – | Release the scene without rebuilding |
| `GetLanguage()` | `string` | The player's chosen language |

`gfx-spawnv2` exposes no exports — it is the end of the chain and is driven by the events below.

---

## Events

| Event | Direction | Purpose |
|-------|-----------|---------|
| `gfx-spawnv2:preloadSpawnTable` | server to client | Build the table behind the character screen |
| `gfx-spawnv2:resetPreload` | server to client | Drop a preloaded table |
| `gfx-spawnv2:houseEntry` | server to client | Enter an owned property |

Multichar's client/server traffic goes through `gfx-lib` callbacks rather than raw events —
`gfx-multicharv2:getCharacters`, `:createCharacter`, `:deleteCharacter`, `:loadCharacter`,
`:getMaxCharacters`, `:redeemSlot`, `:getSocial`, `:sendInvite`, and others.

---

## Commands

| Command | Resource | Who | Purpose |
|---------|----------|-----|---------|
| `gfxload_close` | loading screen | Client | Force the screen down if it ever sticks |
| `gfxslot add / info / revoke` | multichar | **Console or ace** | Register, inspect or release a purchase |
| `relog` | multichar | Ace (`Config.Admin.aces`) | Return to the character screen |
| `mctune`, `mccam`, `mcanim`, `dofprobe` | multichar | `Config.Debug` + ace | Scene tuning tools |

`gfxslot` is restricted. A store executes its commands as the console, which holds every ace,
so purchases keep working — while a player typing it into F8 is refused.

---

## Features

- Loading progress driven by the engine's own events, clamped so the bar never goes backwards
- Discord changelog with author, role colour and avatar; falls back to written entries
- Staff roster from Discord roles, cached at start — never one API call per player
- Music from shipped `.ogg` tracks or a YouTube link, with a remembered per-player choice
- A "your last character" pill, read from the framework's own tables
- Character scenes with spawned peds, vehicles and props; camera splines per character
- Friends and partners standing beside the character they belong to
- Weather, hour, depth of field, cinematic bars and photo mode, all cleared on exit
- Purchasable character slots, redeemed by transaction id
- Real glass: the game frame is blurred behind panels in WebGL, because CSS cannot do it here
- A spawn map rendered onto an in-world table, fully interactive
- Owned properties as spawn points, through a configurable housing adapter

---

## Troubleshooting

**The loading screen shows someone else's design.** Two resources declare `loadscreen`. Only
one wins and which one is undefined. The console names the conflict at start — stop the others.

**A new file was added and Lua says a global is `nil`.** FiveM builds a resource's file list at
`refresh`, not at `restart`. After adding a file to a manifest, run `refresh` once, then
`restart`.

**Music is silent, with no error.** The track is probably `.mp3`. FiveM's CEF is built without
proprietary codecs, so MP3 and AAC do not decode — the audio element loads, reports nothing,
and plays silence. Use `.ogg`:

```
ffmpeg -i track.mp3 -c:a libvorbis -q:a 5 track.ogg
```

**The changelog is empty but the console says nothing is wrong.** Enable **Message Content
Intent** in the Discord Developer Portal. The name is misleading — it gates the REST API too,
and without it Discord answers `200` with every message's text blank. The console says so
explicitly when it happens.

**The staff panel shows the written list instead of Discord.** Enable **Server Members
Intent** — a second, separate switch. Listing a guild's members is gated on it and the endpoint
answers `403` without it.

**Panels look like flat black boxes over the game.** The WebGL glass is not running.
`backdrop-filter` genuinely cannot work in NUI — the engine composites the game behind the
page, so there is no backdrop to sample. The blur comes from `runtime/glass.js` instead. Check
the F8 console: it reports whether the game frame reached the page.

**The spawn map is blank with tile errors.** `Config.map.tileUrl` points at a host that is not
answering. Point it at your own mirror.

**Discord features do nothing at all.** Discord has been ISP-blocked in Turkey since 2024. For
a Turkish-hosted server the API is simply unreachable, and every Discord source falls back to
what is written in `config.lua`. That fallback is the supported path, not an emergency one —
keep those lists filled in.

---

## Source

| Resource | Repository |
|----------|-----------|
| `gfx-loadingscreen` | `GFX-Fivem/gfx-loadingscreen` |
| `gfx-multicharv2` | `GFX-Fivem/gfx-multicharv2` |
| `gfx-spawnv2` | `GFX-Fivem/gfx-spawnv2` |
