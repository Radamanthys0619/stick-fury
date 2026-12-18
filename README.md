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

## What's new in this version

- **Danny is now a playable fighter.** Beat him in Arcade and he unlocks forever (saved on your device): he appears as a 9th fighter on the select screen in every offline mode. He keeps his ice sword combos, his Light button fires the special attack of his current element, his Heavy button is Glacier Cleave, his element keeps rotating, and at half health he still transforms into Danny Ascended. His finisher needs Phase 2, just like the boss version. As a playable fighter he has normal health (110; only the Arcade boss has 1.5x), his Light recharges in 4 seconds and his Heavy in 9.
- **Arcade intro cinematic.** The first time you enter Arcade each session, a short in-engine cinematic plays (the city, the four warriors, your shadow, and Danny cycling through his elements). It weighs 0 KB, you can skip it with Enter/Esc or a tap, and you can rewatch it with **WATCH INTRO** on the Arcade select screen.
- **Arcade ladder map.** The NEXT FIGHT card now shows the 5-stage ladder on the left: cleared stages in gold, your current stage pulsing, and the boss node marked **B**.
- **Movement upgrade.** Press jump again in the air to **double jump**, hold down in the air to **fall fast**, hold down + forward to **crouch-walk** (the low pose really ducks under high hits), and **double-tap left or right to dash**. Blocking is still just holding down, and every jump press is a full jump. Walking backwards is faster than before.
- **Ranking.** New **RANKING** option in the main menu. When a run ends with a top-10 score you enter your 3 initials, arcade style. The local top 10 (this device) is saved automatically.
- **Graphics pass.** Softer dynamic shadows that shrink and fade as fighters jump, and a pulsing golden aura (with rising sparks) around any fighter whose FINISHER is ready. The title logo now breathes with a soft glow.
- **Graphics pass 2.** Ghost afterimages trail behind dashes, power dashes, double jumps and fast falls. Fighters now squash and stretch subtly as they jump, fall and crouch. Heavy hits (9+ damage) burst with an impact ring and speed-line sparks, and a fast-fall landing kicks up an impact ring too. On the select screen, the chosen fighter's frame glows and pulses, and a light shine sweeps across the cards.

### Turning on the WORLD ranking (optional, free)

The ranking screen has a second column, **WORLD · TOP 10**, which stays off until you connect a free database:

1. Create a free project at [supabase.com](https://supabase.com).
2. In the SQL Editor, run:
   ```sql
   create table arcade_scores (
     id bigint generated always as identity primary key,
     name text not null check (name ~ '^[A-Z0-9!?]{3}$'),
     score int not null check (score between 1 and 200000),
     fighter text check (char_length(fighter) <= 12),
     created_at timestamptz default now());
   alter table arcade_scores enable row level security;
   create policy "anyone can read" on arcade_scores for select using (true);
   create policy "anyone can add" on arcade_scores for insert with check (true);
   ```
3. In `index.html`, find `RANK_CFG` (search for it) and paste your project URL and the **anon** public key:
   ```js
   const RANK_CFG = { url: 'https://YOURPROJECT.supabase.co', key: 'YOUR-ANON-KEY' };
   ```
4. Republish. Scores now upload after each run and the world top 10 loads on the ranking screen. If anything fails, the local ranking keeps working on its own.

The checks in the SQL only accept 3-letter names and realistic scores. Anyone who reads the page can still send a made-up score within those limits, so treat the world ranking as just for fun.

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
| Crouch-walk | S + forward | ↓ + forward | LT + forward |
| Dash | double-tap A or D | double-tap ← or → | double-tap stick |
| Attack | F | K | X |
| Grab / throw weapon | G | L | B |
| Light power | R | I | Y |
| Heavy power | T | O | RB |
| Finisher | H | ; | RT |

The whole game is one file, `index.html`, with comments in Spanish.
