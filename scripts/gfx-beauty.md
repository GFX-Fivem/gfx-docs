# GFX Makeup & Nail Studio

Realistic makeup and nails for FiveM roleplay servers: players paint lipstick, eyeliner, blush, foundation and eyeshadow straight onto the face with real tool props from a makeup bag, and get 3D nails on every finger with their own shape, length, colour, finish, pictures and stones. Both are synced to nearby players, saved per character, and wear off in real time. Around them sits a player-run beauty salon: artist sessions with consent and payment, a nail table with step-by-step work, a boss panel, supplies, running costs and NPC walk-in customers for makeup and nails.

**[Get it on gfxscripts.com](https://gfxscripts.com/package/7839948)**

## Info

| Key | Value |
|---|---|
| **Name** | gfx-beauty |
| **Author** | GFX Development |
| **Version** | 1.0.2 |
| **FX Version** | Cerulean |
| **Game** | GTA5 |
| **Lua 5.4** | Yes |
| **Side** | Client + Server |
| **UI** | NUI (React: boss panel, admin panel, nail design card, HUD) + DUI (walk-in tags, the salon's neon sign) |
| **Frameworks** | ESX, QBCore, Qbox (through gfx-lib) |
| **Languages** | English, Turkish |
| **Escrow** | Yes. Config, locales, shared files, the API files, the target file and the SQL stay open. An open source version is sold too |

## Description

A player carries one **makeup bag**. Using it brings the bag up in front of the face; it unzips and the player clicks a tool inside: lipstick, eyeliner, blush brush, foundation sponge, eyeshadow palette or cotton pad. The camera goes to the face and the tool is moved over the skin with the mouse. The paint shows on the player's own face while they work, and everyone near them sees it once it is saved. Each tool has uses kept in the bag's metadata, spent by how much was painted with it.

Makeup **fades**: after 6, 14 and 24 hours it gets lighter, and after 36 hours it is gone, so it has to be done again. Wipes, a cotton pad or a sink take it off.

**Salons** are placed in game on any map with `/beautyadmin`. A salon is a framework job, a business a player buys, or free to use. Employees clock in at the reception and serve customers at chairs: the customer accepts an offer with a price, watches the makeup appear live on their own face, and pays only if they keep the result. The boss sets prices and commission, hires staff, orders supplies and watches revenue. Rent, bills and tax come out of the salon's money, and an owned salon left in debt is taken back.

The **nail studio** works at a nail table. The artist designs on a card (every nail can differ), then does the work nail by nail: tips, file, paint, cure under a UV lamp, or removal. The customer sees each change on their own hands. Designs can use gallery pictures, images from a link, free drawing, rhinestones and pearls, and a lookbook of saved designs. Nails chip, lose gloss and come off over the days until a repair or a new set.

While an employee is on duty, **walk-in NPC customers** come in asking for a reference look or a nail design. The work is graded A to F and paid by grade, with tips for the best results.

A Rockford Hills salon comes furnished: reception, office, supplies, four makeup chairs with tables, two sinks and a nail room with two nail tables.

---

## Dependencies

| Dependency | Purpose |
|---|---|
| **gfx-lib** | Framework, inventory, money, jobs and society accounts, target, notifications, callbacks, SQL and the placement gizmo (required) |
| **oxmysql** | Database (or another SQL resource gfx-lib supports; the oxmysql library file must be present) |
| **gfx-beauty-props** | The bag, tool, nail, nail stone and nail table models (required) |
| **gfx-beauty-map** | The Rockford Hills salon (needed for the furnished salon in the default config) |
| **A target script** | `ox_target` or `qb-target` through gfx-lib, for the salon stations, walk-in customers and "Do their makeup" |
| **OneSync** | Required |

---

## Installation

### 1. Copy the files

Put these folders in your resources:

| Folder | What it is |
|---|---|
| `gfx-beauty` | The script |
| `gfx-beauty-props` | Models for the bag, tools, nails, stones and the nail table |
| `gfx-beauty-map` | The Rockford Hills salon |

### 2. server.cfg

```cfg
ensure oxmysql
ensure gfx-lib
ensure gfx-beauty-props
ensure gfx-beauty-map
ensure gfx-beauty
```

`gfx-lib` must start before `gfx-beauty`. The props and the map load model and map data: start them with the server and never restart them while players are in game.

Optional: gfx-beauty only writes state bags on the server, so it works with `set sv_stateBagStrictMode true`.

### 3. Set your admins

Open `config/config.lua` and put your own identifiers in `Config.Admins.identifiers`. The file ships with two example identifiers: **replace them**, they would make someone else an admin on your server.

```lua
Config.Admins = {
    identifiers = {
        'license:your_license_here',
    },
    groups = nil,   -- nil = gfx-lib's default admin groups
}
```

A player is an admin when one of their identifiers is in the list, or when gfx-lib's admin check passes (ESX groups, QBCore and Qbox permissions, txAdmin, ACE). Admins use `/beautyadmin`, `/makeupclear` and `/gfxb_nailimg`. No `add_ace` line is needed.

### 4. Add the items

Two items: `makeup_bag` and `makeup_wipes`. The tools live inside the bag and are not items of their own.

On QBCore inventories that read the shared items and on ESX's own inventory, gfx-lib adds them by itself. Any other inventory prints this line at start until you add them:

```
[gfx-beauty] add these items to your inventory (see README): makeup_bag, makeup_wipes
```

The pictures are in `gfx-beauty/images/items/` (`makeup_bag.png`, `makeup_wipes.png`). Copy them into your inventory's image folder.

**QBCore format** (`qb-core/shared/items.lua`, qs-inventory, codem-inventory and others that use this shape):

```lua
makeup_bag   = { name = 'makeup_bag', label = 'Makeup bag', weight = 100, type = 'item', image = 'makeup_bag.png', unique = true, useable = true, shouldClose = true, description = 'Lipstick, eyeliner, brushes, a sponge and cotton pads. Use it to do your makeup.' },
makeup_wipes = { name = 'makeup_wipes', label = 'Makeup wipes', weight = 100, type = 'item', image = 'makeup_wipes.png', unique = false, useable = true, shouldClose = true, description = 'Removes makeup.' },
```

**ox format** (`ox_inventory/data/items.lua`):

```lua
['makeup_bag'] = {
    label = 'Makeup bag',
    weight = 100,
    stack = false,
    close = true,
    description = 'Lipstick, eyeliner, brushes, a sponge and cotton pads. Use it to do your makeup.',
},
['makeup_wipes'] = {
    label = 'Makeup wipes',
    weight = 100,
    stack = true,
    close = true,
    description = 'Removes makeup.',
},
```

| Item | Stacks | Use |
|---|---|---|
| `makeup_bag` | No: each bag keeps the uses left of its tools in its metadata | Opens the bag |
| `makeup_wipes` | Yes | Wipes all makeup off (one is used) |

The script does not sell these items. Put them in a shop of your own.

On an inventory without item metadata support, tools never run out (`Config.ConsumeWithoutMetadata = false`). Set it to `true` to use up one bag per save instead.

### 5. Start the server

The database tables are created on the first start, and missing columns are added after an update.

| Table | Holds |
|---|---|
| `gfx_beauty_profiles` | Each character's makeup (image, strokes, quick look, when it was done, fade stage) |
| `gfx_beauty_nails` | Each character's nails (image, finish per nail, design, who did them, wear) |
| `gfx_beauty_nail_images` | Pictures added to nails from links |
| `gfx_beauty_nail_lookbook` | Each salon's saved nail designs |
| `gfx_beauty_salons` | Owner, name, balance, prices, commission, stock, rating, debt |
| `gfx_beauty_stations` | Stations placed in game |
| `gfx_beauty_employees` | Staff of each salon |
| `gfx_beauty_ledger` | Income and expenses |
| `gfx_beauty_settings` | Settings changed in `/beautyadmin` |
| `gfx_beauty_skin` | Skin care data (skin care is turned off in this version) |

The Rockford salon's stations (`defaultStations` in `config/salons.lua`) are created on the first start while the salon has none. Nothing has to be imported.

### 6. The beauty job

Salons can be tied to the framework job `beauty` (`Config.Jobs`): Trainee, Artist, Senior Artist and Manager (the boss). On QBCore and Qbox the job is added at start when the framework does not have it. On ESX create it in your database with its grades, the highest being the boss.

---

## Doing your makeup

1. Use the `makeup_bag`. The bag comes up, unzips and the tools lie inside with the uses left.
2. Click a tool. It goes in the hand and the camera moves to the face.
3. Paint with the left mouse button. The paint shows on your face as you work.
4. **Enter** saves; everyone near you sees it. **Backspace** cancels and goes back to the bag.

| Key | What |
|---|---|
| Left mouse | Paint (the cotton pad wipes paint off where it rubs) |
| Mouse wheel | Opacity |
| Shift + mouse wheel | Brush size |
| Q / E | Change colour (lipstick shades, the eyeshadow palette's free colour) |
| Z | Undo the last stroke |
| 1 - 4 | With the cotton pad: show one of the colours in use on the face, press again to wipe it off |
| Enter | Save |
| Backspace | Cancel (in the bag: put it away) |

A face shows up to **four colours** at once. With four in use, a stroke in a fifth colour takes the nearest of the four; take the cotton pad and wipe one off to free a colour.

A save spends tool uses by how much was painted: full lips, a pair of liner wings, blush on both cheeks or eyeshadow on both lids is about one use. Only what is new since the last save counts. Using a tool again continues from the saved strokes.

**Removing makeup:** `makeup_wipes` (4 seconds, stand still, not in a vehicle), a salon sink, a sink from `Config.Sinks`, or the cotton pad for one spot. Removal takes off the painted makeup and a quick look.

**Doing someone else's makeup:** anyone with a makeup bag can use "Do their makeup" on another player in front of them, anywhere. The player gets a free offer, sees the paint live on their face and keeps it or declines. No money moves; the artist's bag pays the uses.

**Quick looks** are preset styles (`config/looks.lua`) that use the game's own makeup overlays: natural, red lips, pink gloss, smoky eyes, cat eye, rosy blush and glam. They are offered as the salon's "Quick look" service and through the `SetQuickLook` export. gfx-beauty keeps what the skin script had on those overlays and puts it back when the look comes off.

---

## Salons

Salons are defined in `config/salons.lua`. Their stations are placed in game, so any map works.

### Modes

| Mode | How it works |
|---|---|
| `job` | Staff hold the framework job (`job = 'beauty'`). The job's boss grade manages the salon. The salon's share goes to the job's society account, or to a salon balance without a society script |
| `owned` | A player buys the salon at its office or front door (`price`) and names it. The owner hires staff, withdraws the balance and can sell it back for `SellBackRatio` of the price plus the balance |
| `free` | No business: anyone serves at the chairs and keeps the whole price. No stock, no boss panel |

An owned salon can also set `job`: buying gives the owner the job's top grade, hiring gives its first grade, firing and selling take it away. In salons tied to a framework job, clocking in at the reception also sets the framework's job duty.

With `entrance` on an owned salon, its front door stays locked while nobody owns it, a for-sale sign stands outside and the door offers the buy panel. Leave `entrance` out when a door lock script manages that door.

The salon's name shows on its map blip and on the neon sign inside (Rockford).

### Stations

Place them with `/beautyadmin` > Stations: pick the salon and the type, **Place station**, move the marker with the gizmo, **Enter** saves, **Backspace** cancels.

| Type | What it does |
|---|---|
| `chair` | Customers sit here; employees serve them. Place it at the seat |
| `table` | A makeup table next to a chair: the artist picks the products up from it while serving. Place the marker on the table top, facing away from the artist |
| `sink` | Washes makeup off |
| `reception` | Clock in and out; walk-in customers arrive here |
| `boss` | The boss panel; buying an owned salon |
| `stock` | Supplies: stock levels for staff, orders for the boss |
| `nail` | A nail table with its chairs, lamp and tools. Place the marker on the floor at the table's middle, facing from the customer's side to the artist's |

### Artist sessions

1. The customer uses **Sit down** at a chair.
2. An employee on duty uses **Serve customer** and picks a service. Services the salon has no stock for are greyed out.
3. The customer sees the offer with the price and accepts or declines.
4. The artist paints the customer's face with the products from the table (**Tab** goes back to the table to take another). The customer sees it live on their own face; nobody else sees it yet. The customer can stop at any time with **X**, and nothing is charged.
5. **Enter**: the customer sees the result and pays to keep it, or declines and nothing changes.
6. On accept the customer pays (`Config.Business.PayAccount`), the artist gets the commission and the salon the rest, minus tax. Stock is used by what was really painted.

### Boss panel

Overview (rating, balance or society account, who is on duty, withdraw, sell, salon name), prices per service, commission, staff (hire by server ID of a player standing next to you, who must accept; fire), supplies, running costs and revenue for the last `LedgerDays` days by service and by employee.

Supply orders are paid from the salon's money and arrive after `Config.Supplier.DeliverySec`, also after a restart.

### Running costs

`job` salons and owned salons with an owner pay:

- **Rent** every 24 hours of real time (`RentPerDay`, or `rent` on the salon). After the server was down, at most `CatchUpDays` are charged.
- **Bills** while anyone is on duty (`BillsPerDutyHour`) and per service (`BillsPerService`), charged every 15 minutes.
- **Tax** on each service price, from the salon's share.

What the salon cannot pay becomes **debt**: new income pays it first and withdrawals are closed. An owned salon in debt for `RepossessDays` is taken from its owner without a sell-back and goes back on sale.

### Walk-in customers

While an employee is on duty, NPC customers come in now and then. Only that employee sees them.

- **Makeup:** needs a reception, a free chair and stock for `Config.Npc.Service`. She walks to the chair and shows the look she wants (a tag over her head with her patience). **Do her makeup** paints her face like a player's. The result is graded A to F against the reference look; painting faster than `MinSeconds` pays nothing.
- **Nails:** needs a free nail table and stock. The customer asks for a design from the salon's lookbook, as polish or extensions. Serve it with **Do nails** and the service it asked for. The grade is capped by how close the result is to the wish.

Pay is `BasePay` for the grade, split by commission like a service, with a tip chance on A and B. Each employee gets at most `DailyCap` paid walk-ins a day. A walk-in who waits past `PatienceSec` leaves and lowers the salon's rating; staff can also send one away. Walk-ins do not come to `free` salons unless `Config.Npc.FreeSalons = true`.

---

## Nail studio

Real 3D nails on all ten fingers, one design per character, seen by players within 15 metres. Nails go on freemode characters only.

### The session

1. The customer uses **Sit down for nails** at a nail table. An artist on duty uses **Do nails** and picks a service.
2. The customer accepts. Both sit, the customer's hands rest on the pillow and both get a camera over the hands.
3. The artist builds the design on the card. Click a nail to change only that one, Ctrl / Shift + click to add more, **All nails** for all ten, **Apply to all** to copy a colour or picture. The customer sees every change on their own hands.
4. **Start**: the steps run nail by nail. Hold the left mouse button on each nail; the file only counts while the mouse moves back and forth. For the cure, drag the UV lamp over each hand.
5. The customer confirms and pays, and the nails are saved. The session is graded A to F from the time spent on each step, which moves the salon's rating.

**Backspace** leaves a session and keeps the work: the same artist serving the same customer the same service within 15 minutes goes on from there.

| Service | Steps | Stock |
|---|---|---|
| Polish (`nail_polish`) | file, paint, cure (own nails, natural length) | polish |
| Nail extensions (`nail_tips`) | tips, file, paint, cure | tips, polish |
| Nail repair (`nail_fix`) | file, paint, cure: the customer's own design done again, lost nails back | polish |
| Nail removal (`nail_removal`) | remove | acetone |

Nail repair is offered only for worn nails or nails that came off. A customer who still wears nails needs a removal before a new set.

### The design card

- **Shape:** square (sharp), square, oval, almond, coffin, stiletto. **Length:** short, medium, long.
- **Colour:** the palette or any colour typed in.
- **Finish:** matte, satin, glossy, glitter, chrome.
- **Picture:** a gallery image (dots, stripes, hearts, stars, leopard, marble, flowers, plaid, ombre, french) or an image link. The server downloads links itself and accepts only PNG, JPEG and WEBP files.
- **Draw:** the camera goes close to the nail and the artist draws with a fine liner, brush, dotting tool, sponge or fan. Undo, clear, mirror to the other hand. **Customer's turn** hands the drawing to the customer for 2 minutes.
- **Stones:** crystals and pearls in two sizes, up to 6 per nail. Up close they are small 3D models.
- **Lookbook:** preset designs plus each salon's own (saved from the card by its staff). One click loads a design.

### Wear

Nails do not grow but wear in real time: after 4, 9 and 16 days they chip at the edge, fade and lose gloss, and some stones fall off. From day 21 nails start coming off, one more every 2 days, until all ten are gone. Redoing, repairing or removing the nails starts over.

### Showing nails

`/nails` holds the hands forward for 20 seconds. Players within 3 metres get **E: Look at their nails**, a camera over the hands. Gloves and arms that cover the fingertips hide the nails (`Config.Nails.Gloves`).

---

## Admin panel

`/beautyadmin` has three tabs:

- **Stations:** place and delete salon stations (see [Stations](#stations)).
- **Settings:** changes the config in game, one group at a time: makeup fade, makeup walk-ins, nail walk-ins, nail wear, nail stones, salon business, running costs, supplier, service prices, sessions, appearance, interaction and debug mode. A change applies at once for everyone, is saved in the database and wins over the config files. **Back to the config** drops a group's saved values. Values out of range are refused.
- **NPC outfits:** what walk-in customers wear, edited with a preview person in front of you.

**Appearance** picks the style of every gfx-beauty interface for everyone: `block`, `night`, `glass`, `luxe` or `minimal`, with an optional accent and text colour.

---

## Commands

| Command | Who | What |
|---|---|---|
| `/beautyadmin` | admin | Opens the admin panel (stations, settings, NPC outfits) |
| `/makeupclear <server id>` | admin, console | Removes a player's makeup and quick look |
| `/gfxb_nailimg list [pending\|ok\|banned]` | admin, console | Lists pictures added to nails from links |
| `/gfxb_nailimg approve <hash>` | admin, console | Approves a picture (with `Config.Nails.Links.Approval = true`) |
| `/gfxb_nailimg ban <hash>` | admin, console | Bans a picture; nails already done keep it |
| `/nails` | anyone with nails | Shows your nails to players nearby (`Config.Nails.Show.Command`) |

Commands starting with `gfxb_` other than `gfxb_nailimg` are testing tools that exist only with `Config.Debug = true`. Keep debug off on a live server.

---

## Configuration

Settings are split over `config/config.lua`, `config/tools.lua`, `config/looks.lua`, `config/salons.lua` and `config/nails.lua`. Many of them can also be changed live in `/beautyadmin` > Settings; saved values there win over the files.

### General (`config/config.lua`)

| Option | Default | Description |
|---|---|---|
| `Config.Debug` | `false` | Extra console output and the `gfxb_*` test commands. `setr gfx-beauty_dev 1` in server.cfg turns it on without editing the file |
| `Config.Locale` | `'en'` | `'en'` or `'tr'` |
| `Config.Admins` | | `identifiers` (always admin) and `groups` (framework admin groups through gfx-lib; `nil` = gfx-lib's defaults). See [Set your admins](#3-set-your-admins) |
| `Config.UI` | `Style = 'block'` | Interface style (`block`, `night`, `glass`, `luxe`, `minimal`), `Accent` and `Text` (`''` or `'#rrggbb'`) |
| `Config.Interaction.Mode` | `'both'` | How the front door of a salon for sale is used: `'both'`, `'prompt'` (key prompt) or `'target'` |
| `Config.Interaction.Target` | `'auto'` | `'auto'` (ox_target / qb-target through gfx-lib, else `sleepless_interact`, else `interact`), `'gfx-lib'`, `'sleepless_interact'`, `'interact'`, `'custom'` (`client/target_open.lua`) or `'none'` |
| `Config.DebugMode` | `Enabled = false`, `WaitSec = { 5, 15 }` | For testing: walk-ins come after this short wait. Leave it off on a live server |

### Makeup

| Option | Default | Description |
|---|---|---|
| `Config.Tools` | | Per tool: `uses` in a full bag, `colour`, `shades` (lipstick colours from the game's makeup palette), `freeColour`, `prop`, `brush` (size, hardness, opacity, flow, blend, jitter, taper) |
| `Config.Bag.item` | `'makeup_bag'` | The bag item |
| `Config.Bag.tools` | lipstick, eyeliner, blush, foundation, palette, wipe | What is in the bag |
| `Config.Bag.Use.PerFace` | | Uses spent per whole face painted, per tool. `Min = 0.05` when a tool painted at all |
| `Config.ItemWeight` | `100` | Weight of the items gfx-lib defines |
| `Config.ConsumeWithoutMetadata` | `false` | Inventories without metadata: `false` = tools never run out, `true` = every save uses up one bag |
| `Config.Removal` | wipes 4 s, sink 6 s | Wipes item, durations, animations, `SinkCooldownSec` (`20`) |
| `Config.Sinks` | `{}` | Extra sinks in the world: `{ coords = vec3(x, y, z), radius = 1.0 }` |
| `Config.MakeupFade` | `Hours = { 6, 14, 24 }`, `Strength = { 0.75, 0.5, 0.28 }`, `GoneHours = 36` | Makeup gets lighter at each stage and is gone after `GoneHours`. Quick looks fade the same way |
| `Config.QuickLooks` (`config/looks.lua`) | 7 looks | Overlay 4 (eyes), 5 (blush), 8 (lips): style index, opacity, palette colour |
| `Config.Paint.OwnMakeupOverlays` | `true` | `false` turns quick looks off |
| `Config.Paint.SlotCount` | `33` | Painted-makeup slots. `SlotCount - 1` painted players can be near each other |
| `Config.Paint.ShareDistance` | `300.0` | Players at least this far apart share a slot |
| `Config.Paint.SaveCooldownSec` | `10` | Wait between two saves |
| `Config.Paint.ReapplyEvents` | illenium-appearance, rcore_tattoos, skinchanger, qb-clothing | Client events after which the makeup is put back on (skin scripts can clear it) |

### Salons (`config/salons.lua`)

| Option | Description |
|---|---|
| `Config.Salons[id].label` | Name shown until the owner names the salon |
| `.mode` | `'job'`, `'owned'` or `'free'` |
| `.job` | Framework job of the staff (`job` mode, optional for `owned`) |
| `.price` | Purchase price (`owned`) |
| `.rent` | Optional rent per day for this salon |
| `.zone` | `coords` and `radius`: staff are on duty only inside it |
| `.blip` | `sprite`, `colour`, `scale`; `nil` = no blip |
| `.entrance` | Owned salons, optional: door leaves locked while for sale, a buy prompt and a for-sale sign |
| `.sign` | Optional neon sign texture in the map that shows the salon's name |
| `.defaultStations` | Stations created the first time the salon has none |
| `Config.Jobs` | Jobs gfx-beauty adds to QBCore / Qbox when missing (`beauty` with four grades) |
| `Config.Table` | Where the products lie on a makeup table, the camera while picking, `radius` (`3.5`) a chair looks for its table in |

### Sessions

| Option | Default | Description |
|---|---|---|
| `Config.Session.Free` | `Enabled = true`, `Distance = 2.0` | "Do their makeup" between players outside a salon |
| `Config.Session.Distance` | `2.5` | Artist and customer must stay this close |
| `Config.Session.ConsentTimeoutSec` | `30` | Time to accept the offer |
| `Config.Session.ConfirmTimeoutSec` | `60` | Time to accept the result |
| `Config.Session.MaxDurationSec` | `900` | A session ends after this long |

### Business

| Option | Default | Description |
|---|---|---|
| `Config.Business.PayAccount` | `'bank'` | Customers pay from `'bank'` or `'cash'` |
| `Config.Business.PayoutAccount` | `'bank'` | Employees are paid to |
| `Config.Business.PriceMin` / `PriceMax` | `50` / `5000` | Prices a boss can set |
| `Config.Business.CommissionDefault` | `0.4` | Employee share of a service, between `CommissionMin` (`0.0`) and `CommissionMax` (`0.8`) |
| `Config.Business.SellBackRatio` | `0.6` | Share of the price an owner gets back when selling |
| `Config.Business.MaxEmployeesOwned` | `10` | Staff limit of an owned salon |
| `Config.Business.HireDistance` | `5.0` | A new hire must stand this close to the boss |
| `Config.Business.LedgerDays` | `30` | Days of revenue in the boss panel |
| `Config.Business.Expenses` | rent 500, bills 30 / duty hour, tax 8% | `RentPerDay`, `BillsPerDutyHour`, `BillsPerService`, `TaxRate`, `RepossessDays` (`7`), `CatchUpDays` (`7`) |
| `Config.Supplier.DeliverySec` | `300` | Orders arrive after this long |
| `Config.Supplier.Products` | | Unit prices: powder 12, lipstick 15, liner 10, wipes 4, polish 10, tips 18, acetone 6, stones 30 (a pack of 100) |
| `Config.Supplier.MaxStock` / `MaxOrder` / `StartStock` | `500` / `100` / `20` | Per product |

**Services** (`Config.Services`, order in `Config.ServiceOrder`). Bosses set their own prices in the boss panel.

| Service | Kind | Price | Stock |
|---|---|---|---|
| `paint_full` (Full makeup) | paint | 400 | powder, lipstick, liner |
| `paint_lips` (Lips) | paint, lipstick only | 150 | lipstick |
| `paint_eyes` (Eyes) | paint, eyeliner and palette | 200 | liner, powder |
| `quick_look` (Quick look) | quick | 100 | powder |
| `removal` (Makeup removal) | removal | 50 | wipes |
| `nail_polish` (Polish) | nails | 250 | polish |
| `nail_tips` (Nail extensions) | nails | 450 | tips, polish |
| `nail_fix` (Nail repair) | nails | 200 | polish |
| `nail_removal` (Nail removal) | nails | 100 | acetone |

`skin_care` is in the list too but is not offered: skin care is turned off in this version (`Config.SkinCare.Enabled = false`).

### Makeup walk-ins (`Config.Npc`)

| Option | Default | Description |
|---|---|---|
| `Enabled` | `true` | Makeup walk-ins on or off |
| `FreeSalons` | `false` | Walk-ins at `free` salons too |
| `IntervalSec` | `{ 120, 300 }` | Random wait between walk-ins per employee |
| `MaxQueue` | `2` | Walk-ins at once per salon |
| `PatienceSec` | `240` | A walk-in leaves after this long |
| `MinSeconds` | `25` | Painting faster than this pays nothing |
| `DailyCap` | `40` | Paid walk-ins per employee per day |
| `Service` | `'paint_full'` | The service whose stock a walk-in uses |
| `Customers` | `'female'` | `'female'`, `'mixed'` or `'male'` |
| `References` | 9 looks | The looks walk-ins ask for |
| `BasePay` | A 350, B 260, C 180, D 90, E 40, F 0 | Pay per grade |
| `TipChance` / `TipRange` | A 0.8, B 0.4 / `{ 20, 120 }` | Tips |
| `Rating` | | Rating change per grade, and when a walk-in leaves |
| `Config.NpcOutfits` | 6 female, 5 male | Walk-in clothes (also edited in `/beautyadmin` > NPC outfits) |

### Nail studio (`config/nails.lua`)

| Option | Default | Description |
|---|---|---|
| `Config.Nails.Enabled` | `true` | The nail studio on or off |
| `Config.Nails.Slots` | `33` | Nail model slots in gfx-beauty-props. `Slots - 1` players with nails are drawn at once |
| `Config.Nails.ShowDistance` | `15.0` | Nails are drawn for players this near |
| `Config.Nails.DefaultFinish` | `'2222222222'` | Glossy on all ten |
| `Config.Nails.Gallery` | 10 pictures | Pictures on the design card |
| `Config.Nails.Draw` | `MaxStrokes = 40`, `MaxPoints = 500`, `CustomerSec = 120` | Free drawing limits per nail and the customer's turn |
| `Config.Nails.Stones` | `MaxPerNail = 6`, `ShowDistance = 3.0`, `MaxPlayers = 4` | Stones, and how near and for how many players they are 3D models |
| `Config.Nails.Wear` | `Days = { 4, 9, 16 }`, `LoseNailsDays = 21`, `LoseNailEveryDays = 2` | Wear stages, gloss left per stage, stones lost from stage 3, nails coming off |
| `Config.Nails.Walkins` | interval `{ 150, 360 }`, patience 300, cap 20 | Nail walk-ins: `BasePay` A 420 to F 0, tips, `Likeness` per grade |
| `Config.Nails.Lookbook` | `MaxPerSalon = 30` | Preset designs and the salon designs limit |
| `Config.Nails.Links` | `Enabled = true`, `Approval = false`, `MaxKB = 1024` | Images from links: `Hosts` limits the sites (empty = any), `PerSession` (`6`), `CooldownSec` (`4`) |
| `Config.Nails.Gloves` | | Arms drawables that hide the nails, per sex. Add your clothing packs' gloves here |
| `Config.Nails.Show` | `Command = 'nails'`, `Seconds = 20`, `Distance = 3.0` | Showing nails to others |
| `Config.Nails.Session.MinStepSec` | tips 4, file 12, paint 9, cure 12, remove 10 | Seconds a step takes at least; a faster one waits before the next step starts |
| `Config.Nails.Session.ResumeSec` | `900` | A left session can be picked up again within this time |
| `Config.Nails.Session.Grading` | | A careful pace per step and the score for each grade |
| `Config.Nails.Session.Palette` | 18 colours | The design card's colours |

---

## Exports

### Client

#### `Reapply`

Puts your own makeup and quick look back on. Call it after a skin or clothing script that is not in `Config.Paint.ReapplyEvents` reloads the ped.

```lua
exports['gfx-beauty']:Reapply()
```

#### `HasPaint`

```lua
local painted = exports['gfx-beauty']:HasPaint(serverId)
-- serverId (optional): a player's server id, default yourself
-- returns: true when that player wears painted makeup
```

#### `GetDutySalon` (client)

```lua
local salonId = exports['gfx-beauty']:GetDutySalon()
-- returns: the salon id this client is clocked in at, or nil
```

### Server

#### `ClearPaint`

```lua
local ok, reason = exports['gfx-beauty']:ClearPaint(source)
-- removes the player's painted makeup and quick look
-- returns: true, or false and 'none' | 'dropped' | 'db'
```

#### `GetProfile`

```lua
local profile = exports['gfx-beauty']:GetProfile(source)
-- returns: { identifier, hash, version, slot, quick } or nil when not loaded
-- hash = the saved makeup image (nil = none), quick = the quick look id (nil = none)
```

#### `SetQuickLook`

```lua
local ok, reason = exports['gfx-beauty']:SetQuickLook(source, 'red_lips')
-- lookId: an id from Config.QuickLooks, nil takes the quick look off
-- returns: true, or false and a reason ('not_ready', 'not_loaded', 'unknown', ...)
```

#### `OpenEditor`

Opens a tool's paint mode for the player without an item. Nothing is used up.

```lua
local ok = exports['gfx-beauty']:OpenEditor(source, 'lipstick')
-- toolId: 'lipstick' | 'eyeliner' | 'blush' | 'foundation' | 'palette' | 'wipe'
-- returns: false when the player is busy
```

#### `GetDutySalon` (server)

```lua
local salonId = exports['gfx-beauty']:GetDutySalon(source)
-- returns: the salon id the player is clocked in at (and inside), or nil
```

---

## Files you can edit

These stay readable in the escrow version.

| File | What for |
|---|---|
| `config/*.lua` | All settings |
| `config/locale.lua`, `config/locales/*.lua` | Texts (English in `locale.lua`, other languages in `locales/`) |
| `shared/*.lua` | Shared definitions, such as the nail fit on the fingers and the walk-in reference looks |
| `client/api.lua`, `server/api.lua` | The exports |
| `client/target_open.lua` | Your own target or interaction script for the salon front door (`Config.Interaction.Target = 'custom'`) |
| `sql/*.sql` | The database schema |

### Your own target script

Set `Config.Interaction.Target = 'custom'` and fill in the two functions in `client/target_open.lua`:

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

Return `false` from `add` to let gfx-beauty use its built-in way. Points are removed and added again when they change (the salon was bought, the setting was switched), so `remove` must really take them away. Salon stations, walk-ins and "Do their makeup" always use the target script gfx-lib found.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| The bag does not open; the console says a model is not streamed | Start `gfx-beauty-props` before `gfx-beauty`, then restart the whole server |
| A game crash after restarting the props, the map or gfx-beauty live | Resources that load models and maps must start with the server. Restart the whole server with nobody in game |
| The Rockford salon is not there, or its stations float | `gfx-beauty-map` must run. Without it, remove or change the `rockford` entry in `config/salons.lua` |
| "add these items to your inventory" in the console | Add `makeup_bag` and `makeup_wipes` (see [Add the items](#4-add-the-items)) and restart the server |
| Items show an empty picture | Copy the PNGs from `images/items/` into your inventory's image folder |
| `/beautyadmin` says you have no permission | Put your identifier in `Config.Admins.identifiers`, or check your framework admin group (`Config.Admins.groups`) |
| Station, walk-in or "Do their makeup" options do not appear | gfx-lib needs `ox_target` or `qb-target` running, started before gfx-lib |
| Makeup disappears after the clothing or barber menu | Add your skin script's reload event to `Config.Paint.ReapplyEvents`, or call `exports['gfx-beauty']:Reapply()` after it |
| "The salon is busy. Your makeup will appear as soon as a slot frees up." | More than `SlotCount - 1` painted players are near each other. The makeup shows as soon as a slot frees up |
| A fifth colour does not show | A face shows four colours at most. Wipe one off with the cotton pad (keys 1 - 4) |
| A player's own makeup style from the character creator looks wrong near a painted player | The painted makeup uses the game's makeup and blush overlay styles. A player wearing one of those styles near a painted player can show the painted makeup on them too |
| Tools never run out | Your inventory has no item metadata support in gfx-lib. Set `Config.ConsumeWithoutMetadata = true` to use up one bag per save |
| No makeup walk-ins | Clock in at the reception. The salon needs a reception, a free chair and stock for `Config.Npc.Service`; check `DailyCap`, and `FreeSalons` for `free` salons |
| No nail walk-ins | The salon needs a free nail table and stock for nail services; check `Config.Nails.Walkins.Enabled` and its `DailyCap` |
| Nails are not visible | Gloves or arms that cover the fingertips hide them (`Config.Nails.Gloves`). Nails show on freemode characters only, within 15 metres |
| Stones look flat | They are 3D only within `Stones.ShowDistance` and for the nearest `MaxPlayers` players, and only once the props were loaded by a full server start |
| An image link is refused | `Config.Nails.Links.Hosts` limits the sites; only PNG, JPEG and WEBP up to `MaxKB` are accepted. With `Approval = true` a new picture waits for `/gfxb_nailimg approve <hash>` |
| The salon door stays locked or fights a door lock script | Leave `entrance` out of the salon when a door lock script manages that door |
| Walk-ins come every few seconds | `Config.DebugMode` is on (or was turned on in `/beautyadmin` > Settings > Debug mode). Turn it off |
