# Pending 1.19.4 Update Benchmarks, this page may drastically change.
## [ViewDistanceTweaks](https://www.spigotmc.org/resources/view-distance-tweaks-1-14-1-19.75164/)
**Adjusts the server's simulation & view distance based on MSPT** 

Configuration on Avience: (world : minSimulationDistance -> maxSimulationDistance | minViewDistance -> maxViewDistance)
* world : 4 -> 10 | 8 -> 24
* world_nether : 4 -> 6 | 4 -> 16
* world_the_end : 4 -> 6 | 4 -> 16
## [NoSpecSpeeding](https://www.spigotmc.org/resources/minimalist-no-spectator-speeding-after-chunk-gen.75285/)
**Limits the speed of players in spectator mode if they are generating chunks**

No configuration available
## [FarmControl](https://www.spigotmc.org/resources/farmcontrol-1-15-1-19.86923/)
**Nerfs "farms" & mobs in general**

Configuration on Avience: (excludes tamed mobs, named mobs, breeding mobs, leashed mobs, and pillager patrol leaders)

FORMAT: **profile** | mob types : count needed, within radius of #, actions (1, 2, etc.)

Proactive: (Always being ran)
* **soft-nerf-animal-farms** | animals : 15, 5, remove-random-movement & disable-collisions
* **soft-nerf-mob-farms** | monsters : 15, 5, remove-random-movement
* **nerf-all** | fish, ambient, tameable : 15, 5, remove-random-movement

Reactive: (Runs when server is struggling)
* **hard-nerf-animal-farms** | animals : 15, 5, remove-awareness & disable-collisions
* **hard-nerf-mob-farms** | monsters : 15, 5, remove-awareness
## [StackMob](https://www.spigotmc.org/resources/stackmob-enhance-your-servers-performance-without-the-sacrifice.29999/)
**Stacks mobs together to reduce entity performance impact**

Configuration on Avience:
* **Blacklist** (Mobs not stacked) : Villagers, Pigs, Chickens, Raiders, Bosses, Mules, Donkeys, Horses, Shulkers, Wolves, Cats, Parrots, Foxes, Bees,  Goats, Pandas, Turtles, Magma Cubes, Slimes, Guardians, Drowneds, Endermen, Snowmen, Allays, Piglins & Frogs
* **Blacklist** (Reasons not stacked) : Shoulder Entity, Picked up an item
* **Saves mob traits when stacked**
* **Max stack size** : 1000
* **Merge range** : 10x10x10
* **Stack killing method** : Kills entire stack as one mob, drops loot as if it is 1000 mobs
* **Special Note** : Some mobs have lower limits on stacking but otherwise they work the same as above