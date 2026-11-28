# GFX ATM Robbery & Banking

ATM robbery and ATM banking for FiveM roleplay servers in one script. Players rob ATMs three ways: hack the machine on its own screen, mount a drill on its door, or tie a steel cable to a car and rip the ATM out of the wall. Every ATM has a live, clickable screen, and a robbed machine opens up for real: the door swings open, the shutter rolls up and the cash piles are taken one by one. Every player sees the same state. On top of that the ATMs run your server's existing bank: balance, withdraw, deposit, transfers, company accounts and an optional card + PIN mode, plus card skimmers, GPS trackers and police counterplay.

## Info

| Key | Value |
|---|---|
| **Name** | gfx-atm |
| **Author** | GFX Development |
| **Version** | 0.1.0 |
| **FX Version** | Cerulean |
| **Game** | GTA5 |
| **Lua 5.4** | Yes |
| **Side** | Client + Server |
| **UI** | NUI (React admin panel and overlays) + DUI live screens on the ATMs and on the drill |
| **Frameworks** | ESX, QBCore, Qbox (through gfx-lib) |
| **Languages** | English |
| **Escrow** | Yes. Config, the ATM list, the integration files (`custom/`), the two API files, the SQL and the docs stay open |

## Description

**Three robbery methods**, each checked by the server from start to finish:

- **Hack** (`atm_hackdevice`): a USB device goes into the ATM's service port, then a code-matching minigame runs on the ATM's own screen. Rounds, grid size, code length, the timer per round and the number of wrong clicks allowed are all set by you.
- **Drill** (`atm_drill`): the robber sets down a power pack, mounts a heavy drill on the edge of the ATM door and connects the cable. The drill then works on its own through the door's lock points. Now and then it jams and someone has to walk up and fix it. The robber may walk away from the running drill, and police can seize it.
- **Rope pull** (`atm_rope` + `atm_drill`): tie a steel cable to the ATM, hook it on a vehicle's rear bumper, take a run-up and rip the ATM out of the wall. Drag it somewhere quiet, then drill it open on the spot. The loudest method with the highest reward. A torn bracket stays on the wall until the ATM comes back.

**One loot sequence** for every method: the door opens, the robber opens the cash shutter and takes the piles one by one with an animation. Pile values never leave the server, and a pile is cleared before it is paid, so it cannot be taken twice.

**Economy limits:** a daily payout budget for the whole server and per player, with payouts that shrink as a cap gets close, cooldowns per ATM and per player, and a cap on robberies running at the same time.

**Police:** a minimum number of on-duty officers (automatically 0 when your server has no police job), an alarm chance per method and per stage, alerts through your dispatch script, "Inspect the ATM" (tamper marks, seizes a skimmer), "Secure the cash as evidence", "Seize the drill", and a GPS tracker hidden in some pulled ATMs.

**Bank module on the live screen:** balance, withdraw, deposit, transfer to another player by server id (with a preview and a confirm step), the company account of a boss, and an optional card + PIN mode. The character inserts a card, taps the screen with a finger and takes the notes from the cash slot. Two-step money moves refund the first step when the second fails, and every move is written to a ledger.

**Card skimmers:** fitted on an idle ATM, a skimmer takes a share of real withdrawals and deposits made there into a pot. Its owner comes back to collect it; police can seize it; it falls off after a while.

**ATM registry:** all 91 vanilla map ATMs ship with the script. ATMs in MLO interiors register themselves for banking the first time someone uses them, and an admin approves them for robberies. Robbed ATMs stay robbed across a restart until their cooldown ends.

**Admin panel** `/atmadmin`: every setting is saved in the database on top of the shipped config, so updates never overwrite your values, and every value has a reset button.

---

## Dependencies

| Dependency | Purpose |
|---|---|
| **gfx-lib** 1.12.4+ | Framework, inventory, money, society, target, notify and dispatch bridge (required). 1.12.2 is the minimum; below 1.12.4 downed players (last stand) are not recognised and can still use an ATM |
| **oxmysql** | Database (or another SQL resource gfx-lib supports) |
| **A target script** | Optional: `ox_target` or `qb-target` through gfx-lib. Without one, an E prompt is used |
| **A dispatch script** | Optional: found through gfx-lib (gfx-dispatch, ps-dispatch, cd_dispatch, qs-dispatch, rcore_dispatch, core_dispatch, origen_police, lb-tablet and more). Without one, on-duty officers get a notification and a map blip |
| **An inventory with item metadata** | Only for the optional card + PIN mode |

---

## Installation

### 1. Copy the files

Put the `gfx-atm` folder in your resources.

### 2. server.cfg

```cfg
ensure oxmysql
ensure gfx-lib
ensure gfx-atm
```

`gfx-lib` must start before `gfx-atm`. gfx-atm streams its own ATM and drill models: start it with the server.

### 3. Start the server

The database tables are created on the first start. If you prefer to run the SQL yourself, `sql/gfx-atm.sql` has the same schema.

| Table | Holds |
|---|---|
| `gfx_atm_config` | Settings saved from the admin panel |
| `gfx_atm_registry` | Auto-registered and admin-registered ATMs |
| `gfx_atm_models` | Custom ATM models added in the panel |
| `gfx_atm_state` | Robbed and pulled ATMs, so a restart does not repair them early |
| `gfx_atm_players` | Player robbery cooldowns and what each player was paid today |
| `gfx_atm_budget` | What the whole server paid out per day |
| `gfx_atm_cards` | Bank cards and their PINs (stored as salted SHA-256) |
| `gfx_atm_skimmers` | Skimmers, their pots and how they ended |
| `gfx_atm_ledger` | Every bank move made at an ATM |
| `gfx_atm_logs` | Robbery, loot, skimmer, alert, admin and abuse logs |

The console prints a short [startup report](#startup-report): the item status, the reward route, the police jobs, the dispatch route and anything that is missing.

### 4. Add the items

If the report says items are missing, paste them into your inventory (see [Items](#items)) and copy the pictures from `gfx-atm/web/images/` into your inventory's image folder.

### 5. Open the panel

Join as an admin and run `/atmadmin`. Admins are recognised through gfx-lib (ESX groups, QBCore and Qbox permissions, ACE) or by identifier in `Config.Admin.identifiers` in `config/schema.lua`:

```lua
Config.Admin = {
    command = 'atmadmin',
    identifiers = {
        'license:abcdef0123456789abcdef0123456789abcdef01',
    },
    useFrameworkAdmins = true,
    groups = { 'admin', 'god', 'superadmin' },
    logChanges = true,
}
```

---

## Items

The items are in `config/items.lua` and are offered to your inventory through gfx-lib on every start.

| Inventory | What happens |
|---|---|
| qb-inventory, ps-inventory, lj-inventory (QBCore, Qbox) | Added in memory on every start, nothing to do. You still copy the pictures |
| ESX with its own items table | Rows are inserted into `items`. Restart the server once to load them |
| ox_inventory | Paste [Block B](#block-b-ox-format) into `ox_inventory/data/items.lua` |
| qs-inventory, codem-inventory, tgiann-inventory and other QB-format inventories | Paste [Block A](#block-a-qbcore-format) into the inventory's item list |
| Anything else | Use [the item list](#every-item) |

For inventories it cannot write to, the console prints a ready-to-paste block for the inventory it detected, and the same block is in `/atmadmin` > **Items** with a Copy button.

`atm_card` is only needed while card + PIN mode is on (`Config.Bank.card.enabled`); it is left out of the definitions while that mode is off. A picture's file name is the item's name. If you renamed an item in the config, use your name here too.

### Block A: QBCore format

```lua
['atm_hackdevice'] = { name = 'atm_hackdevice', label = 'ATM hacking device', weight = 500, type = 'item', image = 'atm_hackdevice.png', unique = false, useable = false, shouldClose = true, description = 'Plugs into an ATM card slot' },
['atm_drill'] = { name = 'atm_drill', label = 'Heavy-duty drill', weight = 2500, type = 'item', image = 'atm_drill.png', unique = false, useable = false, shouldClose = true, description = 'Overheats if pushed too hard' },
['atm_rope'] = { name = 'atm_rope', label = 'Tow rope', weight = 1500, type = 'item', image = 'atm_rope.png', unique = false, useable = false, shouldClose = true, description = 'Strong enough to pull an ATM from a wall' },
['atm_screwdriver'] = { name = 'atm_screwdriver', label = 'Precision screwdriver', weight = 300, type = 'item', image = 'atm_screwdriver.png', unique = false, useable = false, shouldClose = true, description = '' },
['atm_skimmer'] = { name = 'atm_skimmer', label = 'Card skimmer', weight = 300, type = 'item', image = 'atm_skimmer.png', unique = false, useable = true, shouldClose = true, description = 'Fits over an ATM card slot' },
['atm_card'] = { name = 'atm_card', label = 'Bank card', weight = 10, type = 'item', image = 'atm_card.png', unique = true, useable = false, shouldClose = true, description = '' },
```

### Block B: ox format

The skimmer is removed by the script when it is fitted, so the inventory must not take it on use (`consume = 0`).

```lua
['atm_hackdevice'] = { label = 'ATM hacking device', weight = 500, stack = true, close = true, description = 'Plugs into an ATM card slot' },
['atm_drill'] = { label = 'Heavy-duty drill', weight = 2500, stack = true, close = true, description = 'Overheats if pushed too hard' },
['atm_rope'] = { label = 'Tow rope', weight = 1500, stack = true, close = true, description = 'Strong enough to pull an ATM from a wall' },
['atm_screwdriver'] = { label = 'Precision screwdriver', weight = 300, stack = true, close = true },
['atm_skimmer'] = { label = 'Card skimmer', weight = 300, stack = true, close = true, consume = 0, description = 'Fits over an ATM card slot' },
['atm_card'] = { label = 'Bank card', weight = 10, stack = false, close = true },
```

### Block C: ESX items table

Only needed if gfx-lib could not insert the rows itself. Weights here are kilograms.

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`) VALUES
  ('atm_hackdevice', 'ATM hacking device', 1),
  ('atm_drill', 'Heavy-duty drill', 3),
  ('atm_rope', 'Tow rope', 2),
  ('atm_screwdriver', 'Precision screwdriver', 1),
  ('atm_skimmer', 'Card skimmer', 1),
  ('atm_card', 'Bank card', 1);
```

### Every item

Weights are grams. The bank card holds its own data (card id, owner, last four digits), so it must not stack.

| Item | Label | Weight | Unique | Usable | What it is for |
|---|---|---|---|---|---|
| `atm_hackdevice` | ATM hacking device | 500 | no | no | Hack method |
| `atm_drill` | Heavy-duty drill | 2500 | no | no | Drill method, and the drill stage of the rope method |
| `atm_rope` | Tow rope | 1500 | no | no | Rope method |
| `atm_screwdriver` | Precision screwdriver | 300 | no | no | Searching a pulled ATM for a GPS tracker and removing it |
| `atm_skimmer` | Card skimmer | 300 | no | yes | Fitted on an ATM, from the ATM's options or by using it from the inventory while standing at an ATM |
| `atm_card` | Bank card | 10 | yes | no | Card + PIN mode only |

The tools are used at the ATM, not from the inventory. gfx-atm has no tool shop: give the items out through your own shops, crafting or loot.

---

## Startup report

On every start the server console prints one line per finding, prefixed `[gfx-atm]`:

- items that still have to be added (with the paste-ready block), or items inserted into the ESX items table (restart once);
- an item the config uses that is not listed in `config/items.lua`;
- no target script found (the E prompt is used);
- no dispatch script found (the built-in notification + map blip is used);
- the reward route it resolved, and a warning when it has to fall back to cash;
- the on-duty police count, the minimum and the dispatch route; a warning when none of the police jobs exists (minimum becomes 0);
- card + PIN mode switched off because the inventory has no item metadata support;
- the bank module or the robbery module switched off;
- an ATM type whose models are missing from `stream/` (that type falls back to placeholder rendering);
- gfx-lib older than 1.12.2 or 1.12.4;
- dev tools on (`Config.Debug` or the `gfx-atm_dev` convar).

---

## How a robbery goes

1. The robber picks a method on the ATM (target option or E prompt). The server checks the module and method are on, the ATM is registered, approved and idle, the player is close, alive and on foot, the player and ATM cooldowns, the robberies running at the same time, the police minimum, `Custom.CanStartRobbery` and the items.
2. The method runs. Each stage can raise an alarm with its own chance.
3. On success the door opens. The robber chooses **Open the cash shutter**, then **Take cash**: one press takes every pile in a row, moving or X stops after the current pile.
4. When every pile is taken, or the loot window runs out, the ATM is **damaged** and out of service for `Cooldowns.atmMin` minutes. A failed attempt leaves it out of service for `Cooldowns.failAtmMin`.

Walking away, dying, disconnecting or pressing ESC cancels the robbery. An ATM that was already physically opened stays damaged.

### Rope pull step by step

1. **Tie a tow rope to the ATM**, carry the hook to a vehicle and press E at its rear bumper. The vehicle must stand still. Bikes, motorcycles, boats, helicopters, planes and trains are refused.
2. Get in and drive away. The cable is slack until the vehicle is `ropeLength` metres away; when it snaps tight, the speed along the cable decides. At `breakSpeed` or faster the ATM tears out of the wall; slower, the car is jolted to a stop and needs another run-up.
3. Drag the ATM away. **Untie the tow rope** when you are there; the ATM is laid front face up.
4. **Drill the pulled ATM**: the same mounted drill as the drill method, then the normal loot sequence on the body.
5. Some pulled ATMs carry a GPS tracker (`Tracker.chance`). With `atm_screwdriver` the robber can **Search the ATM for a GPS tracker** and remove it.

An unlooted pulled ATM is removed after `pulledTimeoutMin` minutes, a looted one `bodyDeleteSec` seconds after the loot ended.

---

## Admin panel

`/atmadmin` opens the panel (the command name is `Config.Admin.command`). Anyone can type it; the server refuses players who are not admins, and every action is checked again on the server.

| Tab | What it does |
|---|---|
| **General** | Bank and robbery modules, interaction mode and distance, currency symbol, logs |
| **Props** | Prop mode, stream distance, live screen range, door and shutter opening times |
| **Methods** | Per method: enabled, required items, the chance items are used up on success and failure, reward multiplier, minimum duration, the method's own timings and difficulty, and an alarm switch + chance per stage |
| **Rewards** | Reward type and item, the cash range per method, pile variance, loot timings |
| **Police** | Police jobs, minimum police, duty, inspect / secure, alert code, priorities, the fallback blip |
| **Cooldowns** | ATM and player cooldowns, robberies at the same time |
| **Budget** | Daily caps, where payouts start to shrink, reset hour, with a live meter of today's payouts |
| **Tracker** | Tracker chance, search time, removal window, tool, blip |
| **Skimmer** | Skimmer settings and economy, with the list of active skimmers and a Remove button |
| **Bank** | Quick amounts, limits, transfers, company account, card + PIN |
| **ATMs** | Every registered ATM with search and a state filter |
| **Items** | What happened to each item at start, and the paste-ready block for missing ones |
| **Logs** | Robbery, loot, skimmer, admin and abuse logs plus the bank ledger, newest first (up to 500) |

**Saving** changes only the fields you edited. Each value is checked against `config/schema.lua`, client-side values are pushed to every player at once, and the console prints who changed what. Every field has **Reset to default**, and there is **Reset all**.

**ATMs tab actions:** enable / disable, reset to idle, approve (an auto-registered ATM becomes robbable), unregister, teleport, remove a skimmer. **Scan nearby** lists ATM objects of known models within 80 m, registered or not. **Register aimed ATM** hides the panel: aim at an ATM and press E. **Add custom model** adds an MLO ATM model the script does not know yet.

Not editable in the panel on purpose: who is an admin (`Config.Admin`), the ATM geometry, the placeholder settings, the vanilla model list and the company grades (`Config.Bank.society.grades`). Change those in the config files.

---

## Configuration

The settings are in `config/config.lua`, the economy in `config/server.lua`, the items in `config/items.lua` and the admin settings in `config/schema.lua`. Most values can also be changed in `/atmadmin`; a value saved there is stored in the database and wins over the file.

### General

| Option | Default | Description |
|---|---|---|
| `Config.Debug` | `false` in release builds | Turns on the dev tools (`/atmdev`). Keep it off on a live server |
| `Config.Locale` | `'en'` | Text language (`config/locale.lua`) |
| `Config.Currency` | `symbol = '$'` | How amounts are shown (display only) |
| `Config.Modules.bank` | `true` | `false` = robbery only, no "Use ATM" option |
| `Config.Modules.robbery` | `true` | Kill switch for every robbery method |
| `Config.Interaction.mode` | `'auto'` | `'auto'` (a target script if gfx-lib found one, else the prompt), `'target'` or `'prompt'` |
| `Config.Interaction.distance` | `1.6` | Metres: target distance and prompt radius |
| `Config.Interaction.serverTolerance` | `1.2` | Metres added to every server distance check (lag) |
| `Config.Interaction.duiSensitivity` | `0.35` | Cursor speed on the ATM screen |

### Props and screens

| Option | Default | Description |
|---|---|---|
| `Config.Props.mode` | `'auto'` | `'auto'`, `'models'` or `'placeholder'` |
| `Config.Props.streamDistance` | `60.0` | Metres at which ATMs get their split models |
| `Config.Props.replaceIdle` | `true` | Every registered ATM in range shows the script's model from the start, so nothing swaps when someone starts to use it. `false`: an idle ATM stays the game's prop until first use |
| `Config.Props.liveScreenRange` | `8.0` | Metres: ATMs this close get a live screen |
| `Config.Props.liveScreens` | `3` | How many ATMs show a live screen at the same time (1 to 3). Beyond that an ATM shows its printed screen |
| `Config.Props.screenLight` | day `1.0`, night `0.28` | Brightness of the live screens and the drill screen, eased over dawn and dusk (game hours). Lower the night value if screens burn out in the dark |
| `Config.Props.doorOpenMs` / `lidOpenMs` | `600` / `350` | Door and shutter opening time |

The ATM types and their measured parts are in `config/atm_types.lua`. Four types ship: `fleeca` (`prop_fleeca_atm`), `atm01` (`prop_atm_01`, the freestanding kiosk), `atm02` (`prop_atm_02`) and `atm03` (`prop_atm_03`). Change that file only together with the models.

### ATM registry

| Option | Default | Description |
|---|---|---|
| `Config.Registry.autoRegister` | `true` | An unknown ATM of a known model registers itself when a player uses it (bank only until an admin approves it) |
| `Config.Registry.vanillaModels` | the four vanilla models | Models treated as ATMs. Add MLO models with **Add custom model** in the panel |
| `Config.Registry.autoPerPlayer` | `count = 5`, `minutes = 10` | Unknown ATMs one player may register per window |
| `Config.Registry.autoMax` | `200` | Most auto-registered ATMs the server keeps (0 = no limit). Seed and admin ATMs do not count |

### Hack method

| Option | Default | Description |
|---|---|---|
| `Config.Methods.hack.enabled` | `true` | Method on or off |
| `items` | `{ 'atm_hackdevice' }` | Every item is needed to start |
| `consume` | `success = 100`, `fail = 35` | % chance each item is used up |
| `rewardMult` | `1.0` | Multiplies the cash range of the method |
| `rounds` | `3` | Rounds to clear |
| `gridSize` | `6` | Grid size of the minigame |
| `sequenceLength` | `4` | Length of the code to match |
| `roundSeconds` | `14` | Time per round |
| `maxStrikes` | `3` | Wrong clicks allowed |
| `minSeconds` | `25` | A faster success is held until this time, never paid early |
| `attachSeconds` | `4` | Time to plug in the device |
| `hand`, `camera` | | The pointing hand and the camera on the screen |

### Drill method

| Option | Default | Description |
|---|---|---|
| `Config.Methods.drill.enabled` | `true` | Method on or off |
| `items` | `{ 'atm_drill' }` | Every item is needed to start |
| `consume` | `success = 0`, `fail = 0` | The drill is lost when police seize it, not by chance |
| `rewardMult` | `1.0` | Multiplies the cash range of the method |
| `points` | `2` | Lock points on the edge of the door, drilled top to bottom |
| `pointSeconds` | `40` | Drilling time per lock point (server clock) |
| `firstJamAfter` | `{ 22, 34 }` | The first jam never comes sooner (seconds of drilling) |
| `jamEverySec` | `{ 14, 30 }` | Seconds of drilling between jams (random in the range) |
| `fixSeconds` | `3.0` | Hold E to fix a jam (anyone except police) |
| `seizeSeconds` | `5.0` | Time police need to pull the drill off |
| `leash` | `40.0` | Metres the robber may walk away from the running drill |
| `mount` | | The drill model, its sound, sparks and jam effects, placement and the "Inspect the drill screen" camera |

### Rope method

| Option | Default | Description |
|---|---|---|
| `Config.Methods.rope.enabled` | `true` | Method on or off |
| `items` | `{ 'atm_rope', 'atm_drill' }` | Both are needed to start |
| `consume` | `success = 100`, `fail = 50` | Applies to the rope only; the drill follows the drill rules |
| `rewardMult` | `1.0` | Multiplies the cash range of the method |
| `attachSeconds` | `5` | Time to tie the rope to the ATM |
| `ropeLength` | `7.0` | Metres of cable: slack below this, tight at it |
| `breakSpeed` | `6.0` | m/s along the cable needed to rip the ATM out (about 22 km/h) |
| `snapFactor` | `1.3` | The cable snaps when stretched past `ropeLength` x this for `snapHoldMs` |
| `vehicleSearchRadius` | `10.0` | Metres to look for the vehicle |
| `blockedVehicleTypes`, `blockedClasses` | bikes, boats, aircraft, trains | Vehicles the rope cannot be tied to |
| `pullable` | all four types `true` | Which ATM types can be pulled out |
| `mustTransport` / `transportDistance` | `false` / `250.0` | Require the ATM to be dragged this far before it can be drilled |
| `pulledTimeoutMin` | `20` | An unlooted pulled ATM is removed after this |
| `bodyDeleteSec` | `60` | A looted pulled ATM is removed this long after the loot ended |

Every method also has a `dispatch` table (see [Police and dispatch](#police-and-dispatch)) and a `profile` (`quiet`, `medium`, `loud`) that sets the alert priority.

### Loot

| Option | Default | Description |
|---|---|---|
| `Config.Loot.takeSeconds` | `1.8` | Time per pile |
| `Config.Loot.takeDistance` | `1.6` | Metres from the pile |
| `Config.Loot.lootWindowMin` | `10` | Minutes to take the cash before the ATM closes as damaged |
| `Config.Loot.takeAll` | `true` | One press takes every pile in a row |
| `Config.Loot.scatterFx` | `false` | Banknote burst when the shutter opens |
| `Config.Loot.defaultStacks` | `6` | Piles in an ATM of a custom model |

### Rewards (`config/server.lua`)

| Option | Default | Description |
|---|---|---|
| `Config.Rewards.type` | `'auto'` | `'auto'` / `'dirty'`: ESX black money; on QBCore and Qbox `markedbills` with a worth value, else a `black_money` item, else cash. Or `'cash'`, `'bank'`, `'item'` |
| `Config.Rewards.item` | `'markedbills'` | The item paid by `'item'`, and by `'auto'` on QBCore / Qbox |
| `Config.Rewards.itemWorthKey` | `'worth'` | Metadata key that holds the item's value |
| `Config.Rewards.ranges` | hack `6000-9000`, drill `7000-11000`, rope `12000-18000` | Cash in the ATM per method, before `rewardMult` and the budget |
| `Config.Rewards.stackVariance` | `15` | % the piles differ from each other |

If the inventory refuses an item payout, the player is paid in cash so no pile is lost. `custom/rewards.lua` can take over payouts completely.

### Budget (`config/server.lua`)

| Option | Default | Description |
|---|---|---|
| `Config.Budget.enabled` | `true` | Daily budget on or off |
| `Config.Budget.serverDaily` | `250000` | Most the whole server pays out per day (0 = unlimited). When it is reached, robberies still work but the cassette comes out empty |
| `Config.Budget.playerDaily` | `40000` | Most one player is paid per day (0 = unlimited) |
| `Config.Budget.diminishFrom` | `60` | % of a cap after which payouts shrink, down to 0 at the cap |
| `Config.Budget.resetHour` | `6` | Hour (server time) the day resets |
| `Config.Budget.skimmerCounts` | `true` | Skimmer payouts count toward the budget |

### Cooldowns

| Option | Default | Description |
|---|---|---|
| `Config.Cooldowns.atmMin` | `30` | Minutes a robbed ATM is out of service |
| `Config.Cooldowns.failAtmMin` | `5` | Minutes after a failed attempt |
| `Config.Cooldowns.playerMin` | `10` | Minutes before the same player can start another robbery |
| `Config.Cooldowns.maxConcurrent` | `3` | Robberies running at the same time |

### Police

| Option | Default | Description |
|---|---|---|
| `Config.Police.jobs` | `police`, `sheriff`, `bcso`, `lspd`, `sasp` | Police jobs |
| `Config.Police.minPolice` | `2` | On-duty officers needed to start a robbery. Automatically 0 when none of the jobs exists |
| `Config.Police.requireDuty` | `true` | Only on-duty officers count and get alerts |
| `Config.Police.blockPoliceRobbers` | `true` | On-duty police cannot start a robbery |
| `Config.Police.canInspect` / `inspectSeconds` | `true` / `5` | "Inspect the ATM" |
| `Config.Police.canSecureCash` / `secureSeconds` | `true` / `4` | "Secure the cash as evidence": officers take the piles, nobody is paid |
| `Config.Police.alertCode` | `'10-90'` | Code on every alert |
| `Config.Police.alertCooldownSec` | `20` | The same ATM and stage never alerts twice in this window |
| `Config.Police.priority` | quiet `low`, medium `medium`, loud `high` | Alert priority by method profile. Failed attempts are always high |
| `Config.Police.fallbackBlip` | sprite `108`, 120 s, radius 60 m | The blip used when no dispatch script is found |

### GPS tracker

| Option | Default | Description |
|---|---|---|
| `Config.Tracker.chance` | `40` | % a pulled ATM carries a tracker |
| `Config.Tracker.updateSec` | `5` | Live blip refresh for on-duty police |
| `Config.Tracker.removeSeconds` | `12` | Search time before the tracker can be pulled out |
| `Config.Tracker.removeWindowSec` | `45` | Time to press "Remove tracker" after it was found |
| `Config.Tracker.item` | `'atm_screwdriver'` | Tool needed to search and remove it |
| `Config.Tracker.blip` | sprite `161`, colour `1` | The police blip |

### Skimmer

| Option | Default | Description |
|---|---|---|
| `Config.Skimmer.enabled` | `true` | Needs the bank module (it skims real transactions) |
| `Config.Skimmer.item` | `'atm_skimmer'` | The skimmer item |
| `Config.Skimmer.installSeconds` / `collectSeconds` | `6` / `4` | Time to fit it and to remove it |
| `Config.Skimmer.durationMin` | `45` | Minutes before it falls off (its pot is lost) |
| `Config.Skimmer.visibleProp` | `true` | Everyone sees a small device in the ATM's service port |
| `Config.Skimmer.victimNotifyChance` | `35` | % the account holder gets a "suspicious transaction" notice |
| `Config.Skimmer.policeRemove` | `true` | "Inspect the ATM" seizes it (the pot is lost) |
| `Config.Skimmer.returnItem` | `true` | The owner gets the device back on collect |
| `Config.SkimmerEconomy.percent` | `8` | % of each withdrawal or deposit skimmed |
| `Config.SkimmerEconomy.maxPerTxn` | `2000` | Most skimmed from one transaction |
| `Config.SkimmerEconomy.limit` | `15000` | Most one skimmer collects (0 = no limit) |
| `Config.SkimmerEconomy.payout` | `'collect'` | `'collect'`: paid when the owner removes it. `'instant'`: each skim is paid straight away while the owner is online |
| `Config.SkimmerEconomy.payoutType` | `'auto'` | `'auto'`, `'cash'` or `'bank'` |

The skimmed amount is taken from the account holder's bank, never more than the player moved.

### Bank

| Option | Default | Description |
|---|---|---|
| `Config.Bank.enabled` | `true` | `false` = robbery-only script |
| `Config.Bank.bankName` | `'Fleeca'` | Name in the screen header |
| `Config.Bank.quickAmounts` | `{ 100, 500, 1000, 5000 }` | Quick amount buttons |
| `Config.Bank.minAmount` | `1` | Smallest amount |
| `Config.Bank.maxWithdraw` / `maxDeposit` | `50000` / `50000` | Limits per operation (0 = no limit) |
| `Config.Bank.transfer` | `enabled = true`, `maxAmount = 100000`, `maxDistance = 0` | Transfers by server id. `maxDistance`: metres to the recipient (0 = anywhere) |
| `Config.Bank.society.enabled` | `true` | Company account at the ATM |
| `Config.Bank.society.grades` | `{}` | Lowest grade per job that may use the company account, e.g. `{ police = 3, mechanic = 2 }`. Bosses may always. Checked again on every operation |
| `Config.Bank.society.allowWithdraw` / `allowDeposit` | `true` / `true` | What the company account allows |
| `Config.Bank.rateMs` | `750` | Minimum gap between two money operations of one player |
| `Config.Bank.idleTimeoutSec` | `90` | The ATM closes an idle session |
| `Config.Bank.finger` | `true` | The character's finger follows the cursor and taps the screen |
| `Config.Bank.sideKeys` / `keySound` | `true` / `true` | The keys beside the screen work, with the machine's beep |
| `Config.Bank.cardAnim` | on | The card goes into the slot before the screen comes alive |
| `Config.Bank.dispense` | on | Withdrawals come out of the cash slot and the character takes them |

**Card + PIN mode** (`Config.Bank.card`, off by default):

| Option | Default | Description |
|---|---|---|
| `enabled` | `false` | Players need a bank card and its PIN. Needs an inventory with item metadata support in gfx-lib; without it the mode stays off and the console says so |
| `item` | `'atm_card'` | The card item |
| `issueFee` | `250` | Taken from the bank when a card is issued at the ATM. A new card revokes the player's older ones |
| `pinLength` | `4` | PIN length (4 to 8) |
| `maxAttempts` | `3` | Wrong PINs before the card locks |
| `stolenUse` | `true` | A stolen card with its PIN works on the owner's account, only while the owner is online |

### Logs (`config/server.lua`)

| Option | Default | Description |
|---|---|---|
| `Config.Logs.db` | `true` | Write logs to `gfx_atm_logs` |
| `Config.Logs.keepDays` | `14` | Days logs are kept |
| `Config.Logs.console` | `true` | Print each log line to the console |

---

## Commands

| Command | Who | What |
|---|---|---|
| `/atmadmin` | admins | Opens the admin panel (`Config.Admin.command`) |
| `atmsetting <Config.Path> <value\|reset>` | server console | Changes or resets one panel setting, e.g. `atmsetting Cooldowns.atmMin 45` |
| `/atmdev <tool>` | admins, dev mode only | Dev and test tools, see below |

**Dev mode** is on when `Config.Debug = true`, or with this line in `server.cfg` (no config edit needed on a live server):

```cfg
setr gfx-atm_dev 1
```

Useful `/atmdev` tools:

| Tool | What |
|---|---|
| `tp <fleeca\|atm01\|atm02\|atm03> [n]` | Teleports to an ATM of that type |
| `play <hack\|drill\|rope>` | Starts that method on the nearest ATM |
| `rob <id\|nearest> [method]` | Completes a robbery: the loot sequence runs |
| `force <method> [id]` | Forces a method to its end without items, cooldowns or police |
| `state <id\|nearest> <state>` | Sets an ATM's state: `idle`, `inuse`, `robbing`, `opened`, `looting`, `damaged`, `disabled` |
| `budget reset` | Resets today's budget |
| `police <n\|off>` | Pretends this many officers are on duty (testing the minimum) |
| `skimmer [id]` | Fits a skimmer of yours on the nearest ATM |
| `alert` | Sends a test alert and shows which route it took |
| `light <0..1\|auto>` | Tries a screen brightness live |
| `dump [radius]` | Prints seed lines for the ATMs around you to the F8 console |
| `diag` | Prints diagnostics to F8 and the server console |

---

## Exports

### Server exports

Nothing in the API can pay money.

#### `GetAtmState`

```lua
local st = exports['gfx-atm']:GetAtmState(atmId)
-- returns: { state, method, cooldownUntil, disabled } or nil
-- state: 'idle' | 'inuse' | 'robbing' | 'opened' | 'looting' | 'damaged' | 'pulled' | 'disabled'
-- cooldownUntil: unix time, 0 when none
```

#### `GetAtms`

```lua
local atms = exports['gfx-atm']:GetAtms()
-- returns: { { id, type, coords, state, disabled, source }, ... }
-- source: 'seed' | 'auto' | 'admin'
```

#### `SetAtmDisabled`

```lua
local ok = exports['gfx-atm']:SetAtmDisabled(atmId, true)
-- puts the ATM out of order (true) or back in service (false). Returns boolean
```

#### `ResetAtm`

```lua
local ok = exports['gfx-atm']:ResetAtm(atmId)
-- cancels whatever runs on the ATM and sets it back to idle. Returns boolean
```

#### `GetActiveRobberies`

```lua
local list = exports['gfx-atm']:GetActiveRobberies()
-- returns: { { atmId, method, startedAt, src }, ... }
```

#### `GetPoliceCount`

```lua
local onDuty, minimum = exports['gfx-atm']:GetPoliceCount()
-- minimum is 0 when no police job exists on the server
```

#### `GetDailyBudget`

```lua
local b = exports['gfx-atm']:GetDailyBudget()
-- returns: { serverPaid, serverCap, dayKey }
```

#### `IsBankModuleEnabled`

```lua
local on = exports['gfx-atm']:IsBankModuleEnabled()
```

#### `SendPoliceAlert`

Sends an alert through the same route as robbery alarms: `Custom.Dispatch`, then your dispatch script through gfx-lib, then the built-in notification + blip.

```lua
local route = exports['gfx-atm']:SendPoliceAlert({
    title = 'ATM robbery',
    message = 'Shots fired near the ATM',
    coords = vector3(147.4, -1035.8, 29.3),
    code = '10-90',        -- optional
    priority = 'high',     -- optional: 'low' | 'medium' | 'high'
})
-- returns the route used: 'custom', the dispatch script, 'notify+blip' or 'fallback'
```

### Client exports

#### `IsUsingAtm`

```lua
local busy = exports['gfx-atm']:IsUsingAtm()   -- the player has the bank screen open
```

#### `IsRobbing`

```lua
local robbing = exports['gfx-atm']:IsRobbing()   -- a robbery or the loot sequence is running
```

#### `GetNearestAtm`

```lua
local atm = exports['gfx-atm']:GetNearestAtm()
-- returns: { id, coords, state } or nil (state 'idle' when nothing runs on it)
```

#### `CloseAtm`

```lua
exports['gfx-atm']:CloseAtm()   -- closes the player's bank session
```

---

## Events

All events are **server side and local** (`AddEventHandler`, never net events).

```lua
AddEventHandler('gfx-atm:robberyStarted', function(src, atmId, method) end)
AddEventHandler('gfx-atm:robberyFailed', function(src, atmId, method, reason) end)    -- also fires on a cancel
AddEventHandler('gfx-atm:robberyCompleted', function(src, atmId, method) end)
AddEventHandler('gfx-atm:cashTaken', function(src, atmId, amount) end)                -- one pile; amount 0 when nothing was paid
AddEventHandler('gfx-atm:cashSecured', function(src, atmId, amount) end)              -- police took the piles as evidence
AddEventHandler('gfx-atm:atmPulled', function(src, atmId, bodyNetId) end)             -- rope method: the ATM tore out
AddEventHandler('gfx-atm:transaction', function(src, kind, amount, atmId) end)        -- kind: withdraw | deposit | transfer | society
AddEventHandler('gfx-atm:skimmerRemoved', function(atmId, bySrc, seized) end)         -- bySrc 0 = expired or removed by the server
```

`method` is `'hack'`, `'drill'` or `'rope'`.

---

## Files you can edit

These stay readable in the escrow version.

| File | What for |
|---|---|
| `config/config.lua` | All gameplay settings |
| `config/server.lua` | Rewards, budget, skimmer economy, logs (server only) |
| `config/items.lua` | Item names, labels and weights |
| `config/schema.lua` | Admins (`Config.Admin`) and what the panel can edit |
| `config/locale.lua` | Texts |
| `config/atm_types.lua` | ATM types and their measured parts |
| `shared/atms_seed.lua` | The vanilla ATM spots |
| `custom/dispatch.lua` | Your own dispatch or MDT |
| `custom/rewards.lua` | Your own payouts |
| `custom/hooks_server.lua` | Server hooks: block a robbery, react to robberies, transactions and logs |
| `custom/hooks_client.lua` | Your own notifications, hiding your HUD |

### Server hooks (`custom/hooks_server.lua`)

```lua
-- return false to block a robbery (a gang or territory check, for example)
function Custom.CanStartRobbery(src, atmId, method)
    return true
end

-- name: robberyStarted | robberyFailed | robberyCompleted
function Custom.OnRobberyEvent(name, src, atmId, method, ...) end

-- kind: withdraw | deposit | transfer | society
function Custom.OnTransaction(src, kind, amount, atmId) end

-- every log row (send it to a Discord webhook, for example)
function Custom.Log(kind, actor, atmId, amount, data) end
```

### Your own payouts (`custom/rewards.lua`)

Return `true` when you paid the player; return `false` or `nil` to let gfx-atm pay through `Config.Rewards`.

```lua
-- ctx = { atmId, method, index }   index = which cash pile was taken
function Custom.GiveReward(src, amount, ctx)
    Atm.Modules.AddItem(src, 'dirty_cash', amount)
    return true
end
```

### Client hooks (`custom/hooks_client.lua`)

```lua
-- return true when you showed the notification (kind: inform | success | error)
function Custom.Notify(msg, kind) end

-- called when a fullscreen stage starts (true) and ends (false)
function Custom.HideHud(hidden) end
```

---

## Police and dispatch

**Who counts:** players with one of `Config.Police.jobs`, on duty when `requireDuty` is on. If none of the jobs exists on your server, the minimum police becomes 0 by itself and the console says so.

**Alarms per stage:** each method has a `dispatch` table with an on/off switch and a % chance per stage. The defaults:

| Method | Stage | Default |
|---|---|---|
| Hack | `start`, `plug` | off |
| Hack | `hack` (the minigame) | 10 % |
| Hack | `fail` / `complete` | 100 % / 50 % |
| Drill | `start`, `drill` | off |
| Drill | `drilling` (the drill starts cutting) | 100 % |
| Drill | `fail` / `complete` | 100 % / 80 % |
| Rope | `start` / `rope_pull` | 100 % / 100 % |
| Rope | `rope_vehicle` | off |
| Rope | `rope_drill` | 50 % |
| Rope | `fail` / `complete` | 100 % / 100 % |

**Route:** every alert goes to `Custom.Dispatch` first, then to your dispatch script through gfx-lib, and when none runs, each on-duty officer gets a notification and a map blip (`Config.Police.fallbackBlip`).

**Your own dispatch** in `custom/dispatch.lua`: return `true` when you handled the alert.

```lua
-- alert = { title, message, coords, jobs, code, priority, sprite, colour, src }
-- ctx   = { src, atmId, method, stage, force }
function Custom.Dispatch(alert, ctx)
    exports['my-dispatch']:CreateCall({
        title = alert.title, text = alert.message, coords = alert.coords,
        jobs = alert.jobs, code = alert.code,
    })
    return true
end
```

**Counterplay for officers** (on the ATM's options):

| Option | What it does |
|---|---|
| **Inspect the ATM** | Shows tamper marks (robbed, damaged, pulled, a robbery going on, a tracker still transmitting) and seizes a skimmer |
| **Secure the cash as evidence** | Takes the piles of an opened ATM; nobody is paid |
| **Seize the drill** | Pulls a running drill off: the robbery fails and the robber loses the drill |
| **GPS tracker** | A pulled ATM with a tracker shows a live blip that follows it, until the robber removes the tracker |

---

## Troubleshooting

| Problem | Solution |
|---|---|
| "You are not allowed to open the ATM admin panel" | Add your identifier to `Config.Admin.identifiers` in `config/schema.lua`, or check that your framework admin group is in `Config.Admin.groups` |
| "This ATM cannot be robbed until an admin approves it" | It is an MLO ATM that registered itself. Approve it in `/atmadmin` > **ATMs**, or register it with **Register aimed ATM** |
| An MLO ATM does nothing at all | Its model is unknown. Add it in `/atmadmin` > **ATMs** > **Add custom model** |
| "Not enough police on duty" | Lower `Config.Police.minPolice`, or check `Config.Police.jobs` and `requireDuty` |
| "Item not found" or the tools do nothing | Read the startup report and paste the missing items (see [Items](#items)). On ESX restart once after the rows were inserted |
| Items show an empty picture | Copy the PNGs from `gfx-atm/web/images/` into your inventory's image folder |
| Robberies pay cash instead of dirty money | Neither the reward item nor `black_money` exists on your server; the console says so. Add the item or set `Config.Rewards.type` |
| The cassette is empty | The server's daily budget is used up (`Config.Budget.serverDaily`). It resets at `resetHour` |
| "You cannot carry any more dirty money today" | The player's daily cap (`Config.Budget.playerDaily`) |
| "Not fast enough" with the rope | Hit the cable at speed: at least `breakSpeed` along the cable when it snaps tight |
| "This ATM is bolted too deep to pull out" | That ATM type is off in `Config.Methods.rope.pullable` |
| The rope cannot be tied to a vehicle | Stop the vehicle first. Bikes, motorcycles, boats, aircraft and trains are refused |
| Card + PIN mode does nothing | Your inventory needs item metadata support in gfx-lib. The console prints a warning when the mode is switched off for that reason |
| ATMs keep the game's model and use placeholder rendering instead of the split models | That type's models are missing from `stream/` (the startup report names them), or `Config.Props.mode` is `'placeholder'` |
| ATM screens are too bright at night | Lower `Config.Props.screenLight.night` |
| No target option on the ATM | `ox_target` or `qb-target` must run; otherwise walk up and use the E prompt |
| `/atmdev` says the dev tools are off | Set `Config.Debug = true` or add `setr gfx-atm_dev 1` to `server.cfg` |
