# Roadmap

Next ID: M4

Milestones in order, each with what defines it as done. The design they build toward is in [game-design.md](game-design.md).

## M1 Prototype

Proves the core loop is fun: from bare hands to a running water-powered sawmill, with the content in [prototype-content.md](prototype-content.md). Done when M1.9 is done.

Each slice ends with something playable or visible.

- **M1.1 Screen design.** A Claude Design canvas of the main screen and the panels it opens: resource list with stocks and rates, the player's current task, the crafting menu with material slots and stat comparison, research, workers and their orders, the production overview, the stored-time popup. Done when one variant is chosen.
- **M1.2 Foundation.** Project scaffold, content as data files (materials, item types, recipes, buildings, research), a real-time simulation loop, save and load in the browser. Automated tests check the content: every recipe balances by mass (gathering, which has no inputs, and research and construction, which consume items, are the exceptions), every item has a source, every research is reachable. Done when the game loads with the four starting gather actions (sticks, stones, plant fibre, forage), the content tests pass, and a reload keeps the game.
- **M1.3 By hand.** The player's repeat task, gathering, crafting with material slots, stat comparison and presets, tool speed and wear computed from the measured material values ([material-stats.md](material-stats.md)), tools breaking into byproducts, shared storage by volume with dumping, stocks with their rates, units that scale (g to t, m³ for storage). Done when a new game plays through the first minutes: gather, assemble a stone axe from its three parts, fell trees, watch storage fill.
- **M1.4 Research and building.** The research tree with item costs and work time, one-off construction (buildings stand outside storage), and the research Shelter, Woodworking, Stoneworking and Fishing with what they unlock, nets wearing like tools. Done when you can research Shelter and build a hut, then a shed, and craft a second axe with a different head or handle and compare its stats before crafting.
- **M1.5 Workers.** Workers arrive with beds and food, eat (in kcal) while working and less while idle, take tasks with orders (run forever, make N, keep N in stock) and say why they're blocked. The production overview shows rates per minute; search, categories and pins keep the resource list readable. Done when a worker forages while you fell trees, and a "keep 50 kg of planks" order pauses and resumes on its own.
- **M1.6 Stored time.** Time away banked up to 24 hours, the return popup, the 2× speed-up, and background-tab catch-up with its summary. Done when closing the game for 10 minutes gives 10 minutes of stored time that runs the game at 2×.
- **M1.7 Fire and metal.** The research Pottery, Charcoal, Prospecting, Copper smelting and Bronze with what they unlock: kiln and furnace as workstations, fuel choice with temperature limits, fuel energy in MJ, the burning rule (ash and air), charcoal, smelting, alloying, casting, crucibles wearing into sherds, and broken metal tools coming back as metal. Done when you can cast a bronze axe head, and the furnace explains that only charcoal burns hot enough.
- **M1.8 First machine.** The research Sawing and Water power: hand saws, then the water-powered sawmill, which runs "Saw logs" by itself and wears its saw. Done when the sawmill runs without a worker: the prototype's goal.
- **M1.9 Balance pass.** Tune durations, yields and costs so a new game reaches the sawmill in about 2 hours of active play, using workers and stored time along the way, with the food targets in prototype-content.md met. Done when a fresh playthrough reaches the sawmill in 1.5 to 2.5 hours.

## M2 First full version

One era, from bare hands to steam and early electricity, built on the prototype: iron, steam power, the first electric machines, and the backlog items tagged M2. Done when a new game plays through to the first electric machine.

## M3 Later eras

The long-term goal: the rest of the history of technology, toward modern times and space. Done when a new game plays through to the space era.
