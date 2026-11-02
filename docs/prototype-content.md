# Prototype content

The prototype is the thin slice described in [game-design.md](game-design.md) (Scope). This doc lists its content: materials, items, tasks, buildings and research. All numbers are starting values for balancing, picked from rough real-world data. Once the content lives in the game's data files, those files are the source of truth and this doc keeps only what the data doesn't show (intent, balance targets).

## Goal

The prototype ends when the water-powered sawmill runs. On the way the player goes through hand gathering, stone tools, first workers, clay and charcoal, copper, bronze and sawing.

## Materials

All values are real, most measured directly. Their sources, the exceptions (derived, calculated or not yet confirmed from a primary source), and the tool formulas built on them are in [material-stats.md](material-stats.md).

- Hardness is the mean pressure under an indenter, in MPa: Vickers hardness for stone and metal, Janka hardness over its 1 cm² ball area for wood.
- Toughness is measured the way each category fails, since an item slot only ever holds one category: fracture toughness in MPa·√m for stone, ceramic and metal; work to maximum load in bending, in kJ/m³, for wood; tensile strength, in MPa, for fibre and bark.
- "?" marks a value that applies but has no measured source yet.

| Material | Density (kg/m³) | Burn energy (MJ/kg) | Burn temp. (°C) | Food (kcal/kg) | Hardness (MPa) | Toughness | Melts at (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Deadwood | 450 | 15 | 900 | – | 23 | 17 kJ/m³ | – |
| Pine | 500 | 15 | 900 | – | 25 | 68 kJ/m³ | – |
| Oak | 700 | 15 | 900 | – | 60 | 102 kJ/m³ | – |
| Ash wood | 670 | 15 | 900 | – | 59 | 115 kJ/m³ | – |
| Bark | 450 | 14 | 850 | – | – | 80 MPa | – |
| Plant fibre | 1,500 | 15 | 850 | – | – | 700 MPa | – |
| Charcoal | 400 | 30 | 1,250 | – | 3 | – | – |
| Flint | 2,600 | – | – | – | 11,200 | 1.85 MPa·√m | – |
| Dolerite | 2,890 | – | – | – | ? | 3.0 MPa·√m | – |
| Clay | 1,900 | – | – | – | – | – | – |
| Fired clay | 1,900 | – | – | – | ? | ? | – |
| Copper ore | 3,500 | – | – | – | ? | – | – |
| Tin ore | 6,500 | – | – | – | 13,200 | – | – |
| Copper | 8,960 | – | – | – | 490 | ≥ 88 MPa·√m | 1,085 |
| Tin | 7,290 | – | – | – | 50 | – | 232 |
| Bronze | 8,800 | – | – | – | 950 | ? | 950 |
| Wild food | 900 | – | – | 1,000 | – | – | – |
| Fish | 1,050 | – | – | 1,200 | – | – | – |
| Slag | 3,000 | – | – | – | – | – | – |
| Ash | 2,300 | – | – | – | – | – | – |

- All wood counts as seasoned (dry); drying is not in the prototype. Deadwood is lightly decayed pine: decay costs wood little hardness but most of its toughness.
- Copper and bronze values are as cast, since parts come out of a mold.
- Ash wood is the toughest wood, which is why it makes the best handles. "Ash" alone is the residue fires leave.
- Fieldstone is dolerite (diabase), a fine-grained tough rock Neolithic people ground into axes; granite would make a useless head (see material-stats.md).
- Flint is the hardest tool material but shatters easily; bronze is far softer than flint, but its edge dents instead of shattering.
- Charcoal is the only fuel hot enough to melt copper and bronze, so copper smelting depends on making charcoal.
- Byproducts with a use: offcuts, sawdust and bark are fuel, and bark also makes cordage.
- Byproducts with no use yet: flint flakes (flint), stone grit (dolerite), sherds (fired clay), slag and ash. They pile up as hints of later research, and can be dumped.

## Items

Bulk items are held by mass; pieces are counted, each with a mass.

| Item type | Kind | Material slots (prototype variants) |
| --- | --- | --- |
| Sticks | bulk | deadwood |
| Logs, poles, planks, sawdust | bulk | pine, oak, ash wood |
| Offcuts | bulk | deadwood, pine, oak, ash wood |
| Fieldstone, flint, clay, plant fibre, bark, charcoal | bulk | their own material |
| Copper ore, tin ore, copper, tin, bronze | bulk | their own material |
| Wild food, fish | bulk | their own material |
| Fired bricks | bulk | fired clay |
| Flint flakes, stone grit, sherds | bulk | flint, dolerite, fired clay |
| Slag, ash | bulk | their own material |
| Cordage | bulk | plant fibre, bark |
| Axe head, pick head | piece, 0.5 kg (flint) or 1 kg | flint, dolerite, copper, bronze |
| Saw blade | piece, 0.5 kg | copper, bronze |
| Handle | piece, 1 kg | deadwood, pine, oak, ash wood |
| Axe, pick | piece | head + handle + binding (0.2 kg cordage) |
| Saw | piece | blade + handle |
| Fishing net | piece, 3 kg | cordage |
| Clay mold | piece, 1 kg | fired clay |
| Crucible | piece, 2 kg | fired clay |

That is about 55 variants, plus whichever tool combinations the player makes (up to 32 axes, 32 picks and 8 saws).

## Tasks

Durations are seconds per cycle at base speed; tools and materials change them (see Tools). Every recipe balances by mass.

Burning rule: fuel leaves ash (about 1% of its mass for wood, 3% for charcoal) and the rest goes to the air. Air drawn in by fires is not counted. "Fuel" means any item whose material burns, chosen by the player; a task that needs heat only accepts fuels whose burn temperature reaches it.

### Gathering

| Task | Needs | Output per cycle | Duration | Unlocked by |
| --- | --- | --- | --- | --- |
| Gather sticks | – | 5 kg sticks | 3 s | start |
| Gather stones | – | 8 kg fieldstone, 2 kg flint | 4 s | start |
| Gather plant fibre | – | 2 kg plant fibre | 3 s | start |
| Forage | – | 1 kg wild food | 4 s | start |
| Fell trees (pine, oak or ash) | axe | 50 kg logs | 10 s | start |
| Cut poles (pine, oak or ash) | axe | 10 kg poles | 6 s | Shelter |
| Dig clay | – | 20 kg clay | 5 s | Shelter |
| Fish | fishing net | 2 kg fish | 5 s | Fishing |
| Mine copper ore | pick | 5 kg copper ore | 8 s | Prospecting |
| Collect stream tin | – | 0.5 kg tin ore | 6 s | Prospecting |

### Crafting by hand

| Task | Needs | Inputs | Outputs | Duration | Unlocked by |
| --- | --- | --- | --- | --- | --- |
| Twist cordage | – | 1 kg plant fibre or bark | 1 kg cordage | 3 s | start |
| Knap head (axe or pick) | – | 2 kg flint | 0.5 kg head, 1.5 kg flint flakes | 8 s | start (axe), Stoneworking (pick) |
| Grind head (axe or pick) | – | 3 kg fieldstone | 1 kg dolerite head, 2 kg stone grit | 20 s | Stoneworking |
| Carve handle | – | 2 kg sticks or poles | 1 kg handle, 1 kg offcuts | 6 s | start |
| Assemble axe or pick | – | head, handle, 0.2 kg cordage | the tool | 3 s | start (axe), Stoneworking (pick) |
| Assemble saw | – | blade, handle | saw | 3 s | Sawing |
| Knot net | – | 3 kg cordage | fishing net | 10 s | Fishing |
| Split logs | axe | 100 kg logs | 35 kg planks, 53 kg offcuts, 12 kg bark | 20 s | Woodworking |
| Saw logs | saw | 100 kg logs | 55 kg planks, 18 kg offcuts, 15 kg sawdust, 12 kg bark | 15 s | Sawing |

Splitting and sawing make the same planks; sawing wastes much less of the log. That is the first "better process, better yield" moment.

### Kiln

Firing needs 800 °C, which every fuel in the prototype reaches. Fired clay keeps about 83% of the wet clay's mass; the water leaves as steam.

| Task | Inputs | Outputs | Duration | Unlocked by |
| --- | --- | --- | --- | --- |
| Fire bricks | 12 kg clay, 3 kg fuel | 10 kg fired bricks, ash, rest to air | 20 s | Pottery |
| Fire mold | 1.2 kg clay, 0.5 kg fuel | 1 clay mold, ash, rest to air | 10 s | Copper smelting |
| Fire crucible | 2.4 kg clay, 1 kg fuel | 1 crucible, ash, rest to air | 12 s | Copper smelting |
| Make charcoal | 100 kg of any wood item (sticks, logs, poles, offcuts, sawdust; not bark) | 25 kg charcoal, rest to air | 60 s | Charcoal |

### Furnace

Every furnace task wears a crucible. Smelting needs charcoal itself, not just heat: it fuels the fire and pulls the metal out of the ore. Alloying and casting need a fuel that reaches the metal's melting point, which only charcoal does in the prototype.

| Task | Inputs | Outputs | Duration | Unlocked by |
| --- | --- | --- | --- | --- |
| Smelt copper | 10 kg copper ore, 15 kg charcoal | 2.5 kg copper, 6 kg slag, ash, rest to air | 30 s | Copper smelting |
| Smelt tin | 10 kg tin ore, 5 kg charcoal | 6 kg tin, 2 kg slag, ash, rest to air | 20 s | Bronze |
| Alloy bronze | 9 kg copper, 1 kg tin, 3 kg charcoal | 10 kg bronze, ash, rest to air | 20 s | Bronze |
| Cast part | 1 kg metal (0.5 kg for a saw blade), 1 clay mold, 1 kg charcoal | the part, 1 kg sherds, ash, rest to air | 15 s | Copper smelting (copper heads), Bronze (bronze), Sawing (saw blades) |

### Construction (one-off)

| Building | Cost | Provides | Duration | Unlocked by |
| --- | --- | --- | --- | --- |
| Hut | 60 kg poles, 40 kg plant fibre, 5 kg cordage, 200 kg clay | 2 beds | 30 s | Shelter |
| Shed | 150 kg planks, 40 kg poles, 5 kg cordage | +10 m³ storage | 40 s | Woodworking |
| Kiln | 300 kg fieldstone, 150 kg clay | workstation for kiln tasks | 40 s | Pottery |
| Furnace | 200 kg fired bricks, 100 kg clay, 100 kg fieldstone | workstation for furnace tasks | 60 s | Copper smelting |
| Water-powered sawmill | 400 kg planks, 100 kg poles, 500 kg fieldstone, 20 kg bronze, 1 saw | machine: runs Saw logs by itself at 3× speed, wearing its saw | 120 s | Water power |

The sawmill needs no fuel or worker; its running cost is saw wear, so it keeps pulling bronze, molds and charcoal from the economy.

## Tools

- Speed and head life come from the head's edge strength: the stress at which its edge cracks (stone) or dents (metal), whichever comes first. Speed grows with edge strength, head life with its square.
- Handle life grows with the handle's toughness and binding life with the binding's; the tool wears out as their wear adds up, the head counting most.
- The worked material slows a task by the cube root of its hardness ratio to the softest material the task accepts.
- Formulas, constants and sources are in [material-stats.md](material-stats.md).
- Rankings the formulas give, which any change must keep:
  - A knapped flint head is quick to make; a ground dolerite head takes longer to make but cuts about 1.6× faster and lasts about 2.6× longer.
  - A cast copper head is about level with dolerite, but comes back as metal to recast; bronze cuts about 3× faster than flint and lasts about 9× longer, and beats copper in every way.
  - Handles: ash wood, then oak, then pine, then deadwood.
  - Bindings: plant fibre cordage beats bark cordage.
  - Felling oak takes about 1.3× as long as pine.
- A tool wears a little each cycle, and so do fishing nets and crucibles. Worn-out items break into byproducts: metal parts come back as metal to recast, handles as offcuts, stone heads as flakes or grit, crucibles as sherds; bindings and nets wear away.

## Food and workers

- Wild food from foraging comes first; fish, faster to get, comes with Fishing.
- Workers arrive one at a time while there is a free bed and food in stock.
- Workers eat from any food in stock (see Idle costs in game-design.md).
- Balance targets: one forager feeds about 3 working workers, one fisher about 6. Since every task is sped up, per-minute eating looks far bigger than a real person's; the ratio between food produced and eaten is what stays realistic.

## Storage

- The starting clearing holds 5 m³; each shed adds 10 m³. All resources share this space.
- A resource's volume is its mass divided by its material's density and by its packing (how much of a stack is solid). Starting packing: logs 0.6, poles 0.5, planks 0.9, sticks, offcuts and sawdust 0.4, loose plant fibre and bark 0.1, cordage 0.3, clay 0.7, stone, ore, charcoal, bricks, flakes, grit, sherds and slag 0.6, ash 0.3, bulk metal 0.7, food 0.5, pieces 0.5.
- Example: a tonne of pine logs takes about 3.3 m³; a tonne of copper about 0.16 m³.
- Buildings don't use storage space.

## Research

Each research consumes its cost and some work time from a producer: about 30 s for the first ones, a few minutes for the last.

| Research | Needs | Cost | Unlocks |
| --- | --- | --- | --- |
| Shelter | – | 30 kg logs, 5 kg cordage | Cut poles, Dig clay, Hut, workers |
| Woodworking | Shelter | 100 kg logs | Split logs, Shed |
| Stoneworking | – | 20 kg flint, 30 kg fieldstone | Grind head, pick heads, Assemble pick |
| Fishing | Shelter | 10 kg cordage | Knot net, Fish |
| Pottery | Shelter | 50 kg clay, 20 kg sticks | Kiln, Fire bricks |
| Charcoal | Pottery | 100 kg logs | Make charcoal |
| Prospecting | Stoneworking | 1 pick | Mine copper ore, Collect stream tin |
| Copper smelting | Charcoal, Prospecting | 30 kg copper ore, 50 kg charcoal | Furnace, Smelt copper, Fire mold, Fire crucible, Cast part (copper heads) |
| Bronze | Copper smelting | 10 kg copper, 5 kg tin ore | Smelt tin, Alloy bronze, Cast part (bronze) |
| Sawing | Bronze, Woodworking | 5 kg bronze, 50 kg planks | Cast part (saw blades), Assemble saw, Saw logs |
| Water power | Sawing | 200 kg planks, 50 kg poles | Water-powered sawmill |

## Not in the prototype

Deliberately left out to keep the slice thin: drying green wood, hides and leather (bellows), farming, food spoilage, cold and insulation, separate storage types, upgrades to stored time, uses for flint flakes, stone grit, slag, ash and sherds, and anything electric.
