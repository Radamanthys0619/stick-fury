# Sticks Fury

*by Daniel Polanco*

A stickman fighting game that runs in the browser: 8 fighters (viking, pirate, samurai, ninja, wizard, knight, cowboy, robot), each with a light power, a heavy power and a finisher, plus weapons and buildings that explode.

Four arenas: **Blood Moon City**, **Old Japan**, **Wild West** and **Future City**. Pick one after choosing fighters, or hit RANDOM. Each arena has its own music (synthesized live in the browser): a dark synth beat, koto and taiko drums, a twangy western gallop, and synthwave.

**Arena hazards** hit both fighters, always with a warning first (turn them off on the arena screen):
- Blood Moon City: manholes blast columns of fire
- Old Japan: roof tiles fall from the sky (watch for shadows)
- Wild West: a steam train charges down the street. Jump over it!
- Future City: a drone locks a laser on someone and fires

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
