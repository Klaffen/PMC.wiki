### Bugs
- The trail showing where your character will walk persists after character has started to move
- Unit builder crashes the client. 
- Options doesn't save 
- Changing resolution doesn't work and crashes the game (Tested on Linux)

### Improvements
~~- Unit builder needs default values for when there is no unit data~~ **DONE**
- Unit point validation before round starts to prevent cheating
- Send squad data to host - host validates all squads, gives all units an ID and sends them back to the players

### Proposed changes (By Kent)
- Remove weapon swapping
- Remove the turn based part
- Add AI opponents

## Weapons changes
- Only 1 weapon per unit (+ grenade) - Limited amount of grenades? Powerup only? POWERUPS?
- Weapons needs collision detection with terrain.
- Grenade needs a visual effect.

