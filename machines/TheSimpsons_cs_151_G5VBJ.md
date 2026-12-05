#### Software Setup

- #7 Game Rules: EXHAR

#### Standard Adjustments

- #6 Limit Extra Balls: 0
- #12 YES to see other adjustments
- #13 Expand Adjustments: YES
- #17 Buy-in Allowed: NO
- #37 Coils Pulse: Hard (if necessary)
- #41 Game Restart: NO
- #47 Rerace Criteria: EXHARD

#### Posted Notes

- Extra Hard Settings
- Play as Single Player Game

#### Custom ROM
Custom ROM's

NEW ADJUSTMENT: TOURNAMENT MODE  (YES/NO, default YES)
  In the basic adjustment list it sits right after EXPAND ADJUSTS (#13), as
  item 50; FACTORY RESTORE is now item 51. Stored at NVRAM $1E70.
  Tournament mode = YES:
   - MILLIONS letters are per player. They carry from ball to ball for each
     player and reset at the start of every game. (With MILLION STYLE at its
     default of 3, letters are normally shared between players and carried
     into the next game. Tournament mode turns that off. If MILLION STYLE is
     set to 1, letters still reset every ball.)
   - MYSTERY always awards 500,000 points. Extra Ball, Catch Up, Double Score,
     5X and Bonus Hold are never given.
  Tournament mode = NO: the A2.7 rules are unchanged.

JACKPOT
  The A2.7 jackpot is already per player: it is a 3-ball multiball value
  (1M-4M) that is zeroed when multiball ends. A02-9C also clears the jackpot
  lit state and value at the start of every game, in both modes, so a game that
  ends mid-multiball (for example on a tilt) can't leave anything behind.

DEFAULTS (applied by FACTORY RESTORE)
  FREE PLAY       YES   (was NO)
  WARNING TILT    2     (was 1; the value is the number of warnings before tilt)
  TOURNAMENT MODE YES   (new)

Source: [WA Pinball Machine Notes](http://wapinball.net/setups/) and others
