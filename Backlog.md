# Grim Gamers TODO

## Mechanics


- [x] Add a 'facing' direction for enemies and rotate sprite accordingly
- [ ] Add an enemy health bar (maybe?)
- [ ] Add an audio library for sfx (might not be necessary)
- [ ] Add the concept of a build phase, where enemies can not spawn.
- [ ] Prevent placing of towers during the 'enemy phase'
- [ ] Handle invalid path in the build phase somehow (big fuck off text?)
- [ ] Add a UI library (nuklear? suit?)
- [ ] Add a UI panel for currencies (scrap + each mutation)
- [ ] Add a UI 'next round' button that can only be activated in build phase, when optimal path exists
- [x] Add other mutators, ~fire~, lightning, cold
- [ ] Implement cold/ice mutation attack function
- [ ] Implement electric mutation attack function
- [ ] Add a splash screen with credits
- [ ] Add crucible (costs scrap) to generate income for a specific mutator (from enemy kills/ or round wins?) 
- [ ] Add mutatator unlockables to player controller (made redundant by the above?)
- [ ] Add mechanics to unlock new base towers (a factory possibly?)
- [ ] Experiment with a circular hitbox/trigger area for camera mouse panning instead of current rectangular system.
- [ ] Add lookup table for specific base/mutation combinations values + update function (possibly stretch/not needed)

- [x] Add a saw
- [x] Allow targeting of enemies
- [x] Add a spudgun
- [x] Allow tower to rotate/aim at an enemy
- [x] Move turret projectile spawning from centre of turret to end of barrel (maths YIKES)
- [x] Allow selection of existing towers
- [x] Add removal/refunding of selected tower
- [x] Add currency and price values for towers/mazing/
- [x] Add yield for fragging enemies
- [x] Prevent selecting a tower to place when the player cant afford it
- [x] Add concept of mutations
- [x] Add a player/inventory object to handle tower slots/currency
- [x] Display transparent current tower image when in 'placing tower' mode
- [x] Add enemy/blob animation
- [x] Add debuffs

## Art

- [x] Create sprite for base saw
- [x] Create sprite for fire saw
- [x] Create sprite for enemy
- [x] Create sprite for cannon (or anything that fits the rapid-fire archetype)
- [ ] Create particle effect for the three elements
- [ ] Create recolours of saw (lightning, cold)
- [ ] Create recolours of cannon
- [ ] Create mazing block sprite
- [ ] Create sprite for goal (a checkered flag?)
- [ ] Create sprite for spawner
- [ ] Simple terrain tile
- [ ] Simple wall/boundary tile
- [ ] Create artwork for crucible (and factory?)

## Audio

- [ ] Create sound for saw
- [ ] Create sound for building a tower
- [ ] Create sound for building a mazing block
- [ ] Create sound for spud gun (or whatever we decide rapid fire thing is)
- [ ] Create sound for mob spawning
- [x] Create sound for mob dieing ($$$ related maybe?)
- [ ] Create sound for deleting/refunding a tower
- [x] Create sound for mob taking damage (per tower? or maybe just generic)
- [ ] Create some backing BEATS
- [ ] Create a sound for starting a new round
- [ ] Create a sound for enemy leaking

## Stretch Goals
- [ ] Allow the user to dictate the wave they receive from the crucible
- [ ] Add poison mutator (effect, lookups, art, audio)
- [ ] Add desk fan tower?
