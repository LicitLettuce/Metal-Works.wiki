# Overview
The Mage Golem is a new passive mob added by Metal Works. While it is unable to move or attack, the Mage Golem is an invaluable tool to the player, as it will block most hostile mob spawns within a radius of 8-64 blocks, with few exceptions. 

# Summoning and Behavior
The Mage Golem can be summoned by placing 2 [rose gold](https://github.com/LicitLettuce/Metal-Works/wiki/Rose-Gold) blocks on top of one another, then placing a carved pumpkin on top, similar to a snow golem. It will begin blocking spawns the moment it is summoned.

The Mage Golem cannot move on its own, and must be moved by the player or another external force if it is to be relocated. It possesses no natural means of self-defense, and devotes all of its focus to its arcane ritual of spawn prevention. Most hostile mobs will target and attempt to destroy the golem if they detect it, so be sure to have some sort of protection in place before summoning. 

# Spawn Prevention 
The Mage Golem has a default radius of 8 blocks when unpowered. The size of its radius can be increased through the use of enchantment power, as the golem will detect and begin to channel energy to any valid enchantment source within 3 blocks of itself. 

The power levels are as follows: 
* 0-2 sources -- 8 block radius 
* 3-8 sources -- 16 block radius
* 9-17 sources -- 32 block radius 
* 18 sources -- 64 block radius 

This radius is calculated as a sphere around the golem, in a similar way to how a beacon functions. A fully powered golem's sphere will have a diameter of 128 blocks, and a range of 64 blocks in all directions. 

The golem will not prevent existing mobs from entering its radius, but rather, will prevent any new hostile mobs from spawning within its sphere of influence. Passive and some neutral mobs will continue to spawn naturally.

A small handful of mobs cannot be blocked by the golem's power, either for balance or gameplay reasons. The following mobs will still spawn regardless of the golem's presence:
- Wardens
- Hoglins
- Illagers 
- Ender Dragon 
- Phantoms (because we're evil)

On release, a config file will be included to customize the golem's blacklist and whitelist. Just don't blame us if you softlock yourself in the dragon arena. 