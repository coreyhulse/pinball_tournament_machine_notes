#### Concerns - Flipper cannot be held

The game will kill power to the flippers if one is held for more than about 1 minute. There are no known workarounds so it is not well suited for competition where a player may need to hold a ball to wait for a TD to make a ruling.


#### Custom ROM
Custom ROM's

# Mach 2 ROM MOD
**Flipper shutdown removed; locked balls protected during early ball-search rounds**

## Tournament Notes

Ball search remains enabled but takes considerably longer to activate than in the original game.

The first five ball-search rounds are modified to preserve locked balls. Beginning with the sixth round, the normal ball-release/chase-ball behavior may occur.

This MOD also removes the original flipper shutdown behavior associated with repeated ball-search timeouts. Flipper control remains available during ball search.

Players must not deliberately induce ball searches or manipulate ball trapping to obtain an unintended chase-ball release or multiball. Normal player-controlled trapping during ordinary gameplay remains permitted under the applicable tournament rules.

Mach 2 - flipper kill removed, locks protected, ball saver fix

Changes from the stock ROM:
- Removed the third-timeout lockout that killed the flippers until the ball drained.
  Ball search now just keeps retrying.
- Removed the flipper-enable drop just before the ball-search timeout.
- The first 5 ball-search rounds do not pulse any coils and do not clear the lock counts,
  so locked balls stay locked. From the 6th round on, ball search behaves as in the stock ROM.
- Ball-search timeout raised from 16 s to 60 s (76 s at the start of a ball).
  
