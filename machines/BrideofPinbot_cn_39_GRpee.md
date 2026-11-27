#### Tech notes

Software settings can be used to lower the percentages of the billion point award as well as the jackpot on the small wheel. A second tactic would be to raise the billion point shot to its highest frequency.

#### Concerns

Bride of Pinbot will be a long playing game in a competitive environment. Whether Bride of Pinbot is a usable competition game is determined by the software settings. If set to factory, players will shoot the left ramp repeatedly in hopes of achieving the billion-point award. The billion point award in this game is random and extremely unbalanced, and therefore very unfair in a competitive setting.

Source: [PAPA/ReplayFX Competition Notes](https://replayfoundation.org/papa/learning-center/director-guide/game-notes/#GameNotes)

#### Custom ROM
Custom ROM's

Extra balls (all modes)
- Light Extra Ball can now light even when extra balls are off (MAX E.B. COUNT = 0)
  or at the limit. This applies to the small wheel, the loop and the Pinbot sources.
- Collecting a lit extra ball while extra balls are off / at the limit does not award
  an extra ball (the lit extra ball is used up, nothing is added).
- Small wheel (tournament off): when extra balls are unavailable, only the Extra Ball
  result is skipped; Light Extra Ball is still allowed.

Tournament mode (adjustment TOURNAMENT PLAY = YES)
- Small wheel: no randomness and the percentage settings are ignored. Each player has
  their own position in a fixed sequence of results:
  Light Jackpot, 1, 4, 5,  Light Jackpot, 1, 4, 5,  Extra Ball, Light Extra Ball
  (wheel results 1, 4 and 5 are the other small wheel awards). The Extra Ball and Light
  Extra Ball results only come up after two trips through the loop. Extra Ball is
  skipped when extra balls are off or at the limit, and Light Jackpot is skipped while the
  jackpot is already lit. Light Extra Ball is never skipped.
- Big wheel: no randomness and the percentage settings are ignored. Each player has
  their own position in a fixed sequence:
  1 MILLION, 10 MILLION, 50 MILLION, special, remaining result 4, LIGHT 1 BILLION (last)
  Wheel results go through the game's own award code, so lamps/flags such as the
  billion-lit flag are set exactly as in stock.
- Each player's wheel positions are reset at the start of every game, both when the game
  starts and again when player 1 starts ball 1.
- Jackpot: kept per player (including growth: in L8 it adds to all four players'
  jackpots) and reset at the start of a game, now starting at 1 MILLION (was 8 million
  in L8). The jackpot still resets to 1 million after it is collected.

With TOURNAMENT PLAY = NO the wheels behave as in L8 (apart from the extra ball
changes above).