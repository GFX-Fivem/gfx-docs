# GFX Doorlock & Locksmith Job

A complete doorlock for FiveM roleplay servers: doors grouped into buildings that pass their rules down, lockdowns and court seals, opening hours, keypads, card readers and retina scanners with live screens on real props, physical keys and keyrings, breaching, intercoms, a phone app, and a locksmith job with two shops. It moves your doors over from the doorlock you use today and keeps scripts written for ox_doorlock or qb-doorlock working.

**[Get it on gfxscripts.com](https://gfxscripts.com/package/7781169)**

## Info

| Key | Value |
|---|---|
| **Name** | gfx-doorlock |
| **Author** | GFX Development |
| **Version** | 1.3.0 |
| **FX Version** | Cerulean |
| **Game** | GTA5 |
| **Lua 5.4** | Yes |
| **Side** | Client + Server |
| **UI** | NUI (React admin panel, creator, overlays) + DUI screens on props |
| **Frameworks** | ESX, QBCore, Qbox (through gfx-lib); access rules without a framework work standalone |
| **Languages** | English, Turkish, German, French, Spanish |
| **Escrow** | Yes. Config, locales, the integration files and the API stay open. An open source version is sold too |

## Description

Admins build doors in game: `/doorcreate` opens a free camera, you click the door leaves, set the point players use and fill in a form. Every door is kept in the database and edited from the admin panel (`/doorlock`), never in a config file.

Doors sit in **buildings**, and buildings sit in other buildings. A door can take the rules of every building above it, so "police, grade 2 and up" is set once on the station and every door inside follows. A building can be locked, put in **lockdown** for a set time, or **sealed** by an organisation with a reason; a sealed door shows a padlock with a countdown and opens for nobody.

Doors can open on a **schedule** (shop hours, with dated exceptions), ask for a **passcode**, take a **keycard** with a minimum level, read a character's **fingerprint or retina**, open with a **physical key** cut for that door, or be **lockpicked** with a minigame that plays differently per pick. Police can **ram**, blow or hack a door open; a forced door stays open until it is repaired.

The way a door shows itself is picked per door and per feature: **immersive** (a keypad, card reader or scanner prop next to the door with a live screen), **3d** (text over the door) or **ui** (an overlay). When a mode cannot show something it falls back to the next one. The screen interfaces (panel, overlay, creator, passcode, lockpick, shop, locksmith) come in two styles, **Glass** or **GFX BLOCK**, switched from the panel.

Players with the locksmith job take **contracts** around the city: rekey a home, fit a deadbolt or keypad lock, crack a customer's safe. They level up, order supplies to the shop, and a boss runs the staff and the company account.

---

## Dependencies

| Dependency | Purpose |
|---|---|
| **gfx-lib** 1.8.0+ | Framework, inventory, notify, target and dispatch bridge (required). 1.9.0+ for the locksmith stash |
| **oxmysql** | Database (or another SQL resource gfx-lib supports) |
| **A target script** | Optional: `ox_target`, `qb-target`, `sleepless_interact`, `interact`, or your own. Without one, doors use a key prompt |
| **A voice resource** | Optional, for intercom calls: pma-voice, saltychat, tokovoip, mumble-voip or yaca |
| **gfx-phone** | Optional, for the Locks phone app |
| **OP Gangs** (`op-crime`) | Optional, for the Organisation and Turf access rules |
| **A dispatch script** | Optional, for police alerts (found through gfx-lib). Without one, on-duty police get a notification |
| **Game build 2699+** | The status panel uses a keypad prop from that build |

---

## Installation

### 1. Stop your old doorlock

Stop `ox_doorlock`, `qb-doorlock`, `nui_doorlock`, `esx_doorlock` or any other doorlock. Two doorlocks fight over the same doors. Do not delete it yet: gfx-doorlock reads its doors in step 6.

### 2. Copy the files

Put these folders in your resources:

| Folder | What it is |
|---|---|
| `gfx-doorlock` | The script |
| `gfx-locksmith-map` | The big locksmith shop on Carson Ave, Davis (a map) |
| `gfx-locksmith-map-small` | The small locksmith shop at Vespucci Beach (a map) |

Leave out a shop you do not want. Each shop only works while its map runs.

### 3. server.cfg

```cfg
ensure oxmysql
ensure gfx-lib
ensure gfx-locksmith-map
ensure gfx-locksmith-map-small
ensure gfx-doorlock
```

`gfx-lib` must start before `gfx-doorlock`. The two shop maps replace parts of the base game's map: start them with the server and never restart them while players are in game.

### 4. Add the items

Paste the items into your inventory and copy the pictures from `gfx-doorlock/item_icons/` into its image folder. The [Items](#items) section below has a block ready for every inventory. On QBCore with qb, ps or lj-inventory, and on ESX with its own inventory, gfx-lib adds the items by itself; you still copy the pictures.

### 5. Start the server

The database tables are created on the first start. If you prefer to run the SQL yourself, `sql/gfx-doorlock.sql` has the same schema.

| Table | Holds |
|---|---|
| `gfx_doorlock_doors` | Doors, their options and rules |
| `gfx_doorlock_buildings` | Buildings, their rules, schedules and who may lock them down |
| `gfx_doorlock_state` | Last locked state of doors that keep it over a restart |
| `gfx_doorlock_flags` | Active lockdowns, seals and forced doors |
| `gfx_doorlock_logs` | Door logs |
| `gfx_doorlock_phone` | Phones paired with doors |

### 6. Open the panel

Join as an admin and run `/doorlock`.

- The first time, gfx-doorlock looks for the doorlock your server used before and offers to move its doors (see [Moving from another doorlock](#moving-from-another-doorlock)).
- The **Self-test** page checks gfx-lib, the framework, the database, the inventory and its metadata support, the target script, dispatch, the Discord bot, a doorlock still running next to it, doors without rules and leaves used by two doors.

Admins are recognised through gfx-lib: ESX groups, QBCore and Qbox permissions, txAdmin and ACE. To make another group an admin of the doorlock:

```cfg
add_ace group.mod gfxdoorlock.admin allow
```

### 7. Create the locksmith job

The locksmith job is `locksmith` (`Config.Locksmith.jobs`). On QBCore it is added at start when the server does not have it. On ESX and Qbox create it in your framework with its grades.

---

## Items

`lockpick` and `advancedlockpick` are not in these blocks: they are standard items your server already has. If it does not, add them under those names. If you renamed an item in `config.lua`, use your name here too.

| Inventory | Block | Paste into | Pictures go in |
|---|---|---|---|
| qb-inventory, ps-inventory, lj-inventory | none needed, or [A](#block-a-qbcore-format) to set them by hand | `qb-core/shared/items.lua` | `html/images/` of the inventory |
| qs-inventory | [A](#block-a-qbcore-format) | `qs-inventory/shared/items.lua` (ESX, Qbox) or `qb-core/shared/items.lua` (QBCore) | `qs-inventory/web/dist/images/` |
| codem-inventory (mInventory Remake) | [A](#block-a-qbcore-format) | `codem-inventory/config/itemlist.lua` | the folder that holds its other item pictures |
| tgiann-inventory | [A](#block-a-qbcore-format) | `items.lua` in `tgiann-inventory/items/` | `inventory_images/images/` |
| ox_inventory (Qbox) | [B](#block-b-ox-format) | `ox_inventory/data/items.lua` | `ox_inventory/web/images/` |
| codem-inventoryv2 (Inventory AIO) | [B](#block-b-ox-format) | `data/items.lua` | `codem-inventory-images/images/` |
| core_inventory on QBCore | [C](#block-c-core_inventory-on-qbcore) | `qb-core/shared/items.lua` | `core_inventory/html/img/` |
| core_inventory on ESX or Qbox | [D](#block-d-core_inventory-on-esx-or-qbox) | `core_inventory/data/items.lua` (`UseItemsFile = true`, `ItemsFileMode = 'ox'`) | `core_inventory/html/img/` |
| aty_inventory | [E](#block-e-aty_inventory) | `aty_inventory/data/items.lua` | `aty_inventory/ui/images/` |
| ak47_inventory | [F](#block-f-ak47_inventory) | `shared/items.lua` | the folder that holds its other item pictures |
| ESX with its own inventory | none needed, or [G](#block-g-esx-items-table) to set them by hand | the `items` table | your inventory's image folder |
| Anything else | [the item list](#every-item) | your inventory's item list | your inventory's image folder |

Paste inside the table that holds the items, not after it, then restart the server. A picture's file name is the item's name. These four items have no picture yet: `gfx_lock_cylinder`, `gfx_seal_kit`, `gfx_hack_device`, `gfx_door_repair_kit`.

### Block A: QBCore format

```lua
['gfx_keycard'] = { name = 'gfx_keycard', label = 'Keycard', weight = 10, type = 'item', image = 'gfx_keycard.png', unique = true, useable = false, shouldClose = true, description = 'Opens doors that accept its access level' },
['gfx_door_key'] = { name = 'gfx_door_key', label = 'Door key', weight = 20, type = 'item', image = 'gfx_door_key.png', unique = true, useable = false, shouldClose = true, description = 'A key cut for one door' },
['gfx_keyring'] = { name = 'gfx_keyring', label = 'Keyring', weight = 50, type = 'item', image = 'gfx_keyring.png', unique = true, useable = true, shouldClose = true, description = 'Carries many keys as one item' },
['gfx_key_blank'] = { name = 'gfx_key_blank', label = 'Key blank', weight = 20, type = 'item', image = 'gfx_key_blank.png', unique = false, useable = true, shouldClose = true, description = 'Cuts a key for a door you can open' },
['gfx_lock_cylinder'] = { name = 'gfx_lock_cylinder', label = 'Lock cylinder', weight = 150, type = 'item', image = 'gfx_lock_cylinder.png', unique = false, useable = false, shouldClose = true, description = 'Used up when a locksmith rekeys a door' },
['gfx_seal_kit'] = { name = 'gfx_seal_kit', label = 'Seal kit', weight = 400, type = 'item', image = 'gfx_seal_kit.png', unique = false, useable = true, shouldClose = true, description = 'Padlock and tape for sealing a door' },
['gfx_battering_ram'] = { name = 'gfx_battering_ram', label = 'Battering ram', weight = 6000, type = 'item', image = 'gfx_battering_ram.png', unique = false, useable = false, shouldClose = true, description = 'Forces a locked door open' },
['gfx_breach_charge'] = { name = 'gfx_breach_charge', label = 'Breaching charge', weight = 500, type = 'item', image = 'gfx_breach_charge.png', unique = false, useable = false, shouldClose = true, description = 'Blows a locked door open' },
['gfx_hack_device'] = { name = 'gfx_hack_device', label = 'Hacking device', weight = 500, type = 'item', image = 'gfx_hack_device.png', unique = false, useable = true, shouldClose = true, description = 'Hacks an electronic lock' },
['gfx_door_repair_kit'] = { name = 'gfx_door_repair_kit', label = 'Door repair kit', weight = 1500, type = 'item', image = 'gfx_door_repair_kit.png', unique = false, useable = false, shouldClose = true, description = 'Mends a forced door' },
['gfx_lsm_keypad'] = { name = 'gfx_lsm_keypad', label = 'Keypad lock', weight = 600, type = 'item', image = 'gfx_lsm_keypad.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith part: keypad lock' },
['gfx_lsm_deadbolt'] = { name = 'gfx_lsm_deadbolt', label = 'Deadbolt', weight = 800, type = 'item', image = 'gfx_lsm_deadbolt.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith part: deadbolt' },
['gfx_lsm_cylinder'] = { name = 'gfx_lsm_cylinder', label = 'Lock cylinder', weight = 200, type = 'item', image = 'gfx_lsm_cylinder.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith part: lock cylinder' },
['gfx_lsm_keyblank'] = { name = 'gfx_lsm_keyblank', label = 'Key blank', weight = 20, type = 'item', image = 'gfx_lsm_keyblank.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith part: key blank' },
['gfx_lsm_toolkit'] = { name = 'gfx_lsm_toolkit', label = 'Locksmith toolkit', weight = 1500, type = 'item', image = 'gfx_lsm_toolkit.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith tool' },
['gfx_lsm_pinkit'] = { name = 'gfx_lsm_pinkit', label = 'Pin kit', weight = 300, type = 'item', image = 'gfx_lsm_pinkit.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith tool' },
['gfx_lsm_drill'] = { name = 'gfx_lsm_drill', label = 'Cordless drill', weight = 2500, type = 'item', image = 'gfx_lsm_drill.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith tool' },
['gfx_lsm_stethoscope'] = { name = 'gfx_lsm_stethoscope', label = 'Stethoscope', weight = 200, type = 'item', image = 'gfx_lsm_stethoscope.png', unique = false, useable = false, shouldClose = true, description = 'Locksmith tool' },
```

### Block B: ox format

Items marked `consume = 0` are removed by the script when it needs to, so the inventory must not take them on use.

```lua
['gfx_keycard'] = { label = 'Keycard', weight = 10, stack = false, close = true, description = 'Opens doors that accept its access level' },
['gfx_door_key'] = { label = 'Door key', weight = 20, stack = false, close = true, description = 'A key cut for one door' },
['gfx_keyring'] = { label = 'Keyring', weight = 50, stack = false, close = true, consume = 0, description = 'Carries many keys as one item' },
['gfx_key_blank'] = { label = 'Key blank', weight = 20, stack = true, close = true, consume = 0, description = 'Cuts a key for a door you can open' },
['gfx_lock_cylinder'] = { label = 'Lock cylinder', weight = 150, stack = true, close = true, description = 'Used up when a locksmith rekeys a door' },
['gfx_seal_kit'] = { label = 'Seal kit', weight = 400, stack = true, close = true, consume = 0, description = 'Padlock and tape for sealing a door' },
['gfx_battering_ram'] = { label = 'Battering ram', weight = 6000, stack = true, close = true, description = 'Forces a locked door open' },
['gfx_breach_charge'] = { label = 'Breaching charge', weight = 500, stack = true, close = true, description = 'Blows a locked door open' },
['gfx_hack_device'] = { label = 'Hacking device', weight = 500, stack = true, close = true, consume = 0, description = 'Hacks an electronic lock' },
['gfx_door_repair_kit'] = { label = 'Door repair kit', weight = 1500, stack = true, close = true, description = 'Mends a forced door' },
['gfx_lsm_keypad'] = { label = 'Keypad lock', weight = 600, stack = true, close = true, description = 'Locksmith part: keypad lock' },
['gfx_lsm_deadbolt'] = { label = 'Deadbolt', weight = 800, stack = true, close = true, description = 'Locksmith part: deadbolt' },
['gfx_lsm_cylinder'] = { label = 'Lock cylinder', weight = 200, stack = true, close = true, description = 'Locksmith part: lock cylinder' },
['gfx_lsm_keyblank'] = { label = 'Key blank', weight = 20, stack = true, close = true, description = 'Locksmith part: key blank' },
['gfx_lsm_toolkit'] = { label = 'Locksmith toolkit', weight = 1500, stack = true, close = true, description = 'Locksmith tool' },
['gfx_lsm_pinkit'] = { label = 'Pin kit', weight = 300, stack = true, close = true, description = 'Locksmith tool' },
['gfx_lsm_drill'] = { label = 'Cordless drill', weight = 2500, stack = true, close = true, description = 'Locksmith tool' },
['gfx_lsm_stethoscope'] = { label = 'Stethoscope', weight = 200, stack = true, close = true, description = 'Locksmith tool' },
```

### Block C: core_inventory on QBCore

`category` must exist in `Config.ItemCategories`. `x` and `y` are the size in the grid: change them if you want bigger items to take more room.

```lua
['gfx_keycard'] = { name = 'gfx_keycard', label = 'Keycard', weight = 10, type = 'item', image = 'gfx_keycard.png', unique = true, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Opens doors that accept its access level' },
['gfx_door_key'] = { name = 'gfx_door_key', label = 'Door key', weight = 20, type = 'item', image = 'gfx_door_key.png', unique = true, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'A key cut for one door' },
['gfx_keyring'] = { name = 'gfx_keyring', label = 'Keyring', weight = 50, type = 'item', image = 'gfx_keyring.png', unique = true, useable = true, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Carries many keys as one item' },
['gfx_key_blank'] = { name = 'gfx_key_blank', label = 'Key blank', weight = 20, type = 'item', image = 'gfx_key_blank.png', unique = false, useable = true, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Cuts a key for a door you can open' },
['gfx_lock_cylinder'] = { name = 'gfx_lock_cylinder', label = 'Lock cylinder', weight = 150, type = 'item', image = 'gfx_lock_cylinder.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Used up when a locksmith rekeys a door' },
['gfx_seal_kit'] = { name = 'gfx_seal_kit', label = 'Seal kit', weight = 400, type = 'item', image = 'gfx_seal_kit.png', unique = false, useable = true, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Padlock and tape for sealing a door' },
['gfx_battering_ram'] = { name = 'gfx_battering_ram', label = 'Battering ram', weight = 6000, type = 'item', image = 'gfx_battering_ram.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Forces a locked door open' },
['gfx_breach_charge'] = { name = 'gfx_breach_charge', label = 'Breaching charge', weight = 500, type = 'item', image = 'gfx_breach_charge.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Blows a locked door open' },
['gfx_hack_device'] = { name = 'gfx_hack_device', label = 'Hacking device', weight = 500, type = 'item', image = 'gfx_hack_device.png', unique = false, useable = true, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Hacks an electronic lock' },
['gfx_door_repair_kit'] = { name = 'gfx_door_repair_kit', label = 'Door repair kit', weight = 1500, type = 'item', image = 'gfx_door_repair_kit.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Mends a forced door' },
['gfx_lsm_keypad'] = { name = 'gfx_lsm_keypad', label = 'Keypad lock', weight = 600, type = 'item', image = 'gfx_lsm_keypad.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: keypad lock' },
['gfx_lsm_deadbolt'] = { name = 'gfx_lsm_deadbolt', label = 'Deadbolt', weight = 800, type = 'item', image = 'gfx_lsm_deadbolt.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: deadbolt' },
['gfx_lsm_cylinder'] = { name = 'gfx_lsm_cylinder', label = 'Lock cylinder', weight = 200, type = 'item', image = 'gfx_lsm_cylinder.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: lock cylinder' },
['gfx_lsm_keyblank'] = { name = 'gfx_lsm_keyblank', label = 'Key blank', weight = 20, type = 'item', image = 'gfx_lsm_keyblank.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: key blank' },
['gfx_lsm_toolkit'] = { name = 'gfx_lsm_toolkit', label = 'Locksmith toolkit', weight = 1500, type = 'item', image = 'gfx_lsm_toolkit.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
['gfx_lsm_pinkit'] = { name = 'gfx_lsm_pinkit', label = 'Pin kit', weight = 300, type = 'item', image = 'gfx_lsm_pinkit.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
['gfx_lsm_drill'] = { name = 'gfx_lsm_drill', label = 'Cordless drill', weight = 2500, type = 'item', image = 'gfx_lsm_drill.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
['gfx_lsm_stethoscope'] = { name = 'gfx_lsm_stethoscope', label = 'Stethoscope', weight = 200, type = 'item', image = 'gfx_lsm_stethoscope.png', unique = false, useable = false, shouldClose = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
```

### Block D: core_inventory on ESX or Qbox

```lua
['gfx_keycard'] = { label = 'Keycard', weight = 10, stack = false, close = true, x = 1, y = 1, category = 'misc', description = 'Opens doors that accept its access level' },
['gfx_door_key'] = { label = 'Door key', weight = 20, stack = false, close = true, x = 1, y = 1, category = 'misc', description = 'A key cut for one door' },
['gfx_keyring'] = { label = 'Keyring', weight = 50, stack = false, close = true, consume = 0, x = 1, y = 1, category = 'misc', description = 'Carries many keys as one item' },
['gfx_key_blank'] = { label = 'Key blank', weight = 20, stack = true, close = true, consume = 0, x = 1, y = 1, category = 'misc', description = 'Cuts a key for a door you can open' },
['gfx_lock_cylinder'] = { label = 'Lock cylinder', weight = 150, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Used up when a locksmith rekeys a door' },
['gfx_seal_kit'] = { label = 'Seal kit', weight = 400, stack = true, close = true, consume = 0, x = 1, y = 1, category = 'misc', description = 'Padlock and tape for sealing a door' },
['gfx_battering_ram'] = { label = 'Battering ram', weight = 6000, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Forces a locked door open' },
['gfx_breach_charge'] = { label = 'Breaching charge', weight = 500, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Blows a locked door open' },
['gfx_hack_device'] = { label = 'Hacking device', weight = 500, stack = true, close = true, consume = 0, x = 1, y = 1, category = 'misc', description = 'Hacks an electronic lock' },
['gfx_door_repair_kit'] = { label = 'Door repair kit', weight = 1500, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Mends a forced door' },
['gfx_lsm_keypad'] = { label = 'Keypad lock', weight = 600, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: keypad lock' },
['gfx_lsm_deadbolt'] = { label = 'Deadbolt', weight = 800, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: deadbolt' },
['gfx_lsm_cylinder'] = { label = 'Lock cylinder', weight = 200, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: lock cylinder' },
['gfx_lsm_keyblank'] = { label = 'Key blank', weight = 20, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith part: key blank' },
['gfx_lsm_toolkit'] = { label = 'Locksmith toolkit', weight = 1500, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
['gfx_lsm_pinkit'] = { label = 'Pin kit', weight = 300, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
['gfx_lsm_drill'] = { label = 'Cordless drill', weight = 2500, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
['gfx_lsm_stethoscope'] = { label = 'Stethoscope', weight = 200, stack = true, close = true, x = 1, y = 1, category = 'misc', description = 'Locksmith tool' },
```

### Block E: aty_inventory

```lua
gfx_keycard = { label = 'Keycard', weight = 10, stack = 1, category = 'tool', close = true, description = 'Opens doors that accept its access level' },
gfx_door_key = { label = 'Door key', weight = 20, stack = 1, category = 'tool', close = true, description = 'A key cut for one door' },
gfx_keyring = { label = 'Keyring', weight = 50, stack = 1, category = 'tool', usable = true, close = true, description = 'Carries many keys as one item' },
gfx_key_blank = { label = 'Key blank', weight = 20, stack = 10, category = 'tool', usable = true, close = true, description = 'Cuts a key for a door you can open' },
gfx_lock_cylinder = { label = 'Lock cylinder', weight = 150, stack = 10, category = 'tool', close = true, description = 'Used up when a locksmith rekeys a door' },
gfx_seal_kit = { label = 'Seal kit', weight = 400, stack = 10, category = 'tool', usable = true, close = true, description = 'Padlock and tape for sealing a door' },
gfx_battering_ram = { label = 'Battering ram', weight = 6000, stack = 10, category = 'tool', close = true, description = 'Forces a locked door open' },
gfx_breach_charge = { label = 'Breaching charge', weight = 500, stack = 10, category = 'tool', close = true, description = 'Blows a locked door open' },
gfx_hack_device = { label = 'Hacking device', weight = 500, stack = 10, category = 'tool', usable = true, close = true, description = 'Hacks an electronic lock' },
gfx_door_repair_kit = { label = 'Door repair kit', weight = 1500, stack = 10, category = 'tool', close = true, description = 'Mends a forced door' },
gfx_lsm_keypad = { label = 'Keypad lock', weight = 600, stack = 10, category = 'tool', close = true, description = 'Locksmith part: keypad lock' },
gfx_lsm_deadbolt = { label = 'Deadbolt', weight = 800, stack = 10, category = 'tool', close = true, description = 'Locksmith part: deadbolt' },
gfx_lsm_cylinder = { label = 'Lock cylinder', weight = 200, stack = 10, category = 'tool', close = true, description = 'Locksmith part: lock cylinder' },
gfx_lsm_keyblank = { label = 'Key blank', weight = 20, stack = 10, category = 'tool', close = true, description = 'Locksmith part: key blank' },
gfx_lsm_toolkit = { label = 'Locksmith toolkit', weight = 1500, stack = 10, category = 'tool', close = true, description = 'Locksmith tool' },
gfx_lsm_pinkit = { label = 'Pin kit', weight = 300, stack = 10, category = 'tool', close = true, description = 'Locksmith tool' },
gfx_lsm_drill = { label = 'Cordless drill', weight = 2500, stack = 10, category = 'tool', close = true, description = 'Locksmith tool' },
gfx_lsm_stethoscope = { label = 'Stethoscope', weight = 200, stack = 10, category = 'tool', close = true, description = 'Locksmith tool' },
```

### Block F: ak47_inventory

```lua
['gfx_keycard'] = { name = 'gfx_keycard', label = 'Keycard', weight = 10, type = 'item', close = true, stacksize = 1 },
['gfx_door_key'] = { name = 'gfx_door_key', label = 'Door key', weight = 20, type = 'item', close = true, stacksize = 1 },
['gfx_keyring'] = { name = 'gfx_keyring', label = 'Keyring', weight = 50, type = 'item', close = true, stacksize = 1 },
['gfx_key_blank'] = { name = 'gfx_key_blank', label = 'Key blank', weight = 20, type = 'item', close = true, stacksize = 10 },
['gfx_lock_cylinder'] = { name = 'gfx_lock_cylinder', label = 'Lock cylinder', weight = 150, type = 'item', close = true, stacksize = 10 },
['gfx_seal_kit'] = { name = 'gfx_seal_kit', label = 'Seal kit', weight = 400, type = 'item', close = true, stacksize = 10 },
['gfx_battering_ram'] = { name = 'gfx_battering_ram', label = 'Battering ram', weight = 6000, type = 'item', close = true, stacksize = 10 },
['gfx_breach_charge'] = { name = 'gfx_breach_charge', label = 'Breaching charge', weight = 500, type = 'item', close = true, stacksize = 10 },
['gfx_hack_device'] = { name = 'gfx_hack_device', label = 'Hacking device', weight = 500, type = 'item', close = true, stacksize = 10 },
['gfx_door_repair_kit'] = { name = 'gfx_door_repair_kit', label = 'Door repair kit', weight = 1500, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_keypad'] = { name = 'gfx_lsm_keypad', label = 'Keypad lock', weight = 600, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_deadbolt'] = { name = 'gfx_lsm_deadbolt', label = 'Deadbolt', weight = 800, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_cylinder'] = { name = 'gfx_lsm_cylinder', label = 'Lock cylinder', weight = 200, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_keyblank'] = { name = 'gfx_lsm_keyblank', label = 'Key blank', weight = 20, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_toolkit'] = { name = 'gfx_lsm_toolkit', label = 'Locksmith toolkit', weight = 1500, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_pinkit'] = { name = 'gfx_lsm_pinkit', label = 'Pin kit', weight = 300, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_drill'] = { name = 'gfx_lsm_drill', label = 'Cordless drill', weight = 2500, type = 'item', close = true, stacksize = 10 },
['gfx_lsm_stethoscope'] = { name = 'gfx_lsm_stethoscope', label = 'Stethoscope', weight = 200, type = 'item', close = true, stacksize = 10 },
```

### Block G: ESX items table

Weights here are kilograms.

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`) VALUES
  ('gfx_keycard', 'Keycard', 1),
  ('gfx_door_key', 'Door key', 1),
  ('gfx_keyring', 'Keyring', 1),
  ('gfx_key_blank', 'Key blank', 1),
  ('gfx_lock_cylinder', 'Lock cylinder', 1),
  ('gfx_seal_kit', 'Seal kit', 1),
  ('gfx_battering_ram', 'Battering ram', 6),
  ('gfx_breach_charge', 'Breaching charge', 1),
  ('gfx_hack_device', 'Hacking device', 1),
  ('gfx_door_repair_kit', 'Door repair kit', 2),
  ('gfx_lsm_keypad', 'Keypad lock', 1),
  ('gfx_lsm_deadbolt', 'Deadbolt', 1),
  ('gfx_lsm_cylinder', 'Lock cylinder', 1),
  ('gfx_lsm_keyblank', 'Key blank', 1),
  ('gfx_lsm_toolkit', 'Locksmith toolkit', 2),
  ('gfx_lsm_pinkit', 'Pin kit', 1),
  ('gfx_lsm_drill', 'Cordless drill', 3),
  ('gfx_lsm_stethoscope', 'Stethoscope', 1);
```

### Every item

Weights are grams. Unique items hold their own data (a key's door, a card's level), so they must not stack.

| Item | Label | Weight | Unique | Usable | What it is for |
|---|---|---|---|---|---|
| `gfx_keycard` | Keycard | 10 | yes | no | Opens doors that accept its access level |
| `gfx_door_key` | Door key | 20 | yes | no | A key cut for one door |
| `gfx_keyring` | Keyring | 50 | yes | yes | Carries many keys as one item |
| `gfx_key_blank` | Key blank | 20 | no | yes | Cuts a key for a door you can open |
| `gfx_lock_cylinder` | Lock cylinder | 150 | no | no | Used up when a locksmith rekeys a door |
| `gfx_seal_kit` | Seal kit | 400 | no | yes | Padlock and tape for sealing a door |
| `gfx_battering_ram` | Battering ram | 6000 | no | no | Forces a locked door open |
| `gfx_breach_charge` | Breaching charge | 500 | no | no | Blows a locked door open |
| `gfx_hack_device` | Hacking device | 500 | no | yes | Hacks an electronic lock |
| `gfx_door_repair_kit` | Door repair kit | 1500 | no | no | Mends a forced door |
| `gfx_lsm_keypad` | Keypad lock | 600 | no | no | Locksmith part: keypad lock |
| `gfx_lsm_deadbolt` | Deadbolt | 800 | no | no | Locksmith part: deadbolt |
| `gfx_lsm_cylinder` | Lock cylinder | 200 | no | no | Locksmith part: lock cylinder |
| `gfx_lsm_keyblank` | Key blank | 20 | no | no | Locksmith part: key blank |
| `gfx_lsm_toolkit` | Locksmith toolkit | 1500 | no | no | Locksmith tool |
| `gfx_lsm_pinkit` | Pin kit | 300 | no | no | Locksmith tool |
| `gfx_lsm_drill` | Cordless drill | 2500 | no | no | Locksmith tool |
| `gfx_lsm_stethoscope` | Stethoscope | 200 | no | no | Locksmith tool |

---

## Moving from another doorlock

The first time an admin opens the panel, gfx-doorlock looks for the doorlock the server used before, started or stopped (folders renamed `-main` or `-master` too), and asks whether to move the doors it found. You see a preview first, then confirm. Nothing moves without that confirmation, and the old resource is only read: never changed, stopped or deleted. **Don't migrate** stops the question; **Panel > Import > Doorlock scripts on this server** scans again at any time.

| Doorlock | Read from |
|---|---|
| ox_doorlock (also Qbox) | `ox_doorlock` table |
| qb-doorlock (1.x and 2.x), frkn-doorlock | `config.lua` + `configs/*.lua` |
| esx_doorlock (every version), nui_doorlock | `config.lua` + `configs/**/*.lua` |
| jaksam's Doors Creator | `doorscreator_doors` + `doorscreator_buildings` tables |
| cd_doorlock (Codesign), gabz-doorlock | `JSON files/door_data.json` |
| Doorlock Creator (Quasar) | `qs_doorlocks` table |
| guille_doorlock | `Server/Files/Doors.json` |
| Badger_Doorlock | `config.lua` (Discord roles from `Config.Roles`) |
| kk-doorlock, xd_doorlock, ND_Doorlocks | `config.lua` |
| vRP_doorsControl, vrp_doors, Creative `doors` | `config.lua` or the door table in the server script |
| rcore_doorlock, tgiann-doorlock | detected and listed, not read: their data format is not public |

- Database doorlocks are offered even after their folder was deleted, as long as the table is still there.
- cd_doorlock 2.1.1+ with its SQL option keeps doors in a table that is not documented. Only `door_data.json` is read, so doors added after the switch to SQL are not in it.
- vRP permissions become group conditions with the same name. Check them in the preview.
- Doors from another doorlock are often saved up to a metre off the real door (qb-doorlock's own MRPD doors are). A leaf with no door of its model on its spot is moved onto the nearest free one within `Config.LeafSnap.radius` on every client. When an admin walks past, the fix is saved to the database (logged as `admin_leaf_snap`); an interaction point that was the leaf's own spot moves with it. `/doordebug` shows how far each leaf was moved.

**Panel > Import** also takes pasted data:

| Source | What it reads |
|---|---|
| `ox_db` | The `ox_doorlock` table in the same database |
| `ox_sql` | An ox_doorlock SQL dump or JSON export |
| `qb_config` | qb-doorlock config files (`Config.DoorList['name'] = {...}`) |
| `nui_config` | nui_doorlock / esx_doorlock config lists |
| `qb_states` | qb-doorlock `doorstates.json` (saved locked states) |
| `gfx_preset` | A GFX door preset for a map (see [Presets](#mlo-presets)) |

Every import has a preview that lists what will be created, what is skipped and every field that has no equivalent. Old ox ids and qb names are kept on the doors, so heists that call `exports.ox_doorlock` or `qb-doorlock:server:updateState` find the same doors. **Panel > Import > Export** writes all doors back in ox_doorlock format.

---

## Admin panel

`/doorlock` opens the panel. Its settings are saved to the server and override `config.lua`.

| Page | What it does |
|---|---|
| **Doors** | Every door, its state and who can open it. Open a door to edit its type, leaves, rules, schedule, presentation, keys, breaching, intercom and phone settings; lock or unlock it; give keys; rekey it; see its paired phones |
| **Buildings** | Group doors, share rules and schedules, start lockdowns and seals |
| **Logs** | Who opened, locked or tried which door, with filters |
| **Import** | Bring doors over from another doorlock or a preset, export to ox_doorlock format |
| **Appearance** | How doors show themselves by default (immersive, 3d, ui) and per feature, and the interface style (Glass or GFX BLOCK) for every player |
| **Locksmith** | Work spots, the public shop and its points, what each job needs, levels and XP |
| **Settings** | Server-wide options saved from the panel, over `config.lua` |
| **Self-test** | What the server detected and what needs attention |

### The creator

`/doorcreate`, or **New door** in the panel, opens the creator:

1. A free camera flies around the area. Click the door leaves the door is made of (one for a single door, two for a double door, more for a multi-leaf door).
2. Set the point players use the door from, and the props next to it (a keypad, card reader or scanner, an exit button inside, intercom units).
3. Fill in the form: name, type, building, rules, options. Save.

A prop on the inside wall right at an MLO's door frame is put into the room in front of its face, so it is drawn from inside. A prop on the street side stays outside.

Door types: `single`, `double`, `multi` (three or more leaves as one door), `sliding`, `double_sliding`, `garage`, `gate`, `vault` (a heavy door turned by script).

---

## Commands

| Command | Who | What |
|---|---|---|
| `/doorlock` | admin | Opens the admin panel |
| `/doorcreate` | admin | Opens the creator |
| `/doorwhy [door] [player]` | anyone (others' doors and players: admin) | Explains, step by step, why the nearest door does or does not open |
| `/lockdown <building> [minutes] [reason]` | lockdown roles | Starts a lockdown, or lifts the active one |
| `/doorseal <reason>` | seal roles | Seals the nearest door (a padlock goes on, the time is set on it) |
| `/doorunseal` | seal roles | Removes the seal from the nearest door |
| `/doorswitch <name> on\|off` | admin | Flips a named switch (see [Switches](#switches)) |
| `/doorswitch place <name> [job,job]` | admin | Puts a switch point where you stand |
| `/doorswitch clear <name>` | admin | Removes a switch's points |
| `/locksmith` | locksmith job | Opens the locksmith office anywhere |
| `/locksmithcancel` | locksmith job | Cancels the current contract |
| `/doorsound` | admin | Plays the lock sound candidates to pick one by ear |
| `/doordebug` | admin | Prints the nearest door's state to the F8 console, with how far each leaf was moved onto the real door |

Command names are in `Config.Commands` (and `Config.Locksmith.office.command`).

### Keys

Players can rebind every key in **GTA Settings > Key Bindings > FiveM**.

| Key | What | Config |
|---|---|---|
| `E` | Lock / unlock the door the prompt is on | `Config.InteractKey` |
| `G` | Pick the lock of the nearest door that allows it | `Config.LockpickKey` |
| `K` | Knock on a locked door (not on a door that turned knocking off) | `Config.KnockKey` |
| `J` | Bring the camera to the door's screen prop | `Config.InspectKey` |
| `H` | Hack an electronic lock (with the hacking device) | `Config.Breach.hack.key` |
| `Y` | Garage remote: works the nearest garage door or gate from a vehicle | `Config.GarageRemote.key` |
| `N` | Talk during an intercom call (push to talk) | `Config.Intercom.talkKey` |

---

## Access rules

Each door has a list of **conditions**. With mode `any` one passing condition opens the door, with `all` every one must pass. Two more lists sit on top: `required` (must always pass) and `deny` (refuses when any passes). With `inherit` on, the rules of every building above the door are added.

The order of checks is: seal, lockdown, deny, required, admin bypass, conditions. `/doorwhy` shows each step for any player.

| Condition | Fields | Passes when |
|---|---|---|
| `job` | `name`, `minGrade?`, `onDuty?` | The player has the job at that grade or higher (on duty when asked) |
| `gang` | `name`, `minGrade?` | The player is in the gang at that grade or higher (or in an OP Gangs organisation of that name or number) |
| `group` | `name`, `minGrade?` | The job, the gang, (Qbox) any of the character's jobs or gangs, or an OP Gangs organisation of that name or number |
| `identifier` | `value` | The character's identifier / citizenid |
| `item` | `name`, `count?`, `metadata?`, `consume?` | The player carries the item (with that metadata; numbers are minimums) |
| `ace` | `value` | The player has the ACE permission |
| `discord` | `role` | The player has the Discord role (needs the bot in `server_config.lua`) |
| `admin` | | The player is a doorlock admin |
| `schedule` | `open` | The door's schedule window is open (or closed with `open = false`) |
| `switch` | `name`, `on` | A named switch is on (or off) |
| `biometric` | `value` | This character, read by a fingerprint or retina scanner |
| `org` | `id`, `label?`, `ranks?` | The player is in this OP Gangs organisation (with `ranks`: only those rank names) |
| `turf` | `id`, `label?` | The player's OP Gangs organisation controls this turf zone |
| `custom` | `name`, `args?` | Your own function returns true (see [Custom conditions](#custom-conditions)) |

**Keycards** are `item` conditions with metadata. Numbers are minimums, so this door opens for a level 2 card or higher:

```lua
{ type = 'item', name = 'gfx_keycard', metadata = { level = 2 } }
```

Metadata needs an inventory with metadata support in gfx-lib.

A door with no rules opens for everyone (`Config.OpenWithoutRules`), unless it has a passcode, a lockpick or physical keys: those are the way in.

### Schedules

A schedule is a list of windows (days and times) with dated exceptions. `unlock` opens the door during the window and locks it after; `restrict` only allows normal access during the window. Buildings have schedules too.

### Lockdowns and seals

- **Lockdown** locks every door of a building for a time or until lifted. Who may start one: the building's own list, else `Config.Lockdown.allowed`.
- **Seal** closes a door or a whole building with a reason and an organisation. It is put on with the seal kit item at the door, with `/doorseal`, or from the panel (`Config.Seal.method`). A padlock hangs on the door with the time left on its screen. With `Config.Seal.breakable` a seal can be broken with a lockpick (logged and alerted).
- Nothing opens a sealed door or one in lockdown: not rules, not heists, not a phone.

### OP Gangs

With OP Gangs running (`op-crime`, the resource name is `Config.OpGangs.resource`), two more rule types appear in the panel, which lists the organisations and turfs from op-crime. Without it both types are hidden.

- **Organisation** lets in one organisation's members, optionally only the ranks listed by name: `{ type = 'org', id = 3, ranks = { 'boss', 'underboss' } }`.
- **Turf** lets in whichever organisation controls a turf zone: `{ type = 'turf', id = 2 }`. The door changes owner with the turf, and the change is logged (`turf_changed`).
- **Gang** and **Group** rules also match an OP Gangs organisation by its name or number, so doors brought over from ox_doorlock with OP Gangs' groups keep working. Only a minimum grade of 0 works there: OP Gangs ranks are names.

The player's organisation is read from OP Gangs' state bags (`gangId`, `gangName`, `gangRankName`), with its exports as a fallback. The first answer of each export is printed to the server console once. The readers are in `server/server_open.lua` if your OP Gangs version answers differently.

---

## Configuration

Everything is in `config.lua`. Secrets are in `server/server_config.lua`. Settings changed in the panel's **Settings** page are saved on the server and win over `config.lua`.

### General

| Option | Default | Description |
|---|---|---|
| `Config.Locale` | `'en'` | `en`, `tr`, `de`, `fr`, `es`. Missing lines fall back to English |
| `Config.Debug` | `false` | Extra console output |
| `Config.AdminGroups` | `{ 'god', 'superadmin', 'admin' }` | Groups that open the panel and the creator |
| `Config.AdminAce` | `'gfxdoorlock.admin'` | An ACE that also makes a player an admin |
| `Config.AdminBypass` | `false` | Admins open every door that is not sealed or in lockdown |
| `Config.OpenWithoutRules` | `true` | A door without rules opens for everyone (false: for nobody) |
| `Config.DefaultPersist` | `'last'` | After a restart a door goes back to its default state (`'default'`), keeps its last state (`'last'`) or follows its schedule (`'schedule'`) |
| `Config.Timezone` | `nil` | `nil` = server time, else an hour offset from UTC (e.g. `3`) |
| `Config.Commands` | | Command names (`panel`, `creator`, `why`, `lockdown`, `seal`, `unseal`, `switch`) |
| `Config.OpGangs.resource` | `'op-crime'` | The OP Gangs resource, for the Organisation and Turf rules |

### Interaction

| Option | Default | Description |
|---|---|---|
| `Config.Interaction` | `'both'` | `'target'`, `'prompt'` (key near the door) or `'both'` |
| `Config.Target` | `'auto'` | `'auto'` (ox_target / qb-target through gfx-lib, else `sleepless_interact`, else `interact`), `'gfx-lib'`, `'sleepless_interact'`, `'interact'`, `'custom'` (`client/target_open.lua`) or `'none'` |
| `Config.InteractKey` | `'E'` | Lock / unlock key |
| `Config.LockpickKey` | `'G'` | Lockpick key |
| `Config.KnockKey` | `'K'` | Knock key |
| `Config.InspectKey` | `'J'` | Brings the camera to the door's screen prop |
| `Config.FreeLock` | `'opener'` | Who may lock an open electronic lock without the card or code: `'opener'`, `'anyone'` or `'off'` |
| `Config.Knock` | `cooldown = 6`, `soundRange = 15.0`, `notifyRange = 40.0` | Knocking: everyone near hears it, keyholders within `notifyRange` get a notification. `false`: no knocking anywhere. A door can turn it off for itself (Doors > Edit > General > Can be knocked on, `options.knock = false`) |
| `Config.DefaultDistance` | `2.0` | Metres from the door's point |
| `Config.TypeDistance` | `garage = 7.0`, `gate = 9.0` | Longer reach for doors used from a car |
| `Config.GarageRemote` | `enabled = true`, `key = 'Y'`, `range = 25.0` | Works the nearest garage door or gate from a vehicle |
| `Config.TargetIcon` | `'fas fa-door-closed'` | Icon of the target options |

### Lockpick, passcode, lockdown, seal

| Option | Default | Description |
|---|---|---|
| `Config.Lockpick.items` | `{ 'lockpick', 'advancedlockpick' }` | Items that pick locks |
| `Config.Lockpick.digital` | `false` | Electronic locks can be picked too (normally they are hacked) |
| `Config.Lockpick.itemBonus` | `{ advancedlockpick = 1 }` | An item makes the minigame this many steps easier |
| `Config.Lockpick.minigame` | `'auto'` | `'auto'`, `'gfx'` (built in), `'ox_lib'`, `'ps-ui'`, `'qb-lockpick'` or `'none'` |
| `Config.Lockpick.breakChance` | `25` | % the item breaks on a failed attempt |
| `Config.Lockpick.successChance` | `100` | % a won minigame opens the lock (lower adds a server roll) |
| `Config.Lockpick.alertChance` | `50` | % police are alerted |
| `Config.Lockpick.cooldown` | `10` | Seconds between attempts |
| `Config.Passcode.maxAttempts` | `3` | Wrong codes before a lockout |
| `Config.Passcode.lockoutSeconds` | `60` | Length of the lockout |
| `Config.Lockdown.allowed` | police, grade 3+ | Who may start a lockdown when the building does not say |
| `Config.Lockdown.defaultMinutes` | `0` | 0 = until lifted |
| `Config.Seal.allowed` | police, grade 3+ | Who may seal |
| `Config.Seal.method` | `'both'` | `'item'`, `'command'` or `'both'` |
| `Config.Seal.item` | `'gfx_seal_kit'` | The seal kit (used up when `consume = true`) |
| `Config.Seal.durations` | `{ 30, 60, 120, 360, 720, 1440, 4320, 0 }` | Minutes the padlock offers (0 = until lifted) |
| `Config.Seal.breakable` | `true` | A seal can be broken with a lockpick |

### Keys

| Option | Default | Description |
|---|---|---|
| `Config.Items.keycard` | `'gfx_keycard'` | Keycard item (metadata: `level`, `door?`, `building?`) |
| `Config.Keys.enabled` | `true` | Physical keys |
| `Config.Keys.item` | `'gfx_door_key'` | Key item (metadata: `serial`, `door`, `version`, `label`) |
| `Config.Keys.serials` | `true` | Every key cut gets its own serial (off: keys of one door stack) |
| `Config.Keys.keyring` | `'gfx_keyring'` | Carries many keys as one item (`keyringSize = 20`) |
| `Config.Keys.blank` | `'gfx_key_blank'` | Used at a door the player can open, it cuts a key for it |
| `Config.Keys.cylinder` | `'gfx_lock_cylinder'` | Used up by a locksmith's rekey |
| `Config.Keys.locksmithJobs` | `{ 'locksmith' }` | Who may rekey doors they can open |

A rekey raises the door's lock version: every old key stops working.

### Breaching

| Option | Default | Description |
|---|---|---|
| `Config.Breach.ram` | `gfx_battering_ram`, police, 3 hits | Battering ram. The prop follows the player's department (`props`) |
| `Config.Breach.explosive` | `gfx_breach_charge`, anyone, 15 s fuse | Breaching charge |
| `Config.Breach.hack` | `gfx_hack_device`, 8 s, opens for 15 s | Hacks an electronic lock (the door is not broken) |
| `Config.Breach.repair` | `gfx_door_repair_kit`, locksmiths too | Who mends a forced door; `autoMinutes` mends it by itself; `required = false`: a forced door is only unlocked |
| `Config.Breach.breakSeals` | `true` | A breach goes through a seal (and breaks it, logged) |
| `Config.Breach.alertJobs` | `{ 'police' }` | Who gets the alert (code `10-90`) |

Each door can turn breach methods off, or ask for its own items and jobs, in the panel.

### Intercom

| Option | Default | Description |
|---|---|---|
| `Config.Intercom.enabled` | `true` | A call panel outside, an answering unit inside |
| `Config.Intercom.voice` | `'auto'` | First running of pma-voice, saltychat, tokovoip, mumble-voip, yaca; or one by name; `false` = no voice |
| `Config.Intercom.pushToTalk` | `true` | Heard at the other end only while holding `talkKey`, at any distance and through a radio filter (pma-voice) |
| `Config.Intercom.speaker` | `enabled = true`, `range = 2.5` | Players near either end join the call |
| `Config.Intercom.video` | `enabled = true` | The inside unit shows the caller's face |
| `Config.Intercom.ringSeconds` / `talkSeconds` | `30` / `180` | Ring and call length |
| `Config.Intercom.openSeconds` | `6` | How long "Open the door" opens it |

### Phone app

| Option | Default | Description |
|---|---|---|
| `Config.Phone.enabled` | `true` | The Locks app on gfx-phone |
| `Config.Phone.preinstalled` | `false` | `true`: on every phone; `false`: a free download in the phone's app store |
| `Config.Phone.range` | `0.0` | Metres from the door the app works from (0 = anywhere) |
| `Config.Phone.recheck` | `true` | Using a door from the phone still needs its rules |
| `Config.Phone.maxGrants` | `25` | Paired doors per character |
| `Config.Phone.expireDays` | `0` | Days a pairing lasts (0 = until revoked) |
| `Config.Phone.camera` | `true` | Intercom door cameras can be watched in the app |

### Presentation

| Option | Default | Description |
|---|---|---|
| `Config.Presentation.default` | `'immersive'` | `'immersive'`, `'3d'` or `'ui'` |
| `Config.Presentation.style` | `'glass'` | The look of every screen interface (panel, overlay, creator, passcode, lockpick, shop, locksmith): `'glass'` (rounded, frosted) or `'block'` (GFX BLOCK: square, flat, slash cuts). Switched live from the panel (Appearance > Presentation > Interface style) for every player. Prop screens and the phone app keep their own look |
| `Config.Presentation.features` | `{ hint = 'ui' }` | Mode per feature: `hint`, `status`, `passcode`, `keycard`, `lockdown`, `seal`, `schedule`, `timer`, `lockout`, `progress`, `denied` |
| `Config.Presentation.hints` | `true` | Key hints ("[E] Lock") |
| `Config.Presentation.immersive.maxActive` | `4` | Live screens at the same time (nearest win) |
| `Config.Presentation.immersive.autoPlace` | `false` | A door without a placed prop gets one beside its first leaf |
| `Config.Presentation.immersive.theme` | green accent | Screen colours |
| `Config.Presentation.text3d` | | Distance, scale, font and colours of the world text |
| `Config.Presentation.ui` | `anchor = 'top-center'` | Where the overlay and the key hint bar sit |
| `Config.Presentation.timer.format` | `'auto'` | `auto`, `mm:ss`, `hh:mm:ss` or `words` |

The `props` table holds the measured screen positions of each prop model. Change it only together with the model.

### Other

| Option | Default | Description |
|---|---|---|
| `Config.Shop` | lockpicks, blanks, keyring, keycard | A shop anyone uses at the locksmith counters and at points set in the panel. `payment`: `'both'`, `'cash'` or `'bank'` |
| `Config.Sounds` | | Game sounds or your own files for lock, unlock, granted, denied, key, knock |
| `Config.Logs` | 30 days | Which actions are logged; `denied` is off (noisy); `turf` logs an OP Gangs turf behind a door changing hands |
| `Config.Compat` | `ox = true`, `qb = true` | See [ox_doorlock and qb-doorlock scripts](#ox_doorlock-and-qb-doorlock-scripts) |
| `Config.StreamCellSize` / `StreamRadius` | `64.0` / `1` | Doors are registered with the game only near the player |
| `Config.LeafSnap` | `enabled = true`, `radius = 1.5`, `save = true` | A leaf saved off the real door (common with imported doors) is moved onto the nearest door of its model within `radius` metres. `save`: the fix is written to the database when an admin walks past |
| `Config.RateLimit` | 6 requests per 2 s | Server protection per player |
| `Config.DistanceTolerance` | `2.5` | Extra metres allowed on top of a door's distance |

### server/server_config.lua

| Option | Description |
|---|---|
| `ServerConfig.Webhook` | Discord webhook for door logs (empty = off) |
| `ServerConfig.WebhookActions` | Which log actions go to the webhook |
| `ServerConfig.DiscordBotToken`, `DiscordGuildId` | A bot in your guild for `discord` conditions (empty = those conditions fail) |
| `ServerConfig.DiscordCacheSeconds` | How long a player's roles are cached (`300`) |

This file is never sent to clients.

---

## Locksmith job

Players with a job in `Config.Locksmith.jobs` (`locksmith`) take contracts from the office at a shop:

| Contract | Level | What the player does |
|---|---|---|
| Rekey | 1 | Change a home's lock: take the old cylinder out, pin the new one, cut the key |
| Deadbolt | 2 | Fit a deadbolt in a shop door: mount, drill, wire |
| Keypad lock | 3 | Fit a keypad lock: mount, drill, wire |
| Safe | 4 | Crack a customer's safe with a stethoscope |

- Each contract has a customer waiting, steps done in the world, a time limit (`timeLimit`), and pay that drops with every mistake (`mistakeCut`). `companyCut` % goes to the company account.
- Every job earns XP; reaching a level can raise the player's job grade (`levels.promote`).
- Steps need tools (kept) and parts (used up), set in `requirements`. Supplies are ordered in the office and arrive as a box in front of the shop after `delivery.seconds`; only staff open it.
- **The office** (E at the desk or counter, or `/locksmith`): overview, job board, the current job, supplies, and for the boss the staff (hire, grades, fire) and the company account. The company account is your society or banking script's account for the job (through gfx-lib), else a local one.
- **The stash** is one, opened at either shop's safe by staff (gfx-lib opens it on ox, qb, ps, lj, qs, tgiann, origen and codem inventories; another one goes in `server_open.lua`).

| Shop | Map | Notes |
|---|---|---|
| Carson Ave, Davis | `gfx-locksmith-map` | Opens up the game's key shop: glass front, a working door, a counter room, a show wall and a workshop. Replaces `sc1_28_build04` and `sc1_28_0`: another map that replaces them conflicts |
| Vespucci Beach | `gfx-locksmith-map-small` | Furnished in its own map. Replaces the base game's `vb_33_dayprops` |

Work spots come from the game's map (`shared/locksmith_spots.lua`); admins add more in **Panel > Locksmith**, where levels, XP, requirements and prices are edited too.

---

## Phone app

With gfx-phone running, players get the **Locks** app. It works electronic doors (a keypad, a card reader, a retina scanner, a code, a keycard or biometric rule):

1. Someone the door lets through picks **Show phone QR** at the door. The door's screen shows a QR code for 15 seconds.
2. A player standing there scans it with the app's camera, or types the code under it.
3. The door is now in their app with its live state, and they can lock or unlock it from anywhere (`Config.Phone.range`).

Using a door from the phone still respects seals, lockdowns, deny lists and required rules; with `recheck` its conditions too. A pairing ends when the door's rules, code or keys change. Each door has a **Phone control** switch in the panel (electronic only, always, never) and a list of paired phones with **Revoke**.

---

## Switches

Named on/off switches a door's rules can depend on: a breaker that powers a vault, a guard's console, a step of a heist. A door with `{ type = 'switch', name = 'vault_power', on = true }` opens only while that switch is on.

- Scripts flip them with `exports['gfx-doorlock']:setSwitch(name, on)`.
- Admins use `/doorswitch`.
- Players use a switch point in the world (`/doorswitch place <name> [jobs]`) when its jobs allow.

Switches keep their state over restarts.

---

## MLO presets

A preset is a door pack for one map: every door of it in gfx-doorlock's own format, as a JSON file in `presets/`.

- **Make one:** select the map's doors in the panel (or put them in one building), then **Export as preset**. The file is written to `presets/<name>.json` and listed in `presets/index.json`. Passcodes and old-script ids are left out.
- **Use one:** copy the `.json` into `presets/` on the other server and add it to `index.json` (or paste its JSON), then **Import > GFX preset**. The preview skips doors whose name already exists and doors standing where another door already is.

---

## Exports

All exports are **server side**. A door is referenced by its id or its name. Nothing returns a door's passcode.

#### `getDoor`

```lua
local door = exports['gfx-doorlock']:getDoor(ref)
-- ref: number (id) | string (name)
-- returns: door table with .locked, or nil
```

#### `getDoors`

```lua
local doors = exports['gfx-doorlock']:getDoors(filter)
-- filter (optional): { buildingId = number?, type = string?, job = string? }
-- returns: door[]
```

#### `createDoor`

```lua
local id, err = exports['gfx-doorlock']:createDoor(data)
-- data: see "Door data" below
-- returns: id | nil, errorKey (a locale key such as 'err_name_required')
```

#### `updateDoor`

```lua
local ok, err = exports['gfx-doorlock']:updateDoor(ref, patch)
-- patch: the fields to change, merged into the door
```

#### `removeDoor`

```lua
local ok = exports['gfx-doorlock']:removeDoor(ref)
```

#### `setLocked`

```lua
local ok = exports['gfx-doorlock']:setLocked(ref, locked, opts)
-- locked: boolean
-- opts (optional): { source = playerId?, duration = seconds? }
--   duration: unlock for this many seconds, then lock again
```

#### `isLocked`

```lua
local locked = exports['gfx-doorlock']:isLocked(ref)
-- returns: boolean | nil (unknown door)
```

#### `canUseDoor`

```lua
local ok, reason = exports['gfx-doorlock']:canUseDoor(source, ref, method)
-- Runs the full access check for a player without opening anything.
-- returns: boolean, reasonKey
```

#### `setBuildingLocked`

```lua
local count = exports['gfx-doorlock']:setBuildingLocked(building, locked)
-- building: id or name; returns the number of doors changed
```

#### `setLockdown`

```lua
local ok, err = exports['gfx-doorlock']:setLockdown(building, on, { minutes = 10, reason = 'Riot' })
-- minutes: 0 or nil = until lifted
```

#### `setSealed`

```lua
local ok, err = exports['gfx-doorlock']:setSealed(ref, on, { reason = 'Court order', org = 'DOJ' })
-- ref can also be { buildingId = id } to seal a whole building
-- reason and org are required to seal
```

#### `isSealed`

```lua
local sealed, info = exports['gfx-doorlock']:isSealed(ref)
-- info: { reason, by, org, at, endsAt } while sealed
```

#### `registerCondition`

```lua
exports['gfx-doorlock']:registerCondition('vip', function(source, door, condition)
    return IsPlayerAceAllowed(source, 'vip')
end)
-- used by doors with { type = 'custom', name = 'vip' }
```

#### `registerHook`

```lua
exports['gfx-doorlock']:registerHook('beforeUse', function(source, door, method)
    if method == 'lockpick' and not isNight() then return false end -- false cancels
end)

exports['gfx-doorlock']:registerHook('afterStateChange', function(payload)
    -- same payload as the gfx-doorlock:stateChanged event
end)
```

#### `setSwitch` / `getSwitch`

```lua
exports['gfx-doorlock']:setSwitch('vault_power', false)
local on = exports['gfx-doorlock']:getSwitch('vault_power')
```

### Door data

What `createDoor` takes. The same shape is in presets and in `getDoor`'s answer.

```lua
-- Example values: take the models and positions from your own map (the creator shows them).
exports['gfx-doorlock']:createDoor({
    name = 'mrpd_armory',               -- unique, lowercase, no spaces
    label = 'Armory',
    type = 'double',                    -- single | double | multi | sliding | double_sliding | garage | gate | vault
    buildingId = 3,                     -- optional
    defaultLocked = true,
    leaves = {                          -- 1 to 8 leaves
        { model = 'v_ilev_arm_secdoor', coords = vector3(453.08, -982.57, 30.83), heading = 90.0 },
        { model = 'v_ilev_arm_secdoor', coords = vector3(453.08, -980.15, 30.83), heading = 270.0 },
    },
    options = {
        distance = 2.0,
        point = vector3(453.0, -981.4, 30.7),   -- where players use it
        autolock = 10,                  -- seconds after unlocking
        persist = 'last',               -- default | last | schedule
        lockpick = { enabled = false, difficulty = 'medium' },
        passcode = { enabled = false, length = 4 },
        hidden = false,                 -- no prompt or text, scripts can still lock it
        ipl = nil,                      -- only active while this IPL is loaded
        compat = { oxId = 12, qbName = 'mrpd_armory' },
    },
    rules = {
        mode = 'any',                   -- any | all
        inherit = true,                 -- add the building's rules
        conditions = { { type = 'job', name = 'police', minGrade = 2 } },
        required = {},
        deny = {},
    },
    secret = { passcode = '1234' },     -- only with passcode.enabled
})
```

Other options (schedule, presentation and screen props, exit buttons, intercom, keys, vault angle, remote points, breach settings) are easiest to set in the panel; their fields are validated in `shared/schema.lua`.

---

## Events

#### `gfx-doorlock:stateChanged` (server, local)

Fires after every lock state change, whatever caused it.

```lua
AddEventHandler('gfx-doorlock:stateChanged', function(data)
    -- data = { doorId, name, locked, actor = playerId | nil, method, buildingId }
    -- method: rule | passcode | lockpick | admin | schedule | export | compat | lockdown |
    --         seal | autolock | keycard | egress | intercom | key | property | phone
end)
```

#### `gfx-doorlock:breached` (server, local)

```lua
AddEventHandler('gfx-doorlock:breached', function(data)
    -- data = { doorId, method = 'ram' | 'explosive' | 'hack', src }
end)
```

#### `gfx-doorlock:switchChanged` (server, local)

```lua
AddEventHandler('gfx-doorlock:switchChanged', function(data)
    -- data = { name, on, actor }
end)
```

#### `gfx-doorlock:client:result` (client, local)

The server's answer after a player uses a door.

```lua
AddEventHandler('gfx-doorlock:client:result', function(doorId, action, result)
    -- action: 'use' | 'passcode' | 'lockpick' | 'knock'
    -- result: { ok, reason?, locked?, lockoutUntil? }  (reason is a locale key)
end)
```

### State bags

Any script can read a door's live state without an export:

```lua
local s = GlobalState['gfxdl:' .. doorId]
-- s.l = locked, s.u = unlocked until (unix time), s.ld = lockdown, s.sl = seal, s.br = breached
```

Switches: `GlobalState.gfxdl_switches` (`name -> on`).

---

## ox_doorlock and qb-doorlock scripts

Heists and job scripts written for another doorlock keep working while that doorlock is stopped. Every call still goes through gfx-doorlock's own distance, permission and rate checks.

| Script calls | gfx-doorlock answers |
|---|---|
| `exports.ox_doorlock:getDoor(id)`, `getDoorFromName(name)` | The door in ox_doorlock's shape |
| `exports.ox_doorlock:setDoorState(id, state)` | Locks or unlocks it |
| `ox_doorlock:setState` (event) | From a client: a normal use, the player's rules decide |
| `qb-doorlock:server:updateState` (event) | From the server: applied. From a client: a normal use, or a heist's "unlock anyway" under `Config.Compat` |

`Config.Compat.clientUnlock` decides which doors take qb's "unlock anyway" from a client: `'lockpickable'` (default, doors with lockpicking on), `'all'` or `'none'`. With `clientUnlockItem = true` the player must also carry a lockpick, so a cheat menu alone does not open a door. Such unlocks only work at the door, never lock, are rate limited and logged. Nothing opens a sealed door or one in lockdown.

Old ox ids and qb names come over with imported doors, so scripts find the same doors by the same ids.

---

## Files you can edit

These stay readable in the escrow version.

| File | What for |
|---|---|
| `config.lua` | All settings |
| `locales/*.lua` | Texts |
| `server/server_config.lua` | Webhook, Discord bot (server only) |
| `server/server_open.lua` | Gangs and groups, OP Gangs, Discord roles, police dispatch, custom conditions, `onStateChanged`, the locksmith stash |
| `client/client_open.lua` | Lockpick and hack minigames and their difficulty, animations, hand props, the pick set, `onResult` |
| `client/target_open.lua` | Your own target or interaction script (`Config.Target = 'custom'`) |
| `shared/locksmith_shop.lua` | Where each prop in the big locksmith shop stands |

### Custom conditions

In `server/server_open.lua`:

```lua
Open.conditions.vip = function(src, door, condition)
    return IsPlayerAceAllowed(src, 'vip')
end
```

Then give a door the condition `{ type = 'custom', name = 'vip' }` in the panel. Other resources can do the same with the `registerCondition` export.

### Your own target script

Set `Config.Target = 'custom'` and fill in the two functions in `client/target_open.lua`:

```lua
function TargetOpen.add(def)
    -- def.name, def.coords, def.radius, def.distance
    -- def.options = { { label, icon, onSelect }, ... }
    local options = {}
    for i, o in ipairs(def.options) do
        options[i] = { label = o.label, icon = o.icon, action = function() o.onSelect() end }
    end
    exports['my-interact']:AddInteraction({ id = def.name, coords = def.coords, interactDst = def.distance, options = options })
    return true
end

function TargetOpen.remove(name)
    exports['my-interact']:RemoveInteraction(name)
    return true
end
```

Points are removed and added again whenever their options change, so `remove` must really take them away.

### Your own dispatch

gfx-lib finds most dispatch scripts by itself. For another one, replace `Open.dispatch(alert)` in `server/server_open.lua`. `alert` = `{ title, message, coords, jobs, code, event, doorId, src }`.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Doors do nothing, or open and close by themselves | Another doorlock is running. Stop `ox_doorlock`, `qb-doorlock`, `nui_doorlock` and the like; the console warns when one is started |
| `/doorlock` says you are not an admin | Check `Config.AdminGroups`, or add `add_ace group.<yourgroup> gfxdoorlock.admin allow` |
| The panel opens but something is missing | Open **Self-test**: it lists the framework, database, inventory, target and dispatch it found and what needs attention |
| `/doorwhy` | Shows, for the nearest door, which check stopped a player |
| Items show an empty picture | Copy the PNGs from `item_icons/` into your inventory's image folder (see [Items](#items)) |
| "Item not found" with ox_inventory, qs or other inventories | Paste the matching block from [Items](#items) and restart the server |
| A heist cannot open its door | Make sure the door came over with its old id (import keeps it), that `Config.Compat` is on, and, for qb heists, that the door has lockpicking on (`clientUnlock = 'lockpickable'`) and the player carries a lockpick |
| Target options do not appear | `Config.Target`: `'auto'` picks ox_target or qb-target through gfx-lib first. For another script use `'custom'` and `client/target_open.lua` |
| Keycard levels are ignored | Your inventory needs item metadata support in gfx-lib |
| Discord conditions never pass | Fill in `DiscordBotToken` and `DiscordGuildId` in `server/server_config.lua`; the bot must be in your guild |
| Intercom has no voice | Run one of pma-voice, saltychat, tokovoip, mumble-voip, yaca, or set `Config.Intercom.voice` to its name. Push to talk needs pma-voice |
| The locksmith shop is not there | Its map must be started with the server (`ensure gfx-locksmith-map`). After adding or changing a map, restart the server with nobody in game |
| A game crash after restarting a map or gfx-doorlock live | Maps and resources that stream models must be started with the server. Restart the whole server with nobody in game |
