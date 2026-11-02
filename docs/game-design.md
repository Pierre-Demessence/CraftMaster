# Game design

CraftMaster (working title) is a browser incremental game about crafting with real materials in real quantities. You start with bare hands, clicking actions like "Gather wood" and "Make planks", and grow a production web of hundreds of items, handing repetitive work to workers and machines as it piles up.

This doc describes the game the design aims for. Numbers in examples are rough real-world illustrations, not balance values.

## Inspirations

- **Factorio**: recipes chaining into each other, automation as the answer to growing demand.
- **Kittens Game and similar idle games**: a mostly-UI game that starts with a few buttons and slowly becomes an economy.

CraftMaster takes the genre, not either game: its setting, items and mechanics are its own.

## Pillars

1. **Real quantities.** Resources are counted in real units (grams to megatonnes, litres, cubic metres, megajoules) with roughly real ratios between them.
2. **Nothing disappears.** Every recipe balances by mass; leftovers are byproducts, and byproducts are resources.
3. **Materials × shapes.** Shapes and materials are defined separately and combine, so hundreds of items come from a manageable amount of content.
4. **Scale is the progression.** Growth shows as physical scale (your first tonne, then thousands of tonnes), not as abstract numbers like 1e300.
5. **Energy is the real currency.** Workers eat food, machines burn fuel; food, fuel and production form one economy.
6. **Everything is input → output.** Every producer, building and research consumes something, which keeps demand growing.
7. **Real time, no simulated calendar.** Everything runs and is measured in real seconds; there is no in-game date, day count or age.
8. **No way to lose, light pressure.** Consumption and wear keep the player busy; nothing can fail for good.

## Core loop

1. Do a task by hand: gather, process, build.
2. Spend the outputs on tools, buildings and research that make tasks faster or unlock new ones.
3. New things consume more inputs; demand grows faster than hand work can follow.
4. Hand repetitive tasks to workers and machines. They consume inputs too (food, fuel, wear), which creates new demand upstream.
5. Research the next step and repeat, with more materials and bigger quantities.

### Example: the first minutes

1. Only gathering exists: sticks, stones (mostly fieldstone, some flint), plant fibre, wild food. Each runs on repeat until you pick another action.
2. Knap flint into an axe head, carve a handle from sticks, twist fibre into cordage, assemble a stone axe. "Fell trees" appears and yields logs by the tens of kilograms.
3. Logs and cordage pay for the first research, Shelter, which unlocks poles, clay and the hut.
4. A hut houses two workers, who arrive once there is food in stock.
5. You fell trees while a worker forages, and the next research choices appear: woodworking, stoneworking, fishing, pottery.

## Time and pacing

- There is no simulated time: an action never "takes a day" in the game, and there is no date, day counter, season or ageing. Mapping actions to game days would add constraints and invite questions the game doesn't want ("100 years have passed, shouldn't my character be dead?").
- Everything runs in real time. Tasks take real seconds, and production and consumption are rates per real second or minute: an automated saw uses so many kg of logs per minute to make so many kg of planks per minute.
- Ratios are realistic, durations are not. 100 kg of logs always gives about 55 kg of planks; how many seconds the sawing takes is a pacing choice.
- A recipe lists its inputs and outputs per cycle; over the cycle's duration they are rates. Splitting 100 kg of logs in 20 s uses 300 kg of logs per minute.
- Running costs are rates too: a worker eats so many kcal per minute while working, a machine burns so many MJ of fuel per minute while running. Tool wear is counted per cycle, so a faster producer wears its tools faster.

### Idle costs

A producer is idle in one of two ways:

- **Blocked**: it has a task but can't progress (inputs missing or output storage full).
- **Unassigned**: it has no task.

Each producer type sets its idle cost as a percentage of its active cost, separately for blocked and unassigned, so either kind of idle can cost nothing or a little. Starting values: a resting worker eats about half as much as a working one, in both cases; an idle machine costs nothing. Machines that must stay hot (a steam boiler, later) keep burning a share of their fuel while blocked. Fuel burned at a workstation is a recipe input, so a blocked kiln or furnace burns nothing.

## Tasks

Every producer (the player, each worker, each machine) runs one task at a time, on repeat, until told otherwise or blocked.

- The player sets their own task by clicking an action; picking another stops the current one.
- A producer that runs out of inputs or storage room idles and says why ("waiting for logs", "plank storage full").
- One-off tasks (building something, researching) end when done.
- Some tasks take a material choice: which tree species to fell, which fuel to burn.
- Workstations (a kiln, a furnace) are buildings where a producer runs a task. Machines are buildings that run their task themselves.
- A task that needs a tool (chopping needs an axe) uses the best one in stock for that task, unless its order names a preset, and wears it.

## Resources and units

- Mass is the main unit. Display scales automatically: g, kg, t, kt, Mt ("1.2 t", not "1200 kg").
- Volume (litres, m³) is used for liquids and storage space.
- Energy is stored in joules and displayed as kcal for food (the unit people know from food labels) and MJ for fuel and machines.
- Discrete items (tools, parts) are counted in pieces; each piece has a mass. Buildings are counted too, but stand outside storage.
- Storage capacity is a volume, shared by all resources, so density matters: light, bulky materials (wood, charcoal, wool) fill a shed long before dense ones (ore, metal). A resource's volume comes from its mass, its material's density and how well its shape packs: stacked logs leave gaps, planks stack tight.
- The player can dump any resource to free space; dumped mass leaves the game.
- Milestones are physical: "you have moved more stone than the Great Pyramid" (about 6 million tonnes).

## Materials and items

A real plank is never just "a plank": it is an oak plank or a pine plank, and it weighs, burns and breaks like oak or pine. The game works the same way: shapes are defined once, materials are defined once, and the combinations exist by themselves.

- **Material**: a substance with base properties: pine, oak, dolerite, clay, copper, bronze, iron…
- **Item type**: a shape or an assembly with one or more slots, each accepting a category of materials. A plank has one slot (any wood); an axe head has one slot (stone or metal); an axe has three (head, handle, binding).
- **Item**: an item type with its slots filled: "oak plank", "bronze axe head".
- **Items are materials too**: an item can fill a slot of another item type. A bronze axe head fills the head slot of a bronze axe.
- **Every part counts**: each slot contributes to the final item's stats in its own way, set by the item type. An axe's head sets how fast it chops and part of its durability; its handle and binding add durability. Finding the best combination is part of the fun.
- **Item identity**: an item is its type plus the material of every slot, so a bronze axe with an oak handle and one with a pine handle are different items, each with its own stack. An item is named after its main part, which each item type sets (an axe's head: "bronze axe"); its full composition is shown in its details, and variants of the same type group together in the inventory. Players only make the few combinations they want, so the number of possible variants never shows up as clutter.
- **Crafting menu**: to craft an item with several slots, the player picks a material for each slot from what they hold and sees the resulting stats, compared with the variants they already have, before crafting. A combination can be saved as a preset, reused for quick crafting and in automation orders.
- **Unique items**: milestone items (the first water wheel, a blast furnace) have fixed materials and exist once in the item list, next to the generated variants.

### Base and derived properties

Each material has a small set of hand-entered base properties. Every stat an item, building or machine shows is computed from them, so adding a material never means filling in dozens of stats by hand.

| Base property | Used for |
| --- | --- |
| Density | Mass of an item from its size; storage space |
| Energy per kg when burned | Fuel value |
| Burn temperature | Whether a fuel gets a workstation hot enough (wood can't melt copper, charcoal can) |
| Food energy | How many kcal a food gives per kg |
| Hardness | Tool speed and wear (with toughness); how long a material takes to cut or mine |
| Toughness | How fast tools and parts wear; how thin an edge can be without shattering. Measured the way each category fails: crack resistance for stone and metal, shock resistance for wood, pulling strength for fibre |
| Melting point | Which furnace can smelt or cast it |
| Heat conduction | Wall insulation, cookware |
| Electrical conduction | Wires and electric machines |

The set grows when a new mechanic needs a property that can't be derived from existing ones.

- **Real values first.** Base properties hold real measured values in real units, taken from sources. Players see familiar units as they are (kg, °C, MJ) and unfamiliar ones (hardness, toughness) as a relative rating.
- **Formulas must reproduce reality.** A derived stat's formula is kept only if, fed with real values, it gives real-world rankings: steel cuts better than bronze, bronze better than wood. If no reasonable formula does, that use gets its own property, set by hand from real-world knowledge.
- **Trade-offs and clear upgrades both exist**, and both come out of the real values rather than hand-tuning: a knapped flint head is quick to make but wears out fast while a ground stone head lasts longer but takes much longer to make, and bronze is simply better than copper.

Derived examples:

- A plank of 2 m × 20 cm × 2.5 cm is 0.01 m³: about 5 kg in pine (~500 kg/m³), about 7 kg in oak (~700 kg/m³).
- Burning an item releases its mass × its material's energy per kg: about 15 MJ/kg for dry wood, about 30 MJ/kg for charcoal.
- An axe's speed comes from its head's hardness and toughness together: a hard edge cuts, but only a tough material can be made into a thin edge without shattering. A stone edge fails by cracking and a metal edge by denting, whichever comes first, so flint, 23× harder than copper, still loses to it. Its durability comes from the toughness of its head, handle and binding. The formulas are in [material-stats.md](material-stats.md).
- A wall insulates better the thicker it is and the worse its material conducts heat.
- A furnace smelts an ore only if it reaches that metal's melting point.
- A battery's capacity comes from its pair of electrode materials (its chemistry), so a battery has two material slots.

## Recipes and byproducts

- A recipe is a process (split, saw, burn, smelt, forge, weave, assemble…) applied to inputs. A process is defined once and applies to every material in its category: "saw" works for every wood.
- Every recipe balances by mass. Whatever doesn't end up in the main output is a byproduct (offcuts, sawdust, slag, ash) or is listed as lost to the air (smoke, steam), so the player sees where every kilogram went.
- Burning fuel leaves a little ash and sends the rest to the air. Air drawn in by fires is not counted.
- Any item whose material burns is fuel: offcuts, sawdust and bark are fuel without a dedicated recipe.
- Besides what goes to the air, mass leaves the game only through dumping, research (items used up in experiments) and wear (bindings, nets and other cordage wear away). Buildings keep the mass they are built from.
- Sawing 100 kg of logs gives roughly 55 kg of planks, 30 kg of offcuts and bark and 15 kg of sawdust. Turning 100 kg of dry wood into charcoal gives about 25 kg of charcoal; the rest leaves as smoke and steam.
- Byproducts pile up in storage until the player unlocks a use for them, which hints at what to research next.

## Automation

Automation is relief: the player hands off a task to stop babysitting it, and focuses on the next thing.

- **Workers** are people. A worker needs a place in a house and eats food while working, and less while idle. Workers arrive when there is free housing and food in stock. They never age or die.
- **Machines** are buildings that run a task faster than hands, or on materials hands can't handle. They consume energy while running (fuel, water flow, later electricity) and wear out, needing replacement parts.
- **Orders**: a producer runs its task with an order: run forever, make N, or keep N in stock (it pauses when the stock is reached and resumes when it drops).
- There is no factory map and no visual flow editor. Views that help plan ratios (what feeds what, where the bottleneck is) can come later for players who like to optimize.

## Research

- A research tree gates new processes, item types, buildings and machines. Within researched content, material variants appear by themselves once you hold the material: no guessing combinations.
- Each research costs specific items to experiment on, plus work time from a producer. It is one more input → output layer pulling on production.
- Choosing what to research next is the player's main strategic choice, and it paces how much new content appears at once: research one thing, play with it, research the next.

## Pressure and failure

- There is no fail state.
- Pressure comes from consumption: tools wear out, workers eat, machines burn fuel and wear. Each new producer adds demand upstream: more machines need more fuel, fuel needs more workers, workers need houses and food, houses need planks, planks need wood.
- A worn-out tool or part breaks into byproducts: metal parts come back as metal to recast, wooden parts as offcuts, stone parts as flakes or grit, fired clay as sherds; cordage wears away.
- The player can never get stuck: basic gathering by hand needs no inputs and no tools, so any chain can be restarted from nothing.

## Long-term structure

### Stored time

- While the game is closed, nothing runs: the time away is banked as stored time, up to a cap (24 hours to start).
- On return, a popup shows how long you were away and offers to start spending the stored time now or keep it.
- Spending stored time speeds the whole game up (2× to start) until the stored time runs out or the player switches it off. At 2×, one real minute uses one extra minute of stored time.
- Keeping it is the point: the player can fix a bottleneck or build storage first, then spend the time on a better setup.
- Upgrades raise the cap and the top speed. They are rewards for physical milestones (your first tonne of bronze), which ties them to the scale pillar.
- A tab left open in the background is still running: when it becomes visible again, it catches up on its own, without banking, and shows a summary of what was produced and consumed.

### Fast-forward

Catching up a background tab runs production at the current rates until something changes (a stock runs out, a store fills, a tool wears out), recalculates the rates from the new state, and continues until the whole duration is covered. Applying the average rates of the last few minutes instead would keep consuming a stock after it ran out, and would count the player's manual actions. Storage limits bound how much piles up.

### Prestige

- There is no reset-for-a-permanent-bonus loop (prestige) in the first full version; the growing production web is the point. It may be considered much later.

## UI

- Mostly UI: lists, panels, buttons, progress bars. No map.
- Hundreds of resources stay readable through search, categories, pinned favourites, and rates shown next to stocks.
- An overview lists each resource's total production, total consumption and net balance per second or minute, whichever reads better.
- Icons are generated: one icon per shape, tinted and textured by its material. The name always accompanies the icon; a material is never identified by color alone.
- Desktop browser first, with a layout that doesn't break on tablets. Mobile comes later.

## Scope

Milestones, their order and what defines each as done are in [roadmap.md](roadmap.md).

- **Long-term goal**: the whole history of technology, from bare hands to modern times or space.
- **First full version**: one era, from bare hands to steam and early electricity.
- **Prototype**: a thin slice that proves the loop is fun: bare hands, stone and wood tools, first workers, copper and bronze smelting, and one first machine (a water-powered sawmill). About 55 item variants plus the tool combinations the player makes, a small research tree, both workers and machines. Its content is listed in [prototype-content.md](prototype-content.md).
