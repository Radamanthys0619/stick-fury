# Sticks Fury

*by Daniel Polanco*

A stickman fighting game that runs in the browser: 8 fighters (viking, pirate, samurai, ninja, wizard, knight, cowboy, robot), each with a light power, a heavy power and a finisher, plus weapons and buildings that explode.

Four arenas: **Blood Moon City**, **Old Japan**, **Wild West** and **Future City**. Pick one after choosing fighters, or hit RANDOM. Each arena has its own music (synthesized live in the browser): a dark synth beat, koto and taiko drums, a twangy western gallop, and synthwave.

**Arena hazards** hit both fighters, always with a warning first (turn them off on the arena screen):
- Blood Moon City: manholes blast columns of fire
- Old Japan: roof tiles fall from the sky (watch for shadows)
- Wild West: a steam train charges down the street. Jump over it!
- Future City: a drone locks a laser on someone and fires

## Arcade mode

Pick **ARCADE**, choose a fighter, and keep that fighter for 5 stages in a row:

1. A random rival on Easy
2. A tougher rival on Normal
3. A strong rival (between Normal and Hard)
4. **Your own SHADOW**: the same fighter and moves, all black with glowing red eyes, faster, on Hard
5. **FINAL BOSS: DANNY, THE FROST KING**, in his own arena, The Frozen Throne. He has 1.5x health and you need 3 round wins.

Each stage is in a different arena, and the rival hits a little harder every stage. You score points for every round you win, plus bonuses for the health you have left and for winning fast. If you lose, you get a 10-second CONTINUE? (3 per run). Beat Danny to become ARCADE CHAMPION. Your best score is saved.

Danny changes element every 12 seconds and every time he loses a quarter of his health: Frost, Fire, Lightning and Earth, each with its own special attacks, and every big attack is warned on the floor first. He's open for a moment after his big attacks. At half health he becomes DANNY ASCENDED, with wings, a halo and a gold arena, and gets his finisher, Sacred Judgment.

**Play it:** https://radamanthys0619.github.io/stick-fury/

Works on phones and tablets (turn the screen sideways), on a keyboard for two players, and with Xbox controllers.

## Play online with a friend

Each player uses their own phone, tablet or computer.

1. One player picks **ONLINE → HOST GAME** and gets a 4-letter code.
2. The other picks **ONLINE → JOIN GAME** and types the code.
3. Both pick a fighter. The host chooses rematch or new fighters at the end.

Online play only works from the link above (not inside the Claude app). The game finds your friend through free public message servers (EMQX, HiveMQ, Mosquitto), then connects the two devices directly. If a direct connection isn't possible (different networks, mobile data), the game messages travel through the message server instead.

## Full screen

On Android phones and on iPad, the game goes full screen on the first tap. On iPhone, tap **Share → Add to Home Screen** and open it from the new icon.

| | Player 1 | Player 2 | Controller |
|---|---|---|---|
| Move / jump / block | A D / W / S | ← → / ↑ / ↓ | Stick, A, LT |
| Attack | F | K | X |
| Grab / throw weapon | G | L | B |
| Light power | R | I | Y |
| Heavy power | T | O | RB |
| Finisher | H | ; | RT |

The whole game is one file, `index.html`, with comments in Spanish.
