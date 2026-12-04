# Rackcraft changelog

What's coming next, and what changed in each release. There are two parts:

- **[Rackcraft (the mod)](#rackcraft-the-mod)**: Rackcraft and its add-ons, Quartermaster and the Grid Charger
- **[Rackcraft: The Modpack](#rackcraft-the-modpack)**: the modpack built around it

The newest is at the top of each.

Ideas that have been turned down are on the [won't-do list](WONT-DO.md).

Found a problem with a release? [Open an issue](https://github.com/azerbai/rackcraft-issues/issues/new/choose), or type `/rcfeedback` in game.

---

# Rackcraft (the mod)

## Coming next

These are planned, not promised, and there are no dates. The order can change, and feature requests can move things up. Every compat feature is optional: without the other mod, Rackcraft plays exactly as before.

- **Rackcraft on Forge 1.20.1 (3.1).** The same mod for Forge packs, alongside the Fabric build.

## Rackcraft 3.0.1 (2026-12-04)

A bug-fix release: rival companies can no longer use your machines, fewer lost items, less lag. No world changes; just swap the jar. Needs Fabric Loader 0.16.0 or newer.

**Your stuff stays yours**
- Rival companies can no longer use, repair or inspect your Rail Cannon, rename your Patch Panel, or cut your fiber links with a Fiber Splicer.
- ComputerCraft: a computer placed by another company can no longer launch your rockets or read your balance, history or machine contents. Computers placed before 3.0.1 keep working as before.
- The Constructor Gauntlet, Terraformer and Cable Planner respect spawn protection.
- Site Planner drones no longer dig up a chest or anything else built on a planned spot while they were on their way.

**Nothing lost**
- Logging out while seated in a Rail Cannon no longer drops you near the world origin.
- The Storage Exporter no longer deletes items (and the RackCoin spent on them) when storage is full; anything storage can't take is dropped on the exporter.
- Station Cores keep their loaded chunks across server restarts.
- A lit tokamak is no longer quenched when part of its ring is out of loaded range.
- The ending's shutdown no longer finishes early just after a restart while the base is still powered.
- Fixed a rare chance of losing recent company membership changes.

**Fixes you'll notice**
- Teleport pads no longer send you straight back where you came from.
- Shackle chains draw reliably with more than one company; Storage Links show your own company's counts; one company's debris hit no longer protects every other company.
- Scriptorium Desks in generated buildings keep their librarian.
- The Cable Planner won't lay a route in the wrong place after you travel.
- Hostile sites spawn the configured number of scavengers instead of several times as many (big bases are easier now).
- The Hydrogen Jetpack no longer wears out.
- Blast Door gates of up to 512 doors open and close together.
- Batteries no longer deliver a little more than they hold as they run out.
- Splash potions and bottles o' enchanting follow low gravity.
- Jetpacks in a Trinkets slot keep working after an error.
- The contract quality bar matches real progress; the Thermal Scanner no longer shows negative temperatures.
- Autocrafting: up to 256 jobs can be queued per storage network (`storage.maxQueuedCraftJobs` in the config, 0 for no limit). Printing extra copies of finished AI work stops at 20 contracts and copies.
- Screens: the Arms tab's Buy and ammo buttons show properly; clicking an item no longer leaves the search box holding your keys; less stutter in the Terminal with thousands of item types.
- The vacuum warning and ending effects no longer follow you to the next server or world.
- The Rail Cannon's third-person camera no longer ends up inside roofs and cliffs.
- A gun's hold animation plays only on the gun you're using.
- Handbook: the Silver and Bronze Chiplet, Coke and Steel Ingot pages show their recipe.
- With Create installed, the Dynamo Coupler and Rack Motor break at pickaxe speed. The Vehicle Chassis shows its proper name.

**Less lag**
- Orbital strikes, cables in big bases, the Site Planner, maglev station clicks, Terraformer Smooth and fans at the edge of loaded land no longer load land far outside view.
- Holding a Thermal Scanner in multiplayer, big assembly lines, large pylon networks and the tokamak build guide all cost less.
- Fixed memory leaks when switching worlds, and a rare crash looking at cables.

**Add-ons**
- **Quartermaster 1.5.1:** if a gun or vehicle mod update stops restocks from working, the ammo and RackCoin are returned (with a warning) instead of lost. Orbital supply drops slow down smoothly instead of jittering. One unusual vehicle recipe from another mod no longer empties the Dealership.
- **Grid Charger 1.2.1:** if a Superb Warfare update stops ammo hold refills from working, the ammo is returned instead of lost, and refills pause with one log line instead of failing every step.

## Rackcraft 3.0.0 (2026-11-21)

The megaprojects update. Back up your world first: 3.0 changes launch pads, rockets and the RC-1.

- **Megaprojects.** Five long late-game builds, each started from its own site block and fed RackCoin, compute and top-end parts, stage by stage. Broke means paused, never failed.
  - **Dyson Swarm** (Megaproject Office): commissions your Dyson Mirrors into one swarm. Mirrors give up to 6 MW each, Rectennas take more, solar works at night, and the swarm shows as a ring in the sky. The new Mirror Cassette puts four mirrors up on one launch.
  - **Lunar Mass Driver:** a line of coils on the Moon that fires stacks home to a Catcher in the Overworld every 10 seconds.
  - **Space Elevator** (cargo only; players still ride rockets): a tether from an Anchor to your station, with climbers you can watch ride it. Moon Cargo Pods can come down it instead of burning in.
  - **Global Network:** link abandoned data centers with your own racks for more mining and better contract pay. The Ops Terminal maps the network.
  - **Matrioshka Brain:** five shells round the sun after Go Public. Complete, mining and compute double.
- **Launch pads come in sizes.** 3x3 for one-stage rockets, 4x4 for two stages, 9x9 for the Saturn V. **Your existing 3x3 pads keep flying one-stage rockets**; bigger rockets need a bigger pad.
- **Rockets are the size they should be.** About 14 blocks for one stage, 30 for two, 90 for a Saturn V, all remodelled with proper engines, the Apollo spacecraft on crewed flights and shock diamonds in the exhaust.
- **Stages separate and fall.** Spent stages come off the rocket and tumble back to the ground, crashing in a fireball, while the next stage lights up and carries on.
- **Ride inside the capsule.** Crewed flights put you inside the command module, with windows to look out of, instead of on the outside of the rocket.
- **Rockets sound like rockets.** A deep, rumbling roar instead of a high crackle.
- **Smoke looks like smoke.** Exhaust and launch clouds blend into each other instead of hiding each other behind hard-edged squares.
- **A real countdown.** 15, 30 or 60 seconds with Launch Control's calls, LOX venting, the water deluge, engines on their hold-downs and the ground shaking.
- **Crewed launches need a Launch Tower.** A crew access arm swings out to the rocket; walk out to board, and it swings back at T-30.
- **Earmuffs.** Stand too close to a Saturn V without them (or a sealed Pressure Helmet) and you get three minutes of ringing ears. Nobody gets hurt.
- **The RC-1 Rail Cannon is back.** A new gunmetal model with lit strips that show its condition, a damage model (wear, heat, Repair Kits), armour-piercing rounds that bore through, HE that throws fragments, a chase camera, and one-shot kills on Superb Warfare ground vehicles. Craters come out as clean bowls now.
- **Weapons, sentries, the bomber and the EMP grenade remodelled**, with about twice the detail.
- **Warheads:** no more pillars of ore left after a blast, solid mushroom clouds, and **no more long server freeze after a big warhead** (from up to a minute down to about 2 seconds).
- **New:** a History tab on the Ops Terminal (your company's firsts, printable as a book), long-haul Fiber links between bases for better contract pay, and the Data Technician villager, who sells spare parts and buys your dead modules.
- **Mod support** (all optional): Simple Voice Chat Intercoms and a Burner Phone company radio, Create Dynamo Coupler and Rack Motor (native, no Crafts & Additions needed), ComputerCraft peripherals for every machine, a Patchouli Rackcraft Handbook, and Distant Horizons range for the Elevator tether.
- **Fixes:** a Survey Satellite with nothing left to find no longer stalls the server, Launch Control says exactly why a pad can't launch, and the Ops Terminal's tabs fit on big facilities.
- **HD packs updated for 3.0.** The 2.9 HD packs don't fit the new models, so grab the 3.0 ones.
- **Quartermaster 1.5.0** (needs 3.0): howitzers, tank guns and huge explosions close by now ring your ears like a Saturn V does (Earmuffs work on guns too), and long bursts of automatic fire right next to you muffle things a bit. Sneak-use a Delivery Marker with a Heat Shield and something in orbit, and the vehicle comes down from orbit in a Cargo Pod in a few seconds instead of on a chute.
- **Grid Charger 1.2.0** (needs 3.0): two working Comms Satellites keep your Grid Links up through solar storms, and airports now have a 3x3 Launch Pad for your first rocket.
- **Dev Tools 1.1.0:** scripts can wait for a command to pass (`waitfor`) and refuse to run in the wrong dimension (`require dimension`).

## Rackcraft 2.9.0 (2026-11-13)

- **Helicopters on the vehicle line** (with Superb Warfare). The AH-6 and Mi-28 now build on an Assembly Line and take the line's upgrades. Planes and airships stay at Superb Warfare's table.
- **The line replaces Superb Warfare's Vehicle Assembling Table** for every vehicle it can build. The table, JEI and the recipe book stop offering those, and the table's screen says they're built on the Assembly Line now. Boats, emplacements, planes and airships stay at the table. Server owners can turn this off in the config.
- **Jetpack in a Trinkets slot.** With Trinkets installed, the Hydrogen Jetpack can be worn in the back slot, so your chestplate slot stays free.
- **Xaero's Minimap waypoints.** Placing a Launch Control or Docking Port, or a survey finding a campus or data center, offers the spot as a waypoint you can click in chat.
- **Fixed:** drifting in zero-g no longer gets you kicked for flying on servers that don't allow flight. In orbit, Ops and the Exchange now say when "No signal" is a solar storm blinding your Ground Link.
- **Beta builds now say so.** A test build warns you to back up your world each time you join. Full releases like this one don't.
- **Quartermaster 1.4.0** (needs Rackcraft 2.9.0): vehicle holds now carry flares or smoke, so decoys actually load. Guns on a stand without a battery no longer spam Superb Warfare warnings. The dealership keeps selling vehicles that are no longer on the table.

## Rackcraft 2.8.0 (2026-11-05)

- **Solar flares break things, off the Earth only.** A flare can fry unshielded racks in orbit or on the Moon, even with nobody up there. Put a Whipple Shield or Sintered Regolith overhead. It can also destroy a satellite, unless you've researched Radiation Hardening, and an unshielded Ground Link loses signal until the storm passes.
- **Fried racks: repair or salvage.** Space Repair Kits save the rack and its modules, and a rack of better cards takes more kits. Or strip it for Fried Modules, which an E-Waste Recycler turns into silicon and chips by tier.
- **Cold snaps.** Intakes run cooler, but cooling towers ice up. Heat waves and cold snaps now depend on the biome, and only happen in the Overworld.
- **Hosting Contracts.** Longer leases that pay more, but only racks that aren't throttling count. Off-planet ones pay the most and only count racks in space. Keeping your promises builds a reputation that makes every offer pay better.
- **Upgrades for line-built vehicles** (with Superb Warfare). Research up to three times the health and battery, and 20% less damage. Jade shows a vehicle's health, battery and tier.
- **Space weather on the Ops Terminal:** the countdown to a flare, and how much of your hardware is unshielded. Four new advancements too.
- **The RC-1 Rail Cannon is off the market until 3.0**, when it comes back rebuilt. A cannon you've already built stays but won't fire, and breaking it gives it back. You keep your rounds and research.
- **Fix:** Compute Leases and frontier runs could lose uptime or roll back because of dimensions with none of your racks in them. A lease can now also use racks in several dimensions.
- **Set your own ammo prices (Quartermaster 1.3.0).** Right-click an uplink, or press the Uplink Settings key while wearing it, to set the most it pays: a percentage of list price, RC per unit, or both. Vehicles with big magazines were stuck at the old fixed cap. You can also have it leave a share of your balance alone. The action bar now tells you when a cap or limit stopped a purchase.
- **Chargers service parked vehicles (Grid Charger 1.1.0).** A vehicle parked within 12 blocks is repaired and its hold refills from your nearby storage. It has to be out of the fight for 10 seconds first.
- **Solar storms cut Grid Links off the Earth,** unless the charger has a shield overhead.
- **Fixed:** airport chargers can now be claimed by companies and FTB parties, and a Grid Link now follows you when you change company.
- **Solar storm warnings are private now.** Your own Comms Satellite warns you a minute ahead; without one you get 10 seconds. A company leader can share their warnings with everyone: `/company stormwarnings share`.
- **Fixed for servers with more than one company:** one company's sealed rooms could lose their air because of another company in the same dimension, a founded company's Power Beacons sent no power, random events could hit other companies' machines, and companies could see each other's clusters and autocraft jobs. Ex-members could also still reach a company's storage through a Wireless Transmitter whose chunk was unloaded.
- **Fixed item loss:** a Cargo Pod now comes back if you break its Launch Control mid-flight, a vehicle delivery lands on top of a chest instead of replacing it, items in a terminal's crafting grid survive a disconnect, shift-crafting drops what doesn't fit, and belts no longer copy or delete part of a stack. A Storage Exporter now feeds a belt one item at a time.
- **Moon goods aren't for sale.** Helium-3, titanium, oxygen, heat shields, lunar ice and raw ilmenite are off the Exchange: you have to go and get them, or make them. Regolith, Sintered Regolith, Excavator Teeth, Regolith Sifters and Excavators and Ascent Stages are still sold, at much higher prices, once you've researched the Lunar Landing.
- **Vehicles need Prime Brokerage,** like guns. Top-quality AI contracts pay more than the next tier down, and no longer pay almost nothing.
- **Fixed a server crash** when drones printed a Blueprint containing blocks with no facing, like steel blocks or floor tiles.
- **Fixed hydrogen loss:** breaking one block of a big Hydrogen Tank no longer destroys most of what's in the rest of it. Blueprint racks get the modules they were scanned with, and a recalled warhead comes back to a buyer who was offline.
- **Fixed on the Exchange's arms counter:** clicking an empty spot could silently buy something.
- **More fixes for servers with several companies:** belts follow their own company's research, rivals can't use your sentries, patch panels, maglev stations or teleport pad links, fiber bandwidth is your own, building tools respect Lunar Claims, each company's plot stays put when another closes, and the ending no longer spills between companies. A broken config file also no longer stops the game from starting.
- **Fixed:** solar flares no longer fry unclaimed racks in ruins, Moon land claims follow their beacon when it changes hands, and a very large storage network can no longer stop the server: the terminal lists what fits and says how many types it left out. Singleplayer worlds no longer inherit a storm or a running job from the last world you played.

## Rackcraft 2.7.1 (2026-11-03)

- **Superb Warfare's screen effects work with the normal Architectury.** Architectury and Superb Warfare used to clash over how screen shaders load, which broke them, so the modpack needed a modified copy of Architectury. Rackcraft now settles the clash itself, so the pack uses the official, unmodified Architectury.

## Rackcraft 2.7.0 (2026-11-03)

- **Companies follow FTB Teams.** With FTB Teams installed, your FTB party is your company: same name, same members, and the party owner leads it. If you already had a company, your party takes it over, with its balance, research and machines. Leaving the party leaves the company. Players who aren't in a party keep the company they have.
- **The Grid Interface**, a new block that connects Rackcraft power to other mods' energy. With Crafts & Additions, an Alternator on a Create shaft powers your grid at about 1 kW per 256 SU. After the cheap new **Grid Export Permit** research, the grid can run an Electric Motor too, but at a poor rate and with a cap, so a fusion ring can't spin Create forever. Server owners can change all the rates in the config.
- **Create recipes** (only with Create installed): crush Bauxite Ore and Failed Modules, press Copper Wire, and mix Steel in a heated Basin.
- **Create Display Links**: show your RackCoin balance, mining rate, share price, a machine's power or a battery's charge on display boards and nixie tubes.

## Rackcraft 2.6.0 (2026-11-02)

- **Ruins are finders keepers.** Machines in Rackcraft structures (abandoned data centers, the Hyperscale Campus, the Military Base, the Moon sites) now belong to nobody, and the first company to use one claims it, free. Before, they all belonged to the default company, so anyone in a company of their own was locked out of every ruin. Ruins in existing worlds work the same way, until someone in the default company uses them. Server operators can move machines between companies with `/company reassign`.
- **JEI recipe pages** for the Assembly Line (each part in order, the robots, the time and the research needed) and for all 12 processing machines. Items with no recipe, like ores, Moon soil and ruin loot, get a page saying where they come from.
- **Jade tooltips** for machines and cables: a machine's readings and who owns it, and a cable's paint and status. Hold Shift for the power network and coolant loop.

JEI and Jade are optional: without them, Rackcraft plays exactly as before.

## Rackcraft 2.5.0 (2026-11-01)

- **Feedback from the game.** The first time you join a world, one chat message links to this issue tracker. `/rcfeedback` shows it again. To turn it off, set `feedback.prompt: false` in `rackcraft.json`.

## Rackcraft 2.4.1 (2026-10-31)

- **Fix:** `/locate` on a Rackcraft structure no longer freezes the game for minutes, especially with Tectonic or Terralith installed. Where structures generate is unchanged.

## Rackcraft 2.4.0 and Quartermaster 1.2.0 (2026-10-27)

- **Vehicle lines (first version).** With Superb Warfare installed, its ground vehicles can be built on the Assembly Line. The robots fit each part in turn until the finished vehicle drives off the belt. Needs Prime Brokerage research.
- Rackcraft's steel now counts as steel for other mods' recipes.
- **Fix:** Superb Warfare shells no longer pile up at spawn every time the server starts.

## Rackcraft 2.3.0 (2026-10-27)

- **A fair final fight in armed worlds.** With Superb Warfare or TaCZ installed, the final boss is much tougher and won't let you hide in a vehicle. To turn this off, set `ending.armedWorld: false`.
- **Fix:** the first quarter's target after going public is now reachable.

## Rackcraft 2.2.2 (2026-10-22)

- **Pylons keep their grids loaded,** so two bases far apart can share power. There's a cap on loaded chunks, and `building.pylonsLoadChunks: false` turns it off.

## Rackcraft 2.2.1 and Quartermaster 1.1.1 (2026-10-21)

- **A Company tab** on the Ops Terminal once you go public, and you can pick your own stock ticker.
- **Fix:** the vehicle dealership no longer drops ammo near spawn.

## Rackcraft 2.2.0 (2026-10-21)

- **The Helium-3 supply line.** The Regolith Excavator mines on the Moon, and Cargo Pods fly home to a Docking Port in the Overworld.

## Rackcraft 2.1.0 and Quartermaster 1.1.0 (2026-10-20)

- **The vehicle dealership.** With Superb Warfare installed, buy any vehicle at the Exchange and it parachutes in, charged and loaded.

## Rackcraft 2.0.1 (2026-10-20)

- **Fusion is five times stronger**, with heat, fuel and ignition scaled to match.

## Rackcraft 2.0.0 (2026-10-20)

The first numbered release: the data center (racks, RackCoin, the Exchange, power, cooling, storage and the Assembly Line), the world (abandoned data centers, the Military Base, weapons and getting around), multiplayer companies, and space (rockets, orbit, the Moon and fusion).


## Before 2.0.0: the early builds

Rackcraft had no version numbers for its first two weeks: every build was called 1.0.0. The labels below were given afterwards, by date, to show how the mod grew. They were never separate downloads.

### 0.9 (2026-10-18 to 10-20): orbit, the Moon and fusion
- **Low Orbit as a place:** ride a Crew Capsule up, with zero-g, Mag Boots, a Pressure Suit, sealed rooms and airlocks, radiators, Station Cores, Ground Links, Cargo Pods, Docking Ports, station debris and Whipple Shields.
- **The Moon:** 1/6 gravity on a finite globe, the Lunar Lander, Ilmenite and titanium, Lunar Ice, the Regolith Sifter, the long lunar night, dust, solar storms and micrometeorites, the Apollo site, a crashed lunar data center, and Lunar Claim Beacons.
- **Fusion:** a real ring-shaped Tokamak with Deuterium, ignition, Divertor heat and a fail-safe quench, plus a build guide.
- **After the IPO:** quarterly earnings, board mandates, Display Cases and a museum, and the ending reaching into orbit.
- Fixed: the IPO's Personal Funds count stopping at 2,147,483,647.

### 0.8 (2026-10-17): arms and companies
- **TaCZ and Superb Warfare support:** every gun pack and vehicle on the Exchange, in an Arms tab.
- **New add-ons:** Quartermaster (keeps your guns and vehicles loaded) and the Grid Charger (charges SBW vehicles from your grid).
- **Multiplayer companies:** each team gets its own balance, research and machines.
- The rail cannon, column skids and cable paint.
- Five unused blocks retired; the Photonic Spine Router and Topological Core added.

### 0.7 (2026-10-14): strikes and the ending
- **The ending:** the IPO, the [redacted], the [redacted] and the [redacted].
- Orbital strikes, the tactical warhead and space debris.
- **Exchange tiers and surge pricing.**
- 45 advancements in a Rackcraft tab.
- A reworked campus, and more power and storage tiers.
- The Desalination Plant was removed; the Water Pump takes any water now.

### 0.6 (2026-10-13): polish
- The simulation runs about 4x faster on big bases.
- Proper GeckoLib guns with real damage, hit markers and effects (flame jets, beams, lightning, plasma bolts).
- Client-side Jetpack and Grapple with sounds, smooth Mag-Lev, pylon wires and masts, turret heads, guard skins and Blast Doors.
- Structure placement checks, and Hard difficulty balanced.

### 0.5 (2026-10-09): building, movement and arms
- **Wiring and building:** Trunk Bundles, the Cable Planner, Patch Panels, Pylons, the Power Beacon, the Constructor's Gauntlet and the Terraformer Cannon.
- **Blueprints:** the Blueprint Scanner, retrofits, Overclocking and Compute Pods.
- **Getting around:** the Grapple, the Hydrogen Jetpack, Quantum Teleport Pads and Mag-Lev.
- **Arms and ruins:** energy weapons, EMPs, Sentry Turrets, guards, the Military Base, hostile data centers and bounties.

### 0.4 (2026-10-08): building at scale
- The Saturn V, and megastructure research up to 10x10x10 cubes.
- Solar Arrays, Wind Towers, wear and servicing, belt loaders and storage-fed Drone Docks.
- **Site Planner:** the Survey Stake, Construction and Terraforming Drones, Data Hall and Reactor Cube layouts, price quotes and a ledger.
- Advanced hardware: rack tiers, binned chiplets, new materials and modules, and the Cryostat.
- Storage Links, Hydrogen Tanks, the Auto-Buyer, Tanker Drones and the Procurement Wall.
- Fixed: the big-facility slowdown.

### 0.3 (2026-10-07): research and industry
- **R&D:** research, Compute Leases, frontier runs, the Wafer Fab and the Darknet Terminal.
- **Industry:** utility plants, the Electrolyser, Assembly Line robots and Maintenance Drones.
- **The launch programme:** the first rockets.
- Multiblock ports and casings, and new cubes.

### 0.2 (2026-10-07): cooling and nuclear
- Cooling reworked into coolant loops.
- Reactor arrays and the nuclear fuel cycle, item pipes, the Grid-Scale Battery, the fault finder and rack health lights.
- Fixed: a worldgen crash, solar panels making nothing, and duplication in terminal crafting.

### 0.1 (2026-10-06): the first build
- Server racks, RackCoin mining, the Crypto Exchange, fuels and the Field Manual.
- Abandoned data centers to find, the ASIC miner, the Multimeter and the HUD.
- Storage arrays, tape tiering, a storage terminal, rack-powered autocrafting and wireless access.
- AI contracts, a compute scheduler, freshwater cooling and smog.

---

# Rackcraft: The Modpack

Each Rackcraft release reaches the modpack as an update, so the mod's changes above apply to the pack too. This part lists what changed in the pack itself: mods added, updated or removed, quests, configs and defaults.

## Coming next

- **Rackcraft updates.** Each new Rackcraft release ships as a pack update, with the quest book updated to match.
- **Being considered: a server pack** for hosting a dedicated server, instead of hosting from your own game with Essential.

## 1.1.0 (2026-12-04)

Back up your world first: 3.0 changes launch pads, rockets and the RC-1.

- **Rackcraft 3.0.1** (bringing in 2.9.0 and 3.0.0 too), with Quartermaster 1.5.1, the Grid Charger 1.2.1 and Dev Tools 1.1.1.
- **HD textures (64x)** updated for 3.0.
- **Quest book rebuilt for 3.0:** 21 chapters, 328 quests, including the megaprojects and the RC-1.

## 1.0.2 (2026-11-06)

- **Rackcraft 2.8.0**, with Quartermaster 1.3.0 and the Grid Charger 1.1.0. In the quest book, the RC-1 rail cannon quest is gone while the cannon is shelved until 3.0, and the E-Waste Recycler quest now covers Fried Modules.

## 1.0.1 (2026-11-03)

- **Rackcraft 2.7.1**, with everything from 2.6.0 and 2.7.0: FTB Teams companies, the Grid Interface, Create recipes and Display Links, JEI recipe pages and Jade tooltips, and claimable ruins. A new Grid Interface quest in the Create chapter.
- **Architectury and TaCZ: Refabricated are now the official, unmodified releases.** The pack used to carry modified copies of both. Superb Warfare's screen effects still work: Rackcraft 2.7.1 handles the clash that the modified Architectury was there for.

## 1.0.0 (2026-11-01)

The first release. Fabric 1.20.1 with Rackcraft 2.5.0, Quartermaster and the Grid Charger, Create, TaCZ with 50 gun packs, Superb Warfare, Terralith and Tectonic, a 21-chapter quest book, and Essential and Simple Voice Chat for playing with friends.
