# Port Stacker Deluxe (repo: port-stacker): project notes

What Chris asked for and what was decided. Newest at the bottom of each section. Add to it as we go.
Started 2026-11-06 as a quick concept ("Stack Style"); moved to this repo with a fresh history on 2026-11-11 once it turned into the real game.

## What the game is
- Buck, a dock worker, loads shipping containers onto a ship at a busy port, with a lot of modern movement and scoring on top of a simple
  arcade loop. Must play well on a tiny screen and in 4K, 4:3 and every modern shape, and on Chris's Retroid Pocket 2S and Pocket 6.
- Repo christopherlunardi/port-stacker is public so the launcher can download builds without a login.

## How it's played
- Core: walk across all four panels of a container and it drops a catwalk, knocking down the container below; at the bottom it loads
  into a bay on the ship. All bays full = the ship sails off, stage clear. Enemies standing on a dropped container ride it down (each rider
  = one extra catwalk, big bonus); enemies under it get squashed. The air horn stuns. - Modern movement: ladders and catwalk edges snap you on from 5px away; the last direction pressed wins at crossings (the other is tried
  when blocked); B dashes; the horn aims the way you face; score combos and chains; 1UP every 20000.
- Buttons: A horn, B dash, Start pause menu, Select (free for now). Keys: arrows/WASD, Z/Space/J, X/Shift/K, Enter/Esc/P, Tab.

## Screens (2026-11-06)
- The field is fixed at 320x240 game pixels, drawn at the biggest whole-number scale that fits: Retroid 2S 640x480 = 2x exactly,
  Pocket 6 1080p = 4x (480x270 with side panels), 4K = 9x, phones 3-4x. Extra room becomes side panels (score, stage, horns, lives).
- Phone layout copies Hereafter Man's console: screen on top, d-pad and A/B below (beside it in landscape), Select/Start pills.
  A controller (padmode) or the app (inapp) hides the buttons and the screen fills the window in any shape.
- Dev panel can preview other screens (Retroid 2S, Pocket 6, 4K, tall phone, iPad, ultrawide).

## Dev mode (2026-11-06, same ways in as Hereafter Man)
- On automatically for the artifact's owner (claude.ai user check), opened from a file, or inside the launcher (it loads the game from a file).
- Secret combo anywhere: DOWN DOWN UP UP RIGHT LEFT RIGHT LEFT B A. Or the dev code (same code as Hereafter Man): hold the title bar
  about a second or tap it five times. Remembered on that device.
- DEV button in the title bar or ` opens the panel (stages, cheats, screen previews). The pause menu also gets DEV: lines, so it all
  works with buttons on the Retroid.

## Retroid launcher (2026-11-06)
- Android's WebView doesn't hand controllers to pages (learned on Hereafter Man), so the app reads the buttons and calls ssKey().
  A/Y = A, B/X/L/R = B, Start/Back = Start, Select = Select, d-pad and left stick = directions. Unknown buttons show a toast so we learn them.
- On launch it checks dist/version.json on GitHub (API first, raw.githubusercontent second), downloads dist/stack-style.html if the build
  is newer (checked against its sha256), and plays the newest build it has; offline it plays what it has. The game also ships inside the
  app for a fresh install. Coming back to the app checks again; a new build shows a banner, and the pause menu gets LOAD NEW BUILD
  (or CHECK FOR UPDATE), plus EXIT GAME.
- Install once: https://github.com/christopherlunardi/port-stacker/releases/download/launcher/PortStacker.apk (open on the Retroid, allow
  installs from the browser). Then add it to Daijisho like any Android app. Reinstall only when android/ changes.
- Signed with android/stackstyle-sideload.jks so new launcher builds install over old ones. The app id stays com.ghostjail.stackstyle
  (changing it would make a second, separate app on the handhelds).
- Version codes are the Actions run number + 100 (the old repo's launcher had reached 13), so builds from this repo install over it.

## PC folder
- C:\Users\Chris\Desktop\Claude\Gameslop\Stack-Style mirrors the repo. Write changed files back when the computer is connected.
- Hereafter Man backup zips (repo as of its Oct 30 commit) are in Gameslop\Hereafter Man\backups (2026-11-06).

## Links
- Phone link (artifact): https://claude.ai/artifact/LeptoCL8SHYE71QHPVt2kG
- Retroid web app (installed from Chrome, GitHub Pages): https://christopherlunardi.github.io/port-stacker/
- Workshop: https://claude.ai/artifact/SSrsFgjxpFWsgw7cxDZZAC
- Play data: https://idlelooping.com/api/stacker/ (idleloopingwebsite repo, api/stacker.js) into the Neon project lexicon-plays, table stacker_events
- Launcher APK: https://github.com/christopherlunardi/port-stacker/releases/download/launcher/PortStacker.apk

## The dock theme (2026-11-06)
- A dock worker loads shipping containers onto a ship. Containers are 8 tiles wide (64x14); walk across all of them and it drops a
  catwalk. Bays on the ship take 4 each. The ship sails off when every bay is full (stage clear) and the next one pulls in.
- Look: riso print, inks pink / blue / yellow on paper. Art is painted onto three ink plates at game pixels; a WebGL shader prints them
  at screen resolution (rotated halftone screens, slight misregistration, dropouts, paper grain). Flat colours if WebGL is missing.
  Chris's reference: a ChatGPT concept poster ("Port Stacker Deluxe") with this look.

## Drawn art (2026-11-06)
- Chris moved from pixel art to flat cartoon art in the riso look, from ChatGPT (his concept image is the target vibe). Hero: Buck.
  Enemy: Inspector Pratt. Containers have 4 panels (walk across all four). Backdrop: ChatGPT harbor painting, printed faded (his pick B)
  with drifting mist. Buck and Pratt have 4-frame walk cycles from ChatGPT; Buck's sheet repeats the near leg forward (redo frame 3 if
  it bugs him). An early hero and dock boss looked too much like a famous existing character and were dropped: every design is our own.

## Second enemy (2026-11-07)
- Crab: a catwalk guard, not a chaser. Never climbs; patrols; when Buck is on its catwalk within ~150px it winds up (shakes, "!") for
  about half a second, charges at ~3x speed until it passes him or hits the end, then rests. Spawns at any catwalk end. Stage 1 roster:
  pratt, crab, pratt. Chris likes it as a unique challenge.
- The horn blasts the way Buck faces on a catwalk; up/down only on a ladder (a resting thumb on the phone d-pad aimed it down).
- Base speeds: Buck 1px/2 frames, walkers 1px/4 frames; doors in turn, first ~1.8s, then every 80 frames.

## Campaign shape (agreed 2026-11-07)
- Every stage is its own puzzle and gets harder. Plan: a campaign of hand-built stages (start with 4 worlds x 4 stages); each stage
  introduces one new idea and tests it (e.g. first crab, gaps in catwalks, ladders that appear once a column is full, a container that
  must drop twice, a crane hook, lights-out sections); each world's last stage mixes its ideas. Difficulty comes mainly from the puzzle
  (more containers per bay, fewer ladders, enemies placed to cut routes), with speed creeping up a little per world.
- After the campaign: an endless arcade-style mode that loops and keeps speeding up, for high scores.
- Stage 1 = HARBOR PIER (for now). Stage 2: to decide with Chris.

## Scoring and the leaderboard (2026-11-07)
- It's all about score. Game over with a top-10 score -> enter 3 initials (up/down letter, left/right move, A ok), arcade style; the
  board (on this device) shows initials, score and stage reached; the title and the board take turns.
- Balance (pay for difficulty and risk): one rider 300 (easy); 2/3/4 riders 1500/6000/20000 (luring a group is the jackpot); squash 800,
  doubling for each more under the same drop. Container drop 50 per floor, bay full 1000, stage clear 1000+, combos multiply.

## Stage 2: BROKEN DECK (2026-11-07)
- Our own layout. New idea: gaps. Row 7 is broken at columns 12-15, row 11 at 24-27, so you can't walk across; ladders at columns 13
  and 26 pass straight through a gap without stopping. Plan which ladder reaches the far half of a container. Crabs spawn on the short
  pieces. Roster: pratt, crab, pratt, crab. The stage card shows a tip ("MIND THE GAPS").

## Retroid app and phone fixes (2026-11-07)
- The app knows which Retroid it's on (title shows device, Hz, WebView version and GPU precision), fills the whole screen (cutout
  area too), asks for the fastest refresh rate, and shows page errors on screen (a photo tells us what broke).
- Chris saw the app "bizarre, not centred / not on" on device; couldn't reproduce in a browser. Suspects: low-precision GPU (print
  shader now mods coordinates when there's no highp) or the WebView. Waiting on a photo of the title screen's top line.
- The app updates itself: launcher.json on the release holds the newest versionCode; when newer, a banner + UPDATE APP in the pause
  menu download PortStacker.apk and open Android's installer (one tap; first time Android asks to allow installs from the app).
- iPhone sound on silent: navigator.audioSession 'playback' plus a silent looping audio element.

## Play log (2026-11-07)
- 14-telemetry.js logs session (device, build, screen, GPU), stage clears (stage, score, seconds, deaths), deaths (by which enemy),
  game overs (score, stage, run length) and errors. On the claude.ai link they go to the artifact's database, collection `telemetry`
  (only the owner can read; read it with ArtifactData list). In the Retroid app they stay on the device (localStorage 'telemetry', last 200).
- Use it to tune difficulty: where people die, how long stages take, which devices error.

## Pinch the crab (2026-11-07)
- ChatGPT art (art/crab: scuttle1, scuttle2, wind, charge, dizzy; inkpack set 'crab', 17 field px tall). Scuttle = scuttle1 mirrored
  back and forth every 6px walked (Chris: the two scuttle frames were too alike). Wind-up shakes with a "!", charge leans into it.
- Retroid play log: app posts batches to issue #1 "Play log" once the repo secret PLAYLOG_TOKEN exists (Chris to create a fine-grained
  token: port-stacker only, Issues read/write) and the app is rebuilt. Read: gh api repos/christopherlunardi/port-stacker/issues/1/comments.

## Chains, sounds, water, ship (2026-11-07)
- Chains: a container knocked down by the one above is a chain link: 100, 200, 400... (doubling), CHAIN X2/X3 popups that grow, a note
  a whole step higher each link. The combo multiplier text grows and pulses, with a rising note when it goes up.
- Sounds: catwalk landing thud vs ship landing boom+clang, slide whistle when riders go down, crunch+splat squash, dings on points.
- Water: the painting's water is covered by clean full-strength water (lighter than hull blue) with slow moving marks; fade and mist
  stop well above it; the front water is the original cartoony strip. The ship bobs with its cargo.
- Ship options from Fable in game/workshop/r2 (A harbor classic, B tug and barge, C modern liner); Chris to pick.

## Workshop, music options, INFO (2026-11-07)
- Workshop page for this game (Chris: "when I say I want options for something they go in there and I can see them different ways or
  hear stuff"): https://claude.ai/artifact/SSrsFgjxpFWsgw7cxDZZAC. Picks and notes come back in its db (collection feedback).
- Harbor Classic ship is in (Chris's pick). Dockside Rag is in and he likes it; round music-r1 offers three more original rags
  (Gangplank Strut, Hook & Ladder Hop on calliope, Low Tide Tango with a habanera bass). Classic platformer ragtime-ish tunes are the mood
  reference only; every melody is our own.
- Logo: ChatGPT's logos came out glossy mobile-game. Round logo-r1: six style directions set in OFL fonts in our inks (ragtime sheet
  music, cargo stencil, wood-type notice, sign-painter, stacked containers, customs stamp).
- No build or device info over the game any more: pause menu > INFO shows build, song, device, app, GPU, window, scale.
- Asked for: animate the background crane (hook dropping and rising, the arm moving). Plan: cover the painted hook/cables with sky and
  draw them in code; the boom extending needs the boom cut out of the painting (or redrawn).

## Moving backdrop and the new intro (2026-11-07, build 34)
- art/tools/bgsplit.py cuts the harbor painting into layers: flat sky, two clouds (drift left, wrapping), the painting with the sky
  see-through (bg.fore), and the big crane's hook on code-drawn cables. In play the hook works a 25 s cycle: down to the stacks, lifts a
  container, holds it high, sets it back, comes up empty. 10c-harbor.js. The arm moving/telescoping isn't done yet.
- Title intro (TI timeline in 09-game, drawn by drawTitle): Buck walks in, Pratt stomps in under the backdrop crane's hook, Buck horns
  him dizzy, the hook lowers the orange container over him and lets go (SQUASH 800), Pinch charges and bonks into it; a 2 s riser,
  the logo's shadow grows, the logo slams down (shake) and the music starts on the hit, louder for a moment. Sounds for every beat.
  The backdrop prints at 0.85 on the title (0.5 in play). Later loops of the title keep the logo up and skip the riser.
- Phone: a PRESS ANY BUTTON screen first (browsers won't play sound before a tap). The Retroid app skips it (it may play sound at once).
- Music feedback: round 1 felt random; round 2 too jazzy and complex. Target: ragtime with a clever, hummable hook, like a classic
  platformer overworld theme: simple I-IV-V, chromatic pickups, bouncing octave bass.

## Stage fanfare, music stops and starts (2026-11-07, build 35)
- Press Start: the ship sails in under the stage card with a 3-second ragtime fanfare (JINGLE in 02c-music.js: chromatic run up,
  C6 A7 D7 G7, a final stab), and the gameplay tune starts when you can move (skipping the song's own intro).
- The music stops for a death and a stage clear and starts again with play. Quit to title or a game over: the title's intro plays again
  from silence (riser, slam, then the music). No HI score on the title (it sat over the intro).
- Music round 3 on the Workshop: Crate Hop (8-bit band: pulse lead, triangle octave bass, noise drums), the same on ragtime piano, and
  Bollard Cakewalk (2/4 rag with the cakewalk rhythm).
- (build 36) After the fanfare: READY? for a beat, then GO! and the music starts as you get control (INTRO_LEN 236). Restart stage
  from pause plays the fanfare again. Music round 4: Dockside Rag dressed up (Chris: it's easily the best; add flourishes at important
  parts, like a rag): grace notes (D#6^E6), right-hand octaves (F6+), runs, stop-time, intro vamp, octave-up repeats (vary).
- (build 37) Fanfare options on the Workshop (topic fanfare); JINGLE is data now (horn, hits, lead); the intro's length fits the fanfare plus a 50-frame READY. Render one: game/tools/render_fanfare.py OUT.mp3 FANFARE.js [SONG.js].
- (build 38) Fanfare: Chris picked Ship's horn. The Workshop recorders mute the game's own sound effects (the title intro's SFX had leaked into the song recordings).
- (build 39) Title logo: ChatGPT's rope lettering (art/logo/main.png from art/incoming/logo-rope.png, green keyed out; inkpack set 'logo', 104 field px tall), Chris's pick. It drops in on the slam.
- (build 40) The game's song is Dockside Rag dressed up, with a trio (Chris's pick, music round 4 D). The plain version is kept as DOCKSIDE_PLAIN in 02c-music.js.
- (build 41) Title menu: START GAME / HIGH SCORES (up/down, A or Start); the board no longer cuts in by itself, and goes back on a press. A press during the intro skips to the logo landing.
- (build 42) Title loop (Chris): after the first intro, Buck stays; the crane hooks the container back up while Pinch wakes and scuttles
  off (200 frames), then it replays from Pratt stomping in through Pinch's bonk, and round again (titlePhase in 09-game). Between
  rounds the container hangs high, behind the logo (TI.hang). No shadow before the logo drop. A button press during the stage
  fanfare no longer starts the music (audioUnlock only starts it on the title after the intro, in play or pause).
- Logo idle options on the Workshop (still / float / hop to the beat / swing / wave; LOGO_IDLE in 10-render). The Workshop now shows
  .mp4 clips for moving options (GIFs of the riso print are 5 MB; a clip is under 1 MB).
- (build 43) Death animation options (DEATH_STYLE: wobble / fall / spinfall / flat / ko; drawDeath draws over everything). game/tools/capture_clip.py records clips at true speed (frame-stepped).
- (build 44) Chris's picks: the logo swings from its top while idle; Buck's death is the hop-and-fall off the bottom of the screen.
- (build 45) The stage fanfare can't be skipped any more (Chris).
- (build 46) Buck's hurt pose (ChatGPT, art/buckhurt: hurt + hat cut apart, inkpack set buckhurt at 0.035 field px per image px): he hops up arms-high, the hat pops off and tumbles away, he drops off the bottom.
- (build 47) The hurt pose was drawn smaller than Buck: rescaled (buckhurt 0.0505, hat in its own set buckhat at 0.04) so belt, head and hat match buck.stand.
- (build 48) Title menu arrow is drawn (phones swapped the ▶ character for an emoji-style one), placed by the label's measured width. The logo's swing eases in from rest after it lands. The phone splash is just a small pink PRESS ANY BUTTON.
- (build 49) Every symbol is drawn (glyphTri, glyphStar in 10-render): pause and title arrows, initials arrows, dizzy stars. Typed ▶ ★ ▲ ▼ showed as emoji on phones. Rule: never draw symbols with text().
- Menus/cards/board style options on the Workshop (topic ui): manifest, rope and ribbon, enamel sign, ragtime playbill. 10d-ui.js holds the pieces (addFont with base64 OFL woff2, textF, ropeRect, ribbon, bolt, stamp, leader, lifeRing). Options build from game/workshop/ui-r1/*.src.js with build.py (inlines the fonts) and shoot.py.
- (build 51) Menus, stage card, high scores, initials and INFO in the rope-and-ribbon style (Chris's pick; 10e-menus.js, Bungee font inline). Future screens should use ropePanel + ribbon + Bungee to match.
- (build 52) The stage card is hauled back up off the top before READY (card(a, b, {t, end})). READY? and GO! in Bungee.
- (build 53) Stage card exit (Chris): the ropes snap (twang), the cut ends whip up, the sign tips and drops off the bottom with a thud, then READY. CARD_SNAP/CARD_THUD in 10e-menus.js; SFX.snap, SFX.thud.
- (build 54) Retroid 2S crash starting a game: its WebView has no canvas roundRect (the rope frames used it). Polyfill in 00-setup.js; game/tools/oldwebview.py now checks every release with newer canvas features removed.
- (build 55) Rider audit: the counting was right; the popup 'RIDER 600 X2' showed the combo multiplier, which read as two riders. Popups now show
  the points with COMBO X2 on a small line underneath. Enemies used to travel exactly on top of each other (3% of a chase); now they keep
  a 6px gap (close pairs are still catchable, Chris likes chaining them) and a follower tends to take another way at a junction.
- Stage 3: CONVEYOR LINE. Rows 7 and 11 are conveyor belts running opposite ways (BELT_SPEED 0.38 px/frame); with the belt is fast,
  against is a crawl, for enemies too. Cross containers in the belt's direction. Roster pratt, pratt, crab, pratt; tip RIDE THE BELTS.
- (build 56) The title draws the same moving far water as play (the painting's still wave marks showed above the dock).
- (build 57) The crane hook's block lost its painted bar (art/bgparts/hook.png repainted; original in art/incoming/hook-painted.png) and is drawn as a pulley with an X that turns with the cable: one way lowering, the other rising.
- (build 58) Score bar placement (Chris: bigger, nicer scores; tall characters were cut off; and the field shouldn't get taller, the game is
  already tall for wide screens). Tried a 256-tall field (works, but more empty sides on 16:9) and dropped it. Now hudMode(): wide screens
  get rope columns beside the field (score and high left; stage, lives, horn right), tall screens get the bar above the field, exact 4:3
  (Retroid 2S) gets a 22px bar at the top of the field drawn behind everything so characters stand in front of it. Bungee lettering.
  COMBO readout under the bar. The crane hook's X is centred on the block (762, top + 37 in painting px). fasttest's bot reads FY.
- (build 59) Chris: the adaptive score bar looked worse than before and worries him about aspect ratios. Reverted the score bar to build 57's (10-render.js); kept the centred hook X. Next: a proper screen-layout review on the Workshop, every layout shown on every device, before changing the game again.

## Build 60 (2026-11-07): zoomed out, doors, crab entrances, 16:9 sideways
- Field is now 384x288 (Chris picked B in Workshop layout round 1): still 4:3, catwalks at rows 4/9/14/19 (40px apart), deck row 30,
  48 columns, a 22px Bungee score bar. Same art at the same size in game pixels, so it shows ~17% smaller. The prototype builder is
  game/workshop/layout-r1/make_zoom.py (kept for the record).
- Doors (07-enemies.js SPAWN_WARN/doorRect/pickSpawn/updateDoors, 10-render.js drawDoors): roll-up doors stand on the top catwalk.
  Each enemy's spawn spot is picked 3 s ahead; the door's 3 lamps light one by one (rising blips), flash pink with the shutter shaking,
  then it rolls up, Pratt steps out, it rolls down. Crabs: two claws poke up over a catwalk's front edge and snap (clacks, faster as it
  nears), then the crab hauls itself up (clipped above the walkway) and hops on; never near a door or another spawn.
- Phone sideways: the screen is 16:9 like the Pocket 6 (Chris wants to work on the 16:9 version); controls a bit smaller there.
  The right side panel still has the old stats card, which repeats the score bar.
## Build 61 (2026-11-07): after the zoom-out, nothing off-centre
- Screens laid out for the old 320x240 field (the title scene, logo and menu; stage/game-over cards; pause menu; info; high scores; initials)
  draw in their old coordinates scaled by TK = PH/240 (oldField() in 10e-menus.js; a `{ const PW = 320, PH = 240 ... }` block in drawTitle),
  so they look exactly as before. Build 60 had the title actors bunched left and the high-score ribbon off its card.
- The title and boards fill the whole screen on 16:9 (no pink side panels); title actors enter and leave from just off the visible edges.
- Clouds go behind the crane: drawCloudsBehind cuts them out where the painting is solid (the faded painting let them show through).
- bgsplit.py cuts all sky joined to the open sky (the strip between the buildings left a paler band low in the sky).
- `python3 -I game/tools/screens.py PAGE OUT [WxH...]`: every screen and title moment frozen, with a contact sheet per size. Run it after
  any layout change.
## Build 62 (2026-11-07): the hook hangs mid-screen
- harborBox slides the painting (and zooms it a little on wide screens) so the big crane's hook hangs in the middle of the field; the title's
  container drop, Pratt and the logo are all on the centre line now. drawLogo takes its centre (the title passes the old field's 160).
- Build 61 re-ran bgsplit.py, which re-cut the hook from the painting and brought its painted line back; the clean hook is restored and
  bgsplit no longer cuts the hook. screens.py draws a red centre line on every shot.
- (build 63) Buck's side-on idle (ChatGPT, art/buckside/idle.png from art/incoming/buck-side-idle.png; inkpack set buckside, 30 field px): when he stops he stands facing the way he last walked, so you can see where the horn will blow (Chris 2026-11-07). The front-facing stand stays on the title.
- (build 64) Game-over card redone (overCard in 10e-menus.js): FINAL SCORE counting up big, REACHED STAGE x-y and the stage's name, a row of the stages (cleared = filled container, caught = pulsing with a pointer), a NEW BEST! / ON THE BOARD! stamp. The score bar now draws after the cards so their ropes go up behind it (Chris 2026-11-07).
## Build 65 (2026-11-07): World 2, NIGHT SHIFT
- Stages count three to a world: 1-1 1-2 1-3, then 2-1 (stageLabel/stageIndex in 04-levels.js). A stage with `night: true` uses the night
  harbor; NIGHT() is false on the title, boards and splash.
- 2-1 PIER 9 (tip NIGHT SHIFT): row 9 broken right of the middle column, row 14 broken left of it, the right half of row 14 a belt running
  right; enemies pratt, crab, pratt, crab.
- Night art: ChatGPT's night harbor (art/incoming/bg-night-r1.png) lines up with the day painting, so the crane/hook/framing code is shared.
  art/tools/nightsplit.py cuts art/night/fore.png (sky see-through, hook cut; the game draws the clean day hook) and pre-blurs the glows
  (art/nightglow/windows.png, neon.png, already in ink amounts: inkpack RAW set).
- Lights are marked as lights, like Hereafter Man's haze (Chris): only what gives off light glows: town windows and the PIER 9 neon (glow
  images), the five quay lamps (hum, dip now and then), the four red beacons (slow blink, out of step), the door lamps and the ship's lit
  windows (glowAt). The neon stutters off now and then. 10f-night.js: stars that twinkle, a moon in the gap between the top row's
  containers, dark water with swaying lamp and neon reflections. The night is printed at 0.86 (day 0.5); the mist is a thin fog.
- (build 66, 2026-11-08) Mist is long thin fog streaks (one wrapped fog strip, drawn as 4 drifting bands), not round blobs (Chris). Each moving cloud has its own band of sky so they never cross, and the small painted cloud over the warehouses is cut out of bg/fore (clouds slid behind it).
- (build 67, 2026-11-08) The Captain replaces Pinch (ChatGPT sheet art/incoming/crab-captain-r1.png, cut per box into art/crab; Pinch kept in art/crab-pinch-old): 7 poses all facing right: scuttle1/2 (a real walk now), wind, charge, dizzy, squash (shown flat for a moment when a container lands on him), climb (his entrance). New ink red (pink + yellow) in cutout/inkpack palettes. 19 field px tall with his cap.
- (build 68) The Captain's second walk frame was drawn smaller by ChatGPT, so he swelled and shrank each step: inkpack FILE_SCALE matches it to the first.
- (build 69, 2026-11-08) Night fixed (Chris: everything as bright as day, so the lights didn't stand out; PIER 9 unreadable): everything
  that isn't a light is pulled toward the sky's navy (nightDim: backdrop 0.58, then the stage, ship and characters 0.3), and the lights are
  laid back on top crisp: art/nightlights/lit.png (nightsplit.py: lit windows, bulbs, lamp cones, neon tubes, beacons) at full strength,
  then softer glows (windows 0.45, neon 0.55, lamps 0.32). Stage lights (door lamps, ship windows) go through nightGlow, drawn after the
  stage dimming. Stars are redrawn after the dimming.
- (build 70, 2026-11-08) Chris: the stage and characters aren't dimmed at night (NIGHT_DIM_FIELD 0), the backdrop dimmed less (0.42), the lights back at full strength (windows 0.85, neon 0.95, lamps as before); lit container lamps glow at night (nightGlow).
- (build 71, 2026-11-08) Game-over card stays until A/START (no 5 s timeout), with a blinking PRESS A TO CONTINUE / TO SIGN YOUR NAME. Outlined text (text/textF -> textOutline) keeps letter holes open: outline capped at 0.8 + size*0.055, plus a solid drop shadow for text 10px and up (the thick outline filled the holes of 8/0/6/9 and left dots).
- (build 72) Container lamps: Chris's pick from Workshop lamps r1, D (caged work lamp, flickers on, cone of light down its panel) with C's marquee chase along the lit lamps (drawLamp in 10-render.js).
- (build 73, 2026-11-08) One font for every word (Chris): FONT_MAIN ('Bungee', in 10d-ui.js); text() now draws with it too (it used the
  device's own heavy font: Arial Black / Helvetica / Roboto by device), and the phone page's label and buttons use it (shell --ui). The
  replaced old menu/board/card functions in 10-render.js are emptied. textF takes o.maxW (shrinks to fit; side panels). Score pop-ups are
  kept inside the field. screens.py now checks text: every word's box on screen, flagging text off screen, crossing the field's edge, or
  overlapping other text (TEXT lines), with stress screens (999999 scores, stage 6-1, a full board, long pop-ups).
- Fonts round 1 decided (2026-11-08): Chris kept Bungee.

## Cleanup pass (2026-11-08, Chris asked; build 74)
- Removed dead code: the old pixel font and code-drawn sprites (01-font-sprites.js, unused since the painted art), the replaced originals
  of the ship and the menus, unused helpers, the one-ink backdrop (80 KB lighter). Overrides became plain functions.
- 10-render.js split into 10-render (core), 10a-stage, 10g-actors, 10h-hud, 10i-title; the Bungee data moved to 10d1-font-data.js.
- Everything formatted with Prettier (about 1,900 dense lines became about 5,900 readable ones). assemble.py accepts the formatter's
  spacing in the build marker.
- Checked identical: all 84 screens (3 sizes) pixel for pixel, fast-test output line for line, the song within drum-noise tolerance,
  the old-WebView check.
- (build 75, 2026-11-08) The tune is 20% quieter (LEAD_GAIN 0.8 in 02c-music.js; Chris: slightly too loud). Backing chords round 2 on the Workshop (round 1's D drifted into the bass: clamped register).
- (build 76, 2026-11-08) Backing chords: Chris's pick from Workshop chords r2, A: clean chord notes (VOICE: 7ths = 3rd 5th 7th) with the smooth voice leading held around E4-G4 (VOICE_LO/HI), so the comp sits A3 to Bb4 and never smudges.
- (build 77, 2026-11-08) Lives and horns moved to rope badges in the bottom corners (Chris's pick, Workshop hud r1 C; drawCornerBadges in 10h-hud.js), popping when they change; the top bar keeps SCORE, HIGH, STAGE, bigger. Horn sound: Chris kept the current one (two rounds rejected); horn blast: current arcs kept.
- (build 78) Horn pickups drawn as the counter's horn icon (hornIcon), bobbing with a glow and a sparkle.
- (build 79, 2026-11-08) Crab entrance: Chris's pick, Workshop crabspawn r1 C, drop in: a shadow grows on the catwalk, a falling whistle
  (SFX.crabFall at CRAB_WHISTLE), he falls from the top and lands with a squash and dust (SFX.crabLand at CRAB_LAND). Horn refills:
  pickups r1 B, crane delivery: drawDelivery() lowers a crate on a rope (reusable for other things), it bursts open (SFX.pickupArrive),
  HORN!; ITEM_ARRIVE 60 (can't be grabbed while coming down). Door shutter sound is SFX.doorOpen (was rattle; the title's crab still uses
  rattle). Sounds fire from update, not from drawing.
- Clips with sound (on the Workshop, mark the options `"sound": true`: their videos stay muted, with a Play with sound button and sound in the big view): capture_clip.py writes CLIP.cues.json (when each SFX fired); `python3 -I game/tools/render_cues.py CLIP.mp4 [OPT.js]
  [--only a,b]` puts those sounds on the clip, with an option's SFX. render_sfx.py records one SFX N times to an mp3.
- (build 80, 2026-11-08) Sounds: crab drop = slide whistle + boing (crabsfx r1 B), doors = relay click and hum per lamp, rumbling roll-up and clunk (doorsfx r1 B).
## World 2's new enemy: the Night Watchman (build 81, 2026-11-08, Chris's idea)
- Pratt can be shaken off because he never turns round. The Watchman ('watch' in ENEMY_DEF; updateWatch in 07-enemies.js) walks like
  Pratt but, when the worker is behind him on his catwalk (WATCH.sight 120px), stops, swings his flashlight round for WATCH.turn (26)
  frames with a "!" and SFX.watchTurn, then turns; then can't turn again for WATCH.cool (150). chase 0.95 (Pratt 0.8). Fast test: watchman.
- Mix (Chris): 2-1 a quarter of the walkers are Watchmen, 2-2 half, 2-3 all. A squashed enemy comes back as the same type, so it holds.
  2-1's roster: pratt, crab, watch, pratt, pratt. 2-2 and 2-3 still to design.
- Look: stand-in (Pratt's art plus a code-drawn flashlight cone) until ChatGPT's sheet arrives.
- (build 82) The Watchman's own art (ChatGPT sheet art/incoming/watch-sheet-r1.png, cut per box into art/watch: w1-w4, spot, climb,
  dizzy; inkpack set watch, 33 tall, anchored on the head). LOOKS in 10g-actors.js maps each walker to its art; his torch cone comes
  from his hand. Climbing (climbArt): Chris wants the hand-swap kept: it mirrors the one climb picture, unless a second one exists
  (name + '2', e.g. buck.climb2), then it swaps between the two. Second climb pictures asked of ChatGPT for Buck, Pratt and the Watchman.
- (build 83) Second climb pictures for Buck, Pratt and the Watchman (ChatGPT, art/incoming/climb2-sheet-r1.png -> art/*/climb2.png, height-matched with FILE_SCALE): climbing swaps between the two pictures, so nothing changes hips.
## How to Play (build 84, 2026-11-08, Chris)
- Title menu: START GAME / HOW TO PLAY / HIGH SCORES. game/src/js/09b-howto.js: 12 topics (overview, controls, dropping, chains,
  riders, squash, combos, the horn, Pratt, the Captain, the Watchman, belts & gaps), list on the left, a card with the rules and real
  numbers, and the real engine running a scripted demo behind (steps: hold/press/wait/until/act; buildStage() sets a stage up with no
  music or state change). Up/down choose, A replays, B or START back. PLAYING() is true in play and in demos (the crab and the Watchman
  act in both). Fast test 'howto' runs every demo and checks its `expect`. Must be updated with any mechanic change (skill + CLAUDE.md).
- Pause menu is the same for everyone now (no DEV lines; Chris): dev options only in the DEV panel (on the Retroid, only with a keyboard).
- (build 85) How to Play readable on a phone (Chris): two views: LIST (choose; A or right opens) and READ (the card the full width, the description in Atkinson Hyperlegible Bold, FONT_BODY in 10d2-font-body.js, about 50% bigger; left/right flip topics, up/down scroll long text with a scroll bar, A replays, B back to the list). Titles stay Bungee.

## How to Play, build 86 (Chris 2026-11-08)
- Every topic rewritten to explain the whole rule with its numbers (riders: each rider makes the container fall one extra catwalk, knocking down whatever rests there; payouts; squash doubling; combo steps; horn refill...). Text scrolls, so detail beats brevity.
- Opens straight into the full-width reading view on OVERVIEW. The footer names the next topic ("NEXT: CONTROLS" with a bobbing arrow), BACK on the left; after the last topic NEXT reads DONE and returns to the title.
- B opens ALL TOPICS, a menu centred over the dimmed demo (A read, B title).
- The reading card has no ribbon (its tails ran into the title). screens.py now shoots every topic and treats any touch with a ribbon as an overlap.
- Build 87: scrolling glides (about a third of a second) instead of jumping, two lines per press, and lines you haven't seen yet come in with a pink band that fades over 1.5 s, so you can see where the text went and how much is new (Chris 2026-11-08).
- Build 88: the band now marks the lines that just came into view on every scroll, up or down, not only lines never seen before (Chris 2026-11-08).
- Build 89: when there's more to read, a pink down arrow flashes and bobs right after the last visible line's last word; the text wraps a little narrower to leave it room (Chris 2026-11-08).
- Build 90: How to Play no longer says squashed/rider enemies 'come back': they're gone, and a new one of the same kind arrives ~4 s (220 frames) later through a door or as a crab drop. Said in OVERVIEW, RIDERS, SQUASH and PRATT (Chris 2026-11-08).

## Shifts: stage order, classic arcade style (Chris 2026-11-08, build 91)
- Groups of stages are called SHIFTS in How to Play (proposed name, Chris unsure of the word; code still says world/loop). G.loop = shift (0-based), G.level = stage in it = layout index.
- Shift 1 = layouts 1-3. Every later shift replays every layout so far, faster (difficulty 1 + 0.07*stage + 0.25*shift), and ends on one new layout as its finale: shift 2 = Harbor Pier, Broken Deck, Conveyor Line at night + Pier 9 (2-1..2-4). worldLen(w) = min(LEVELS.length, 3+w), so adding a layout to LEVELS makes it the finale of the next shift automatically.
- Night on even shifts (2, 4...); shift 3 is by day.
- Watchmen: stageRoster() turns walkers into Watchmen: 2-1 ~25%, 2-2 50%, 2-3 75%, 2-4 all; shift 3+ all.
- Intro tip: NIGHT SHIFT on the first night stage; a layout's own tip only in the shift it first appears. Game-over card's LOOP line removed. Dev panel lists 1-1..1-3 and 2-1..2-4. fasttest `shifts` checks the order.
- Build 92: the Watchman also notices Buck on the catwalk just above or below (only next door, within 1.4x sight): if the quickest ladder over to Buck is behind him (by more than 24 px of walking), he turns round for it, with the same warning and 2.5 s cooldown. watchNextDoor() in 07-enemies.js; How to Play Watchman topic and demo show it (Chris 2026-11-08).
- Build 93: Pratt 0.55 (was 0.6), Watchman 0.66 (was 0.6), so the Watchman is ~20% quicker. Both still scale by difficulty() (1 + 0.07*stage + 0.25*shift), now capped at WALK_MAX 0.94 so no walker outpaces Buck (1) (Chris 2026-11-08).
- Build 94 (replaces build 93's speeds): each walker has a home shift and ramps over it, then stays at its top: Pratt 0.55 (1-1) to 0.68 (1-3), stays 0.68 in shift 2; Watchman 0.78 (2-1) to 0.94 (2-4), stays 0.94 after. walkerSpeed() + ENEMY_DEF home/top. Plan: shift 3 swaps Pratt out for a new walker that ramps the same way while the Watchman sits at his top (Chris 2026-11-08). Crab still uses difficulty().
- Build 95 bug fix: the painted backdrop is drawn once per stage and cached by layout only, so after any night view of a layout (2-1, or the How to Play Watchman demo, which uses layout 1 at night) the next 1-1 reused the night painting. The cache key now includes day/night (10-render.js). Rule: anything cached per stage must key on NIGHT() too (Chris 2026-11-08).
- Build 96 bug fix: enemies on ladders. Riders now include an enemy whose feet are up to RIDE_REACH (10 px) above the catwalk (stepping on from a ladder); squash hits anyone below where the container started (pc.y0) once its bottom reaches his middle, so one just under the catwalk on a ladder is squashed too (before he was level with it at the drop and got skipped). fasttest ladderhit (Chris 2026-11-08).
- Build 97: new logo from ChatGPT (2026-11-08): the S's tail loops like the R's and runs under the lifebuoy. It came on white: keyed near-white areas (min channel > 228, grey) to transparent, the cream DELUXE banner is untouched. Original in art/incoming, previous logo in art/logo/old/. Note: art/logo/main.png is stored transparent, so it shows white when sent; give ChatGPT a green-filled copy.
- Launcher (2026-11-08): sleep freezes the page. onPause suspends every AudioContext (the launcher wraps the AudioContext constructor at page load to find them), then WebView.onPause() + pauseTimers(); onResume undoes it. The page sees visibilitychange, so the game drops into its pause menu. Game code untouched (Chris: keep it out of the game).
- Build 98: doors draw behind the catwalks and ladders: the door's back pass is drawn before the static stage layer; the front pass (shutter over an enemy still in the doorway) is followed by the stage layer redrawn clipped to the shutter/header, so enemies keep exactly their old order and relation to the door (Chris 2026-11-08).
- Build 99: side ladders moved just inside the doors (col 1 -> 3, col 46 -> 44, mirror images) on every layout, so enemies step out onto the catwalk before they can climb; Broken Deck's side ladders now line up floor to floor (left col 3, right col 44); Pier 9's [5,9,14] moved to col 7 so it isn't crowding the new col 3 ladder (Chris 2026-11-08).
- Build 100: the side ladder columns sit 12 px from the outer containers, the same gap the ladders between columns have (col 6 and its mirror col 41); Pier 9's extra short left ladder removed, the side ladder covers it (Chris 2026-11-08).
- Build 101: SHIP LOADED card replaces 'NEXT BERTH...': stage label + name, then TIME / SQUASHED / RIDERS / BEST CHAIN / TOP COMBO drop in one by one (a knock each, rising), then STAGE POINTS counts up from 0 with a climbing tick and a chord at the total; NO MISSES! stamp if no life lost. A skips to the total, then A moves on (or ~5 s); the card's ropes snap as it leaves. Stats in G.st (reset in startLevel); timing in CLEAR (10e-menus.js) (Chris 2026-11-08).
- Build 102: the SHIP LOADED card stays until you press A (no auto-advance); the prompt is a small flashing 'A NEXT' with a nudging arrow in the card's bottom right corner (Chris 2026-11-08).
- Build 103 (Chris 2026-11-08, scoring for skill):
  - Combo has no ceiling: multiplier = 1 + combo/2 (x2 3rd score, x3 5th, x4 7th, x5 9th...); its window shrinks as it grows, comboWindow(m) = max(60, 150 - 12(m-1)) frames. HUD shows a draining bar under COMBO xN.
  - BEST CHAIN (always 4: a column holds 4 containers) replaced by BIGGEST DROP: every point one drop brings in (pc.drop id passed down chains; G.dropNow credits addScore).
  - Par time: PAR_SECS 150. The HUD's middle shows PAR TIME counting down (pink in the last 15 s), then OVER PAR counting up, blinking; the high score is no longer in the HUD (boards show it).
  - SHIP LOADED card: stage points count up, then TIME LEFT (or OVER PAR) runs down into a bonus of 50 x shift per second under par, or a penalty per second over (never more than the stage's points); it flies onto the points and lands on the score. A skips to the end; A again moves on. fasttest clearcard.
- Build 104 (Chris 2026-11-08): the combo COUNT is your moves in a row: each landing, each rider, each enemy squashed, each enemy the horn stuns (the hit, not the blast), grabbing a horn refill. Bonuses (chains, bay full, ship loaded, time) don't count and aren't multiplied. Multiplier = 1 + (count-1)>>1 (x2 from the 3rd move, x3 from the 5th...). comboMove(k)/comboMult() in 09-game.js; addScore's combo arg is the number of moves. HUD: "N COMBO!" big, "XM POINTS" under it, drain bar; popups say "XM POINTS". TOP COMBO on the card is the best count. How to Play: COMBOS rewritten, new PAR TIME topic (the par clock runs in demos).
- Build 105 (Chris 2026-11-08): chain popups renamed DOUBLE / TRIPLE / QUAD KNOCK (was CHAIN X2.., confusable with the multiplier). Extra lives at 20k, 50k, 100k, then every 100k (nextLifeAfter); a thin bar under the lives count fills toward the next one (G.lifeFrom..G.nextLife), flashing yellow past 90%. How to Play updated.
- Build 106: corner badges 26 tall (were 20) so the lives badge fits Buck, the count and the life bar without touching; the bar fills pink -> yellow -> green, and when a life is earned it flashes full with a burst of stars (G.lifeFlash) before starting again (Chris 2026-11-08).
- Build 107: How to Play audit against the code (Chris 2026-11-08): riders/squashes/horn hits/refills say they count toward the combo; the Watchman mix no longer quotes exact fractions (the real split depends on each layout's walkers); OVERVIEW mentions the SHIP LOADED card and A; PAR TIME topic (now PAR TIME AND SCORING) describes the card's stats.
- Build 108: How to Play topics in the order you need them (Chris 2026-11-08): Overview, Controls, Dropping, The Horn, Pratt, Squash, Riders, Combos, The Captain, Chains, Par Time, Belts & Gaps, Watchman. Keep new topics in this spirit: basics, then essentials, then what later stages bring. Controls lists every pause item.
- Build 109 bug fix: builds 103-108 never gave extra lives (addScore returned before the life check; Chris saw the life bar sit full at 63,000). Fixed, and a big score that passes several thresholds now gives each life. fasttest lives. Retroid play log still not set up (PLAYLOG_TOKEN secret missing: the issue has no entries), so Retroid play data can't be read.
- Build 110: Workshop picks (Chris 2026-11-08): horn blast r2 B (bolder arcs: thicker, wider, white glint), combo display r1 C (count on a spinning yellow starburst that jumps on every move, COMBO under it, multiplier in a pink tag, draining bar).
- Build 111: the life-bar burst counts down in update() every frame, not only in play (a life won by the time bonus on the SHIP LOADED card left it frozen as a dot until the next stage).
- Build 114 (Chris 2026-11-08): horns. A full bay gives +1 horn (HORN+1 popup): during a stage it's the only way to get more. The crane's refill crate is off (ITEMS_ON = false; the delivery code stays for other pickups). Every stage still tops you up to at least 5 and you keep extras. Leftover horn bonus on the SHIP LOADED card after the time bonus: HORN_BONUS 2,000 x shift per horn, counted off one horn at a time, then flies onto the points (you keep the horns). How to Play updated.
- Bot playtest (2026-11-08, build 109, 22 games: game/tools/probot.js + botreport.py; data in docs/botruns/). Report: https://claude.ai/artifact/Qub7UcDGMpAgyuHsPCVMT8. Findings: par 2:30 always beaten (slowest 2:19); riders 6-12/stage vs squashes 1-3, rider jackpots x combo up to 161,700 in one drop; Captain kills most on 2-2 (25 deaths/15 tries); 2-4 Pier 9 cleared 1/6 by good+expert; no stuck stages.
- Build 115 (Chris 2026-11-08, from the bot report): par 2:00 (PAR_SECS 120); squash 2,000 doubling per extra enemy (riders unchanged, not capped); the Captain never lands on a catwalk run shorter than CRAB_MIN_RUN 24 columns; Watchman 0.76 -> 0.86 top (was 0.78 -> 0.94). fasttest crabspot. How to Play updated.
- Build 116 + launcher (2026-11-08): Retroid play log keeps every event in playlog.txt on the device (up to 5000) and posts them in batches of 250 to issue #1 when online (app start, resume, game over); offline play is uploaded later. Stage events now carry label, play secs, points, combo, riders, squash, drop, hornsLeft, time bonus. Needs the PLAYLOG_TOKEN repo secret (fine-grained token, stack-style only, Issues read/write) and an app rebuild after adding it.
- Bot run 2 (build 117, 22 games): Captain deaths on 2-2 fell 25 -> 3; Pier 9 still 1/8 (Watchmen 19 of 22 deaths); bots that save horns die more to Pratt on 1-2/1-3; squashes ~3-4/stage, biggest drop max 40k (was 162k); one stuck expert run on 1-2. Report updated.
- Build 118: Pier 9's short ladder at col 42 (rows 9-14) removed: since the side ladders moved inside the doors it stood right beside the col 41 side ladder (Chris 2026-11-08). fasttest levels now fails any two ladders within 3 columns whose rows overlap. Chris finds 2-4 fine: the bots' Pier 9 trouble is the bots.
- Build 119: night lights fixed (Chris 2026-11-08): nightsplit.py counted the yellow containers on the quay as lit; now below the warehouse windows (y >= 710) only what's inside a street lamp's cone (LAMPS x list, widening downward) counts as a light. Rule for future paintings: lights are picked by colour AND place, never colour alone.

## Shift 3: STORM SHIFT (build 120, Chris 2026-11-09)
- Looks cycle per shift: SHIFT_LOOKS day / night / storm (LOOK(), NIGHT(), STORM() in 04-levels.js); 3-x is the storm, intro tip STORM SHIFT. Caches key on LOOK().
- Painting: ChatGPT stormy dusk (art/incoming/bg-storm-r2.png, sky painted as flat stripes; Chris found them lame). art/tools/stormsplit.py cuts the sky out (left of the crane by the night painting's sky mask, elsewhere row by row by stripe colour, pockets in the small cranes and under the sign, seams), the hook, and a lights layer (windows by size, lamp cones by place, beacons).
- 10i-storm.js: smooth stormy sky (indigo over the stage, sunset only low behind the skyline), flat outlined storm clouds drifting in four bands, lightning (stormTick in update: every 7-16 s, bolt behind the clouds, the dock flashes, thunder 14-34 frames later, SFX.thunder), rain in two layers, lamp glows, DOCK 3 lettered on the blank sign. BG_INK_STORM 0.8.
- Still to do for shift 3: the new walker (home shift 3), the new layout (3-5).
- Build 121 (Chris 2026-11-09): storm backdrop washed toward grey (stormDim, STORM_DIM [150,170,130] at 0.5), like night is darkened and day faded; lights, rain and the bolt stay crisp over it. Clouds are now the first storm painting's shapes (stormsplit.py cuts its open sky right of the crane into art/stormclouds/band.png, recoloured to slate greys as ink amounts, RAW), laid right of the hook and mirrored lower to its left, swaying slowly; lit from inside by lightning. Between the crane's legs the sky is cut by stripe colour (the night mask didn't fit there). Storm water darker, choppier, faster; the near water strip choppier; the ship bobs quicker and rocks. The hook's load (and the hook) are now drawn solid but faded (paper cut-out under a faded print) in every look: the lifted container showed things through it.
- Build 122 (Chris 2026-11-09): the Forklift (ChatGPT sheet art/incoming/forklift-sheet-r1.png, cut per row into art/forklift: drive1/2, rev, charge, dizzy, squash). type 'fork', GUARD() = crab or fork (drop-in entrance, never climbs, charges). FORK = { wind 54, charge 2.5, rest 80, sight 170 }: longer rev (SFX.rev: engine climb + beep-beep), charges to the end of his catwalk regardless (clank). Shift 3 guards turn into Forklifts with chance 0.4 on 3-1 rising to 1 on the shift's last stage; shift 4+ all. How to Play FORKLIFT topic (demo on 3-1). fasttest forklift. Next: the Gull.
- Build 123 (Chris 2026-11-09): the Gull (ChatGPT sheet art/incoming/gull-sheet-r1.png, cut per row into art/gull: up, down, glide, dive, stand, dizzy, squash; the dive sat higher on the sheet so names were fixed by hand). type 'gull', updateGull in 07-enemies.js: flies in from the side away from Buck at cruiseY (12 px above the top catwalk), glides toward Buck, dives at the catwalk under where Buck stood (squawk), lands and struts toward him, then rises and repeats; ignores ladders. Horned in the air he drops dizzy onto the catwalk below (gullFall). gullSkill 0 on 3-1 to 1 on the shift's last stage: faster, shorter breaks, wider sight. Roster: 1 gull on 3-1/3-2, 2 on 3-3/3-4, 3 on 3-5; 2 from shift 4. Can be squashed or ridden when landed. How to Play THE GULL topic. fasttest gull.
- Build 125: the gull's climb after landing goes forward and up at a shallow angle (1.1 across, 0.55 up a frame), nose tilted up, slow heavy wingbeats (8 frames a pose) with glides between; flying beats slowed the same. Waiting on a flight-cycle + walk-cycle sheet from ChatGPT (prompt given 2026-11-09).
- Build 126: gull redone from ChatGPT sheet r2 (art/incoming/gull-sheet-r2.png): glide, upA/upB/downA/downB (gentle beat glide-upA-upB-upA-glide-downA-downB-downA, every ~3 s, steady while climbing), dive, land (brake as he touches down), takeoff (crouch before lifting off), stand, walk1-3 (walk 1-2-3-2 by distance), dizzy, squash. GULL_ALIGN shifts frames so his beak/body stay put (measured from the art).
- Build 127: on the Retroid (no keyboard, no DEV button: the top bar is hidden in the app), hold SELECT ~1.5 s to open the dev panel; d-pad moves a highlight between its buttons, A presses, B/SELECT/START close; the game doesn't see those presses. Nothing dev shows in the game's own menus (Chris 2026-11-09). Phone: owner's DEV button / tap-hold the title bar as before; keyboard: backquote.
- Build 128: the dev panel was invisible on the Retroid: its CSS used inset:0, which the 2S's WebView (Chrome 80) can't read; now top/right/bottom/left (and the app's screen wrapper too), and the card's flex gap replaced by margins. oldwebview.py now fails on inset:, :is(, :where( in the page's CSS.
- Build 130 OVERTIME (Chris 2026-11-09: not many more worlds; then it starts over from map one, harder forever until impossible): heat() = shifts after shift 3 (0 until shift 4). Each step: walkers +0.03 (cap 1.2, past Buck's 1 by heat ~5-6), guards' charge x(1+0.05h) (base capped at 1.7x), gull skill 1+0.15h (timers floored), +1 enemy per 2 steps (walker/gull by turns, max 6), respawn 220-15h (min 70), stun 160-10h (min 50), free horns 5-h/2 (min 1), par 120-5h (min 60). Looks keep cycling day/night/storm; intro tip OVERTIME n. How to Play OVERTIME topic. fasttest overtime prints the table. Dev panel lists shifts 1-4 and 7.
- Build 131: dev panel stages: SHIFT - / label (shift n = OVERTIME n-3, and its look) / SHIFT + / SHIFT +5, then that shift's stages; hidden buttons skipped by the Retroid d-pad. (4-x and 7-x were day by design: looks cycle day/night/storm.)
- Bot run 3 (build 130, 13 games incl. elite tier): no bot reached Overtime; best 3-4. Shift 3 is the wall (3-3 2/4, 3-4 0/2 for expert+elite; Forklift, Watchman, Gull). 2-4 now fair (experts 3/4). Elite not clearly better than expert. Chris (Retroid): furthest 3-1, best 326,400, faster than every bot.
- Build 132 (Chris 2026-11-09): dev panel stage picker redone as rows (one per shift with a button per stage, OVERTIME with -/+ and its three shifts). New layout LAST CALL is 3-5, the finale (belts on three catwalks, staggered ladders, gaps). Shift 3 ramps slower: Forklifts ~15% of guards on 3-1 up to all on 3-5 (power 1.6), one gull on 3-1 to 3-3 and two on 3-4/3-5, gull skill on the same curve. OVERTIME restructured (Chris: "a level above the normal level structure"): each OVERTIME n replays shift 1 (day, 3 stages), shift 2 (night, 4), shift 3 (storm, 5); labels OT1 2-3; baseShift()/otNum() in 04-levels; heat still +1 per shift of overtime (OT1 = heat 1-3). How to Play updated (Gull, Forklift, overview, Overtime).
- Build 133 (Chris 2026-11-09): the horn missed an enemy coming up a ladder right in front of Buck (the check went by his feet). blastHits() in 08-player.js tests his whole body (feet to 14 px up, ±5 px) against the arcs' area (~32 px out, 18 px above and below the horn line; turned for ladder blasts). fasttest hornreach.
- Build 134 (Chris 2026-11-09: generous, but not too vertically generous sideways): blastHits uses where Buck stood (c.bx/c.by). Sideways: in front only (-3 to 43 px incl. the enemy's half-width), feet from 30 px above Buck's to 18 below, so the catwalks 40 px above/below never get hit. On a ladder: 18 px either side, down to 42 px below his feet or up to 50 above. On a catwalk the horn still only blasts the way he faces. How to Play THE AIR HORN says the reach.
- Build 135 (Chris 2026-11-09) Overtime branded on its own: stageLabel() is the plain 1-1..3-5 again, stageId() = 'OT1 2-3' for logs/bots; otBand() (score bar) and otCard(top,w,h,t,which) (stage/clear/over cards, o.ot) draw the brand. Workshop overtime-r1 (A tag, B label, C hazard plate, D stamp); Chris picked B without the ribbon tails, plus A's OT1 tag in the score bar: a plain orange OVERTIME n plate on the cards' bottom edge.
- (Chris 2026-11-09) Overtime screen looks: OT_LOOKS / otLook() in 10h-hud.js (4-colour ramp, steps, grid, flat, fade). The print shader (13-main) recolours only the play area: monoSnap() (10-render, after drawDeath) copies the plate; pixels that still match it are play area, so pops, cards, the score bar and badges keep their colours. fade washes the backdrop pale (10-render, before the doors). Off until picked (OT_LOOKS empty). No-WebGL fallback doesn't apply it. Workshop otlook-r1 (old handheld: A classic, B printed, C LCD grid, D soft) and otlooks-r1 (later overtimes: Pocket grey, Red viewer, amber, blue LCD, sepia, pink).
- Build 136 (Chris 2026-11-09): overtime screen looks on. One style for every overtime (OT_STYLE: Workshop otlook-r1 D Soft, smooth ramp from the print, backdrop washed 0.4) and a palette per overtime (OT_PALETTES: green, red, pink, blue, amber, sepia, grey, then round again). Chris: more in-between colours so the backdrop shows: palettes spread to a pale top colour, fade 0.6 -> 0.4. Fix a look problem once in OT_STYLE / the shader and every overtime gets it. Costs one more texture upload per frame in overtime only.
- Build 137 (Chris 2026-11-09): dev panel LIVES + button (Cheats and views), shows the count.
- Build 138 (Chris 2026-11-09): difficulty on one curve (walkers 0.52 on 1-1 rising to 0.84 on 3-5, guards' pace 1.00 + 0.05 a stage; never easier stage to stage, tested), shift 3 gulls replace walkers (fewer but tougher), overtime the same in its three shifts and a big step each overtime (heat = otNum). Enemy worth: squash/rider points x type (Pratt 1, Crab/Watchman 1.25, Forklift/Gull 1.5) x (1 + 0.25 per overtime). Bot run 4 (on the new curve, 9 games so far): 2 reached overtime, most fell on 3-4/3-5; good bots now clear 2-4 (0/3 before).
- Build 139 (Chris 2026-11-09): the horn blasts up or down from a catwalk too, when up or down is held on its own (a diagonal still blasts sideways, the old phone-thumb problem); hits the catwalk above/below (blastHits vertical). Pose: buck.horn until ChatGPT's buck.hornup / buck.horndown arrive (drawPlayer uses them when ART has them; tipping the side pose looked off balance).
- Build 140 (Chris 2026-11-09): Buck's horn-up and horn-down poses (ChatGPT, art/incoming/buck-horn-updown-r1.png -> art/buck/hornup.png, horndown.png via cutout; inkpack set buck with FILE_SCALE 511/663 to match the side horn pose's hat-to-boots).
- Bot run 4 (build 138 curve, 18 games, stopped after 16 stages): good and expert reached overtime 2 of 12, mostly falling on 3-2 to 3-5; elite reached overtime 6 of 6 and cleared OT1 1-1 to 2-1 (cut off there). docs/botruns/2026-11-09-build138*.
- Bot run 5 (build 140, elite x6 starting in OVERTIME 1 with 3 lives, uncapped): 3 died on OT1 2-4 (Pier 9 at night: watch 16 deaths), 3 reached OT2 and died on OT2 1-2, 1-3 and 2-3; best 3,324,300. Extra lives pile up in overtime (lives+ 1-6 a stage, every 100k; one drop paid 492,450). docs/botruns/2026-11-09-build140-overtime*.
- Build 141 (Chris 2026-11-09): extra lives keep growing: 20k, 50k, 100k, then each at double the last (200k, 400k, 800k...). Bot run 5 showed every-100k handing out 1-6 lives a stage in overtime.
- Build 143 (Chris 2026-11-09): the power crate (06b-gold.js, drawn in 10g-actors 'power crate'): once a stage from 1-2 on, when the ship is half loaded (non-crate pieces), the crane lowers a full container (pc.gold, base art containers.yel) into a free bay slot on a catwalk; it works like any container (panels, riders, knocks, squashes) but shatters wherever it ends up (land() -> goldBreak) and isn't part of the load (clear check ignores it); untouched for 12 s the crane lifts it away (blinks the last 2 s). POWER RUSH 6 s: Buck takes the crate's holographic look (artHolo: rainbow edge + foil over the art via tinted silhouettes; crate foil washed pale first), 1.35x speed, can't be hurt, flattens enemies he touches (1,000 x worth, a combo move; goldBashes), music 1.3x tempo (goldMusic), meter over his hat, blinks the last 1.5 s. How to Play topic THE POWER CRATE (demo ends in a BASH). fasttest powercrate.
- Build 144 (Chris 2026-11-09): the combo can't run out during POWER RUSH (updateGold keeps its window full; a full window after).
- Build 145 (Chris 2026-11-09): POWER RUSH starts the moment the power crate drops (startFall), not when it shatters (he was killed in between twice); 10 s instead of 6.
- Build 146 (Chris 2026-11-09): 3-5 LAST CALL: the ladder from row 9 to 19 moved from column 16 to 17, in line with the one above (one column off looked like a mistake). fasttest ladders now fails on any ladder that carries on from another one or two columns off.
- Build 147 (Chris 2026-11-09: green showing through menus in overtime): the play area is now marked on the plate itself (monoSnap takes its alpha to 254; the shader recolours only alpha < 0.999) instead of comparing with a copy, which greened cream card pixels that matched the pale sky behind. No second texture upload any more.
- Build 148 (Chris 2026-11-09): once the last load container is on its way down (none resting), Buck can't be caught (checkHits); fasttest lastsafe. How to Play: Overview says so; Controls fixed (horn up/down on a catwalk too). comboBurst(cx, cy, s) and HOLO_OPT added for Workshop combohud-r2 and holo-r1. Workshop: removed the play copies of every decided round (the artifact hit 256 MB).
- Build 150 (Chris 2026-11-09, Workshop combo display r2 D): the combo display is a plate on the water between the lives and horn badges, in line with them (no starburst at the top any more).
- Build 151 (Chris 2026-11-09, Workshop holo-r1 B): the power crate shines without rays. Crate and Buck now have their own settings (HOLO_CRATE, HOLO_BUCK; Buck's trail option). Buck's look: Workshop holo-r2.
- (Chris 2026-11-09) Launcher app icon: Buck shouting into his air horn on pink (ChatGPT art/incoming/app-icons-r1.png, top middle; art/appicon/). Legacy rounded-square and round PNGs per density, plus an adaptive icon (pink background colour + the tile at 80% of the 108dp foreground, so circle and squircle masks keep him whole). Steam Main Capsule: art/steam/main-capsule-1232x706.png via art/tools/capsule.py (logo reprinted in the art's riso inks).
- Build 152 (Chris 2026-11-09, later: 'the same structure as before, you just start with more and ramp up faster'): overtime replays the game's own structure by shift (baseShift): Pratts and crabs in its shift 1, Watchmen coming in through its shift 2, Forklifts and gulls in its shift 3, plus one more walker of that shift's kind per overtime. Every climbing value goes through otRamp(v, v0, step) = v + step*n + (v - v0)*0.5*n: walker speed (+0.05), guards' pace (+0.15), gull skill (+0.3); Watchman share +0.25*n, Forklift share +0.3*n. So OT1 1-1 drops back to Pratts but starts harder than 1-1 (walkers 0.57, 4 enemies) and climbs faster; OT2 starts higher again. Flat per overtime as before: stun, respawn, horns, par, Watchman/guard sharpness, worth. fasttest overtime checks the structure.
- Build 153 (Chris 2026-11-09: fewer horns in overtime felt like pulling the rug out; rules should feel seriously fair, only enemies a lot harder, and harder than they were): par 120, stun 160, free horns 5 always. Enemies harder: otRamp climbs 0.75 per overtime (was 0.5), walker step 0.08 (0.05), guards 0.22 (0.15), gulls 0.45 (0.3), chase +0.4/OT, Watchman sight +20%/OT, turn -4, cooldown -25, guard sight +15%, wind -10% (min 45%), charge +15%, respawn 220-35n (min 50). OT1 walkers 0.60 on 1-1 to 0.96 on Pier 9; OT2 Pier 9 1.11 (faster than Buck).
- Build 156 (154 broke on load: G used LIFE_FIRST before its const; 155 had a long How to Play card. Chris 2026-11-09: not enough lives; first one a bit later since scores are bigger, then scale slower so players dying a lot can grind into overtime): extra lives at 30,000, then each gap 20,000 longer than the last (80k, 150k, 240k, 350k, 480k, 630k, 800k, 990k, 1.2M...), was 20k/50k/100k then doubling. By 800k that's 8 lives (was 6), by 2M 13 (was 7). LIFE_FIRST/LIFE_GROW in 09-game.js.
- Build 157 (Chris 2026-11-09: his best runs used dev cheats to test, so don't count them): any dev-panel button in a game sets G.devRun (reset by newGame); every play-log event from that game, or with invincible/no enemies on, carries dev:true. Leave dev:true runs out of real-play numbers. Runs before 157 can't be told apart.
- Build 158 (Chris 2026-11-09: "log pretty much absolutely everything"): play log events now: go (stage start: lives, horns, roster), stage (adds horns used, stuns, POWER RUSH count, bashes, pauses, input = keys/pad/touch/retroid, path), death (adds at = Buck's column/row, ladder, secs into stage, alive = secs since he (re)appeared, lives/horns left, loaded n/m, enemy count, killer's mode, last = last 8 s of path), life, crate (in/rush/away), quit (QUIT TO TITLE, with the stage so far), dev (which dev button), gameover (adds label, lives earned). Path = 2 chars a second, column and row in tiles, each a char of PATH_ABC (A=0 ... /=63). Chris sometimes dies on purpose to leave, or dashes back to the top right after respawning: a death with small `alive` is often that. Launcher: a log batch is capped at 60,000 characters (GitHub's comment limit is 65,536; a long offline backlog of 250 lines could pass it and never send).
- Build 159 (Chris 2026-11-09): POWER RUSH music. The song keeps going from where it is (no restart; it never did restart on the rush), 1.3x tempo as before, and from the next bar line it's candy: the tune on a new 'celesta' voice (music-box bell) with a mallet sparkle an octave up, the left hand's chords on celesta an octave up over a triangle bass, and a drum beat (kick each beat, snare on the 2, sixteenth hats). Back to the rag at the next bar after it ends. musRush() in 02c-music.js. (After a death the song does restart from A1: musicStart(1, true).) Play log death field `at` (position) renamed `pos`: it was overwriting the timestamp.
- Build 160 (Chris 2026-11-09): a crab or Forklift frozen by the horn mid-rev or mid-charge drops it: back to patrol (acc 0), like it just arrived; it revs up again (with the warning) only if it sees you after it thaws. Test in fasttest crab().
- Build 161 (Chris 2026-11-09): How to Play gets WHAT'S IT WORTH (after PAR TIME): a board over the demo turning each thing into seconds of par time (one rider, two, three, four, squash a Pratt, POWER RUSH bash, fill a bay, a horn kept), bars on a two-minute scale, cycling shift 1/2/3 (bars shrink; a horn kept stays 40 s). drawWorthBoard / WORTH_ROWS in 09b-howto.js; a topic can now have board(cardY). Review of every topic against the game: horn reach is about two-thirds of a container (was "half"); the horn demo no longer grabs the crane's HORN+1 crate (it's off in the game); Captain and Forklift say a horn mid-charge calls it off (build 160); PAR TIME says overtime's shift numbers keep counting (OT1 = 4, 5, 6). Everything else checked and still right.
- Build 162 (Chris 2026-11-09: the candy took a second to come in or out, also on pause/unpause): musicCutover() in 02c-music.js: when musRush() flips (goldMusic calls musicTick that frame), the queued notes fade out on the old gain, the bar that's playing is rescheduled from this spot at the new tempo and sound (MUS_CUT skips notes before now; mus.hist keeps the last 4 scheduled bars), and the song carries on from there.
- Build 163 (Chris 2026-11-09): par is 1:30 on every stage, overtime included (was 2:00). He considered per-stage par from real clear times (his clears: median 30-50 s, max 37-70 s by stage; bots slower) and chose a flat 1:30 for now. How to Play PAR TIME and WHAT'S IT WORTH updated; the worth board's scale is the whole par (90 s).
- Build 164 (Chris 2026-11-09: is it better to send down a big combo than to flatten a bunch in a rush? Per enemy, squashes (2,000, doubling) and riders beat a 1,000 bash, so make a rampage build): each bash in the same POWER RUSH is worth 1,000 more than the last (1,000, 2,000, 3,000..., pop 'BASH X2'...), times worth and combo; G.p.bashN, reset by goldStart. From a fresh combo, 5 bashes = about 32,000 (was 9,000), like a triple squash. How to Play POWER CRATE text and WHAT'S IT WORTH rows (1st and 5th bash) updated; fasttest powercrate checks 1000,2000,3000.
- Build 165 (Chris 2026-11-09: like Smash Bros at a high percentage): a POWER RUSH bash launches the enemy up and away from Buck, spinning (drawn dizzy), with a rainbow trail (HOLO_SAT strokes, 16 points); when it leaves the screen a twinkle star at the edge where it went (SFX.ko). SFX.launch replaces the squash sound for bashes. launchEnemy/updateLaunched in 06b-gold.js, drawLaunched in 10g-actors.js; G.launched, G.koStars cleared in buildStage. Bashed guards no longer leave a pancake.
- Build 166 (Chris 2026-11-09: didn't like the big stars): where a bashed enemy leaves the screen, a quick white flash instead: a radial glow that blooms and fades plus a thin four-point glint shrinking, KO_T = 15 frames; SFX.ko is one short bright ting.
- Build 167 (Chris 2026-11-09, classic arcade style): the top-left score is 8 digits with commas, the leading zeros (and their commas) in light pink, the number itself in pink (scoreParts in 10h-hud.js). Discussed, not built yet: the SHIP LOADED card handing its bonuses up to the score (see the chat: only the time and horn bonuses are new on the card; stage points are already in the score).
- Build 168 (Chris 2026-11-10: roll up in a satisfying way): the top-left score shows ROLL.show, which chases G.score each frame (10% of the gap, at least 37 points); each digit slot rolls like an odometer wheel (old slides up, new comes up from below, 6 frames; a digit that changes again mid-roll just shows, so only the slower wheels roll); fixed slots so it doesn't jiggle; a haul of 1,000+ gives the number a small pop. scoreRollTick (called in update) and drawScoreRoll in 10h-hud.js.
- 2026-11-10 Workshop otglass r1 (Chris: a later overtime shiny and glassy like slot-machine graphics): the printer shader (13-main.js) can now draw a look with look.glass = 1 candy glass, 2 chrome and gold, 3 neon, 4 holo foil (bevel lighting from the brightness slope, gloss, a light sweep, twinkling glints; uniforms glass, gtime). Dormant until a look uses it. Options in game/workshop/otglass-r1/ (A-D), clips + stills, play copies start in OT1. Awaiting his pick and which overtime gets it.
- 2026-11-10 otglass r2 (r1 rejected: not clean; Chris wants jelly / candy buttons): the shader's glass look is now just clean ink colours (no dots/grain, gsat saturation) plus, at glass 2, a light sweep and glints; the gloss itself is drawn per shape by the game when look.jelly is set: jellyGloss (containers, catwalks: a sheen over the top half with a crisp edge, soft light along the bottom) and jellyGlossV (posts, ladder rails) in 10a-stage.js; rrectPath helper in 10-render.js. Options A Jelly, B Jelly shine, C Deep candy. Awaiting pick + which overtime.
- 2026-11-10: glassy overtime scrapped (Chris: 'just an idea anyway'); the glass shader and jellyGloss code removed again, Workshop otglass rounds marked decided with no pick.
- Build 169 (Chris 2026-11-10, from Fable's new-player review): 1-2 (and overtime's 1-2) has one crab instead of two (stageRoster, shift 1 only); a lit container lamp is bigger with a white-hot middle and a brighter halo. The review's other ideas (crab off 1-1, BASICS How to Play, death tips, par label, POWER RUSH banner) Chris passed on. Review files: scratchpad fable-newplayer/.
- Build 170 (Chris 2026-11-10, from Fable's bug hunt): RESTART STAGE is gone (it kept the points: a free do-over); the pause menu has RESTART GAME (asks twice: SURE? PRESS AGAIN; logs a quit, then a new game from 1-1). The crane never lowers the power crate onto a spot a falling container is heading for. A crate knocked down while Buck is dying starts his rush when he comes back (G.rushWait) instead of being lost. POWER RUSH speed 1.45 (was 1.35). Nothing is logged in How to Play. Stage rosters are rolled once per stage (stageRoster caches rollRoster on L), so a death no longer re-rolls the crab/Forklift mix and the log's roster is right; death.alive counts play frames since he appeared (TELE.aliveF). 120 Hz: the crate's shards and flash (goldFxTick) and the corner badges' pop now step in update, not in drawing. Safe-at-the-end only once every load container is in the ship or falling into it (not on each drop of the last one). Bashed enemies keep flying behind the SHIP LOADED card and during a death; the banner is cleared on quitting to the title. Touch pad shrinks (zoom .8) on portrait phones 330px wide or less. Scores past 99,999,999 show without the zeros.
- 2026-11-10 Workshop otnew r1: six overtime looks made by a Fable helper (A new inks, B two-ink reprint, C night print, D weather, E paper stock, F arcade tube), option JS in game/workshop/otnew-r1/ (a shared printer extension at the top of each: XFS shader with reprint/night modes, tint, scanlines, vignette, backdrop wash, back/front drawing hooks; would move into 13-main.js if one is picked). Play copies rebuilt on build 170.
- Build 171 (Chris 2026-11-10, picked otnew r1 B): overtimes 1-4 are two-ink reprints (OT_TWO_INK: navy + orange, teal + pink, black + red on #efe9dc, purple + gold; blue plate = dark ink, pink plate = bright ink, yellow plate = bright ink at half; cream paper; fade 0.1), then the handheld palettes (green first), then round again. Shader: xmode/xpaper/xip/xib/xiy uniforms, a reprint branch in the mono block (look.inks). How to Play OVERTIME text updated.
- Build 172 (Chris 2026-11-10): overtime 3 is black + sky blue ([40,40,46] / [38,150,255]) instead of black + red, which looked too much like overtime 1.
- 2026-11-10 Workshop print r1 (made by a Fable helper): six whole-game print styles vs Now (A line screen, B big dot, C poster, D newsprint, E letterpress, F grain); each a replacement PRINT_FS in game/workshop/print-r1/X.js with the same uniforms (overtime looks keep working). Play copies on build 172.
- 2026-11-10 Workshop riso r1 (Fable, after Chris: 'different ways of doing the current risograph look, not alternative looks'; print r1 marked decided with no pick): six takes on the current print (A same dots cleaned up 1.4, B halfway dots 1.7, C soft ink 1.65, D off the drum 1.7, E heavy paper 1.7, F solid darks 1.85; Now 1.3), replacement shaders in game/workshop/riso-r1/. The Workshop hit its 512-file / 256 MB limits: removed the scrapped otglass media, decided rounds' play copies, and the non-picked options' media of decided rounds (chords, music, otnew, overtime, layout).
- Build 173 (Chris 2026-11-10, picked riso r1 D 'Off the drum'): PRINT_FS is now that shader: dots per = sc*1.7 (was 1.3) via cover() with slightly uneven edges, ink density varying faintly across the sheet with drum streaks, per-plate skew of the misprint, a little overprint darkening; the old per-pixel speckle gone. All texture is screen-fixed. (He'd seen a texture moving with Pratt in the Workshop clip: h264 compression smearing the dots, not the game.)

## Studio intro: Idle Looping Studios (build 174, Chris 2026-11-10)
- Chris's studio is Idle Looping Studios. Its intro plays before the title, after the first press (the one a phone needs before it plays sound; the Retroid app goes straight to it). Any press skips it.
- Picked on the Workshop (topics `intro`, `intro2`): the stepped logo, motion D (the wave rolls right fast and slows into the logo; round 1's motion from the moment it turns right), the scatter text (quick and subtle, console-start-up style specks), the sub glide sound.
- The stepped logo's straight lines are the painted lines, still the whole time; only the humps roll, sink into the lines near the edges, and the painting itself rolls into place for the last half second, so it ends exactly as painted.
- Source: `art/intro/intro.js` (draws every option; render.py and sounds_d.py make the Workshop videos), `art/intro/logo2/` (the stepped logo cut up). `python3 -I art/intro/build_game.py <sound.wav>` writes `game/src/js/09c-studio.js` (generated, not formatted); `09d-studio.js` plays it on its own full-screen canvas over the game (the print shader would change its black and pink), state `studio` in 09-game.
- Build 175 (Chris: the sound was way off, and it covered the whole page): it plays inside the game screen (#screenWrap) and its picture runs on the sound's clock (Web Audio's currentTime, the sound started 0.15s ahead), with the pieces worked out before it starts.

## Master chain (build 176, Chris 2026-11-10)
- The same chain as Hereafter Man on the master output (02-audio.js `MIX`, `masterChain`): glue compressor (-24 dB, 2.8:1), makeup 3.3x, fast limiter (-4 dB, 20:1), soft clip from 0.72. For a good volume and to even out the sounds. Hereafter Man's settings; change MIX to retune.
- The studio intro's sound is mostly deep bass (phone speakers barely play it, so it read as quiet); through the chain it peaks about -1 dB.
- Build 177 (Chris: no sound on the intro): the intro waited for nothing, and the phone's audio was often still waking from the first tap, so the sound was skipped. Now it waits for the audio to wake (up to 0.6s) and always starts it; the play log gets a `studio` event saying what happened to the sound.
- Build 178 (Chris picked it on the Workshop, intro2 round 3): after the hold the intro fades to black (0.6s), holds black 0.3s, then the title comes up. The other finishes (TV switch-off, scatter away, roll away) stay in intro.js's OUTROS.
- Build 179 (Chris: the chime faded out abruptly): the sound is 5.4s now (was 4.0, cut with a short fade before the picture's fade to black); the chord rings and dies away by itself, its echo gets room, and the last 0.8s curves out. The game's copy of the sound is `art/intro/intro-sound.wav` (sounds_d.py D5): `build_game.py art/intro/intro-sound.wav`.

## The phone page: cream classic handheld (build 180, Chris 2026-11-10)
- Picked on the Workshop (topic `shell`, round 2, H1, made by Fable): a cream handheld body, a thin dark bezel whose chin carries the name and the red power light, charcoal d-pad, berry A/B, slanted grey Select/Start, speaker slots. Touch screens only; desktop keeps its navy page (the 16:9 view gets checked there and on the Pocket 6).
- Chris: maximise the play space, controls a bit higher, Select/Start overlapping nothing. Upright the screen is edge to edge at the very top; sideways it is 4:3 (no more 16:9 on a phone) with the d-pad and Select on the left, A/B and Start on the right. Every piece has its own grid cell. Select/Start are 76x44 touch boxes with the small pill drawn inside (span.cap).
- The CSS is at the end of shell.html's style (from game/workshop/shell-r2/src: _base + _H + H1). game/workshop/shell-r2/render.py checks a build for overlaps, buttons under 44px, things off screen or in a safe area, on the iPhone SE/15/15 Pro Max upright and sideways (pass it an empty option to check the build itself).

## The live copy is squashed (build 181, Chris 2026-11-10)
- What goes out (dist/: the phone link and the Retroids) has every comment stripped and the code minified with esbuild (release.py), as with Hereafter Man, so its source says nothing about who made it and is hard to read. JS stays within ES2017 and CSS within what Chrome 80 / Safari 14 read (left alone, esbuild wrote CSS `inset`, which the Retroid 2S can't read). Top-level names are kept, so the launcher's hooks (ssKey, ssInApp...) work. The release fails if the squashed page still mentions Chris, Lunardi, christopherlunardi or Ghost Jail.
- game/stack-style.html stays readable: the Workshop's play copies are made from it, and the tests can run on either. Test dist/ after every release (fasttest, oldwebview) as before.
- The GitHub repo is still public (Chris: leave it for now).

## Attract mode on the title (build 182, Chris 2026-11-10)
- Left alone on the title for three times through its animation (the intro and two loops, about 40s; then every three loops), the game shows a demo: the real game, played by a bot (09e-attract.js `demoBot`, the fast test's path bot plus the air horn at an enemy close in front). Then the high scores (9s), then the title again at the start of a loop. "DEMO PLAY" and a blinking "PRESS A TO GO BACK" show the whole time; any button goes straight back to the title.
- The demos, in turn (`DEMOS`): 1-1 (the basics), 1-2 with a POWER RUSH, 2-4 Pier 9 at night (the Watchman), 3-5 the storm's finale. Each lasts up to 26s and ends early at the first death or a cleared stage. A demo never counts: no play log (tele skips while G.attract), never a game over, the high scores untouched (fast test `attract` checks all of it).
- Intermissions between stages are for later (Chris).
- Build 183 (Chris): the tune no longer restarts at each change. The title's tune runs on through the demo and the high scores (a demo's death or cleared stage doesn't stop it). And the title loop's reset: the container the crane lifts back off the dock is drawn in front of the water and the dock (HOOK_FRONT, 10c-harbor.js), where the hook holds it; drawn with the crane in the backdrop, it snapped behind them the moment the hook took it.
- Build 184 (Chris): the COMBO plate sits lower, level with the lives and horn badges, with its draining bar above it (under it, the bar sat on the ship's pink stripe). How to Play's COMBOS card says so (it still said the count was at the top). The screenshot tools (shots, screens, capture_clip, capture_gif, oldwebview) now skip the studio intro the Retroid app goes straight to: since build 174 their Retroid pictures had shown the intro.
- Build 185 (Fable bug check, Chris asked): seven fixes, no crashes found. Sound while the phone's audio is still asleep is dropped instead of saved up (tone/noise check `AC.state`; it had queued 76 sounds to all play at the next press), and the intro's sound is stopped if it never woke. The intro no longer freezes if the audio clock stops part way (a call, another app): after 0.4s still, the picture runs on its own clock and the sound stops. Hiding the page during a demo no longer opens a real pause menu. Demos now start on time: 40s (the intro and two loops), then every three loops (`G.idleFrom`; it had been 52s, then every four). Tapping the game picture during a demo goes back to the title. The intro is lighter to draw: the landed logo is drawn once and held (09c `drawHeld`, from 1.7s it doesn't change), the glow blurs at a quarter size (looks the same, under half the time), no blur once the specks are gone, and the game's own picture isn't drawn under the intro. The COMBO bar rides up with the plate's jump, and a three-digit count is smaller.
- Build 186 (Chris: "a pesky little jump snap" when the title logo starts swaying after it drops): the swing drew the logo without its anchor (`ax`, -1.7 px) while the drop draws it with it, so it jumped 1.7 px sideways the moment the swing began. The swing and wave idles now use the anchor too (checked frame by frame: the same x through the change).
- Build 187 (Chris picked on the Workshop, rounds stage11..stage35-r1): Fable's tidied layouts for 1-1 Harbor Pier (an exact mirror, short ladders thinning out going down), 1-3 Conveyor Line (an exact upside-down pinwheel, two loops), 2-4 Pier 9 ("tidy S": both long halves belts carrying you away from the breaks) and 3-5 Last Call ("tidy Z": belts dragging you into the dead ends, no ladders by the doors). 1-2 Broken Deck stays as it was (Chris picked "now"). The house rules are at the top of LEVELS (ladder columns 6/41, 17/30, 11/36, 23; breaks a whole space or the whole middle; every stage a mirror or upside-down copy). The title demos: new seeds, and the demo bot now dodges an enemy coming at it on a ladder or right above or below (horns it when level, else backs off), so every demo runs its full 26 s.
- Build 188 (Chris, on the 2S: the studio intro "all messed up", white at the bottom, not centred): the 2S's WebView (Chrome 80) has no CSS aspect-ratio, so the page's old fallback `#screenWrap{height:60vw}` applied inside the launcher too: the screen box was 640x384 at the top. The game's own canvas didn't mind, but the intro's canvas fills that box, so it sat in the top 60% with the blank game screen (white, not drawn during the intro) under it. The launcher/controller rule now sets `height:auto`. oldwebview.py now applies that fallback and fails if the screen doesn't fill the window.
- Build 189 (Chris: dev mode's text "black on black", on the handhelds and phone): the panel took the page's colours, which on touch screens are the cream handheld's (dark ink, dark buttons), so its buttons were dark text on dark. The panel and its DEV button now keep their own dark-theme colours everywhere. Checked on every screen: all rows show, overtime included (OVERTIME n with - and +, then its three shifts' stages).
- Bot run 6 (build 189, the new layouts; 16 games novice 4 / good 6 / expert 4 / elite 2 capped at 16 stages, plus elite x2 from OVERTIME 1): no stage ever stuck. Runs end in the storm shift (3-1..3-4) or on 2-3; 3-4 Pier 9 in the storm is the wall (cleared 2 of 5 tries; one expert clear took 7 deaths). 1-2 Broken Deck (kept as it was) is the hardest day stage for the stronger bots (expert 7 Pratt deaths, 3/4 clears; elite over par both times). The new Pier 9 / Last Call belts feed rider jackpots: best single drops 151,250 (novice, 2-4), 143,900 and 129,800 (3-5), against 43,200 on 2-4 in build 138. Average scores barely separate novice (492k), good (521k) and expert (514k); elite 1.0M. botreport.py's par is now 90 s (was 120, so its "under par" counts were too kind). docs/botruns/2026-11-10-build189*.
- Build 190 (Chris): 1-2 Broken Deck's two side ladders (columns 6 and 41) now run the whole height; cut short (6 missing between the 2nd and 3rd catwalks, 41 not reaching the top) they made pockets where a Pratt cornered you (bot run 6: the strong bots' hardest day stage). Same gaps, same 12 containers.
- Build 191 (Chris, after bot run 6: make skill pay in the game itself, no rider cap): (1) chains: each knock-on (DOUBLE KNOCK 100, TRIPLE 200, QUAD 400...) is now a combo move and is multiplied (it was a bonus: not counted, not multiplied; the landings always counted). (2) CLOSE CALL: a walking enemy comes within 14 px of Buck (caught is within 9 across / 10 up-down) and they part again past 26 px without him being caught: 200 points and a combo move (CLOSE in 09-game.js; not after being stunned, not in POWER RUSH, not in the last drop's safe window). Bots: novices 0-1 a stage, experts 1-5. (3) NO MISSES bonus: 5,000 times the shift number for a stage with no life lost, paid on the SHIP LOADED card after the horns (the NO MISSES! stamp shows +amount). How to Play (COMBOS, CHAINS, PAR TIME) updated; probot.js records close calls and the bonus.
- Build 192 (Chris: rather than a penalty for losing more than one life): the clean bonus slides: NO MISSES 5,000, ONE MISS 2,000, two or more nothing, all times the shift number (ONE_MISS_BONUS; the card's stamp says which). How to Play's PAR TIME text and the clearcard test cover it.
- Bot run 7 (build 192: knock-ons as combo moves, CLOSE CALL, NO MISSES / ONE MISS; same seeds and tiers as run 6). Points per cleared stage (median, before bonuses) went up for everyone, novices most: novice 29.9k -> 50.7k, good 44.0k -> 58.1k, expert 47.9k -> 67.9k, elite 53.5k -> 70.8k (top combos +3 or 4: chains happen on their own as columns fall, so counting knock-ons lifted every player). More points meant more extra lives (0.65 -> 0.77 a stage) and longer runs (136 -> 176 stages), so average scores roughly doubled (novice 0.49M -> 1.05M, elite 1.0M -> 2.0M). Close calls do follow skill (novice 0.4 a stage, good 1.4, expert 2.5, elite 2.2). The clean bonus averaged about 6,000 a stage for every tier, because the bot tiers all lose about 1.1 lives a stage (the bots differ in planning, not in dodging), so the bots can't show what it does for real players. docs/botruns/2026-11-11-build192*.
- Chain study (build 192, 11 games capped at 7 stages, knock-on links counted): every tier gets about 5 DOUBLE KNOCKs a stage (they happen on their own). Bigger chains do follow skill, a little: TRIPLE+ a stage novice 1.3, good 1.9, expert 2.1, elite 2.7; QUAD novice 0.3, elite 0.7. Of the elite bots' 136 containers knocked down in chains, none carried a rider: enemies standing on a lower container when a chain knocks it down ride it like any other (startFall), but nobody sets that up. Chris (2026-11-11): walking to the top for chains should be rewarded but isn't skill enough on its own; no steeper chain pay.
- Play log read (2026-11-11, 1,154 events: the link's database and the app's issue #1; dev games left out): it is all Chris (the link's log only takes the owner's writes; the app posts from his devices): Retroid 2S, a Windows PC, the iPhone, builds 110-188, 216 stages cleared, 331 lives lost, 27 game overs, best 1,159,800 (OT1 1-2). Lives lost per clear: day 0.35-0.63, 2-3 2.1, 2-4 1.7, storm 1.0-1.3, 3-5 Last Call 2.8 (22 lost, 5 clears: his wall). Killers: Watchman 76, Captain 69, Pratt 57, gull 35, Forklift 30. He uses 1-3 horns a stage (the bots 5-7) and squashes 4-6 (the bots 2-3 on the day shift); 74 of 267 deaths with a horn still in hand. probot.js tiers now have `blind` (the chance a decision doesn't see the enemies: novice 0.3, good 0.12, expert 0.04, elite 0) so they die as differently as people.
- Build 193 (another Claude session, Chris 2026-11-11): a death ends the combo (checkHits sets G.combo and G.comboT to 0 when he's caught; comboMove returns x1 and adds nothing while G.state is 'dying', so a container still falling scores plain points). Before, the combo's timer froze while he was down and carried on after. Checked here: the only way into 'dying' is checkHits; builds 194-195 add the fast test `deathcombo` (caught ends it, nothing builds while down, starts again from 1 after) and "Getting caught ends it too" in How to Play's COMBOS (194 went out with that text a line too long for the card; 195 shortens it).
- Build 196 (Chris: "I hit exit game and lost my game"): every pause-menu line that ends the game in progress asks twice (sure() in 09-game.js): RESTART GAME, QUIT TO TITLE and, in the Retroid app, EXIT GAME, LOAD NEW BUILD and UPDATE APP. The first A turns the line into SURE? PRESS A AGAIN, the second does it; moving off the line or closing the menu takes it back. Exit, reload and app update now save the high score first. How to Play CONTROLS says so; fast test quitsure.
- Bot run 8 (build 192 + the bots' `blind` dodging, same seeds as runs 6-7; the combo still carried over a death here, fixed in 193): with the tiers dodging differently, scores finally follow skill. Average score: novice 182k (all ended by 2-3), good 380k (ended 2-2 to 2-4), expert 834k (one reached 3-4), elite 2.03M (both into OVERTIME 1). Points per cleared stage: 32k, 46k, 66k, 71k. Lives lost per day stage: 1.6, 1.0, 0.6, 0.3. The clean bonus averaged 1.7k, 2.8k, 6.0k and 6.3k a stage. Pier 9 at night (2-4) ends most good and expert runs. Events are recorded per stage (ev, path) in docs/botruns/2026-11-11-build192-blind.jsonl.
- Build 197 (Chris: How to Play "waaaay too complicated"; basics only, clean, with visuals, and a link to an encyclopedia of everything): the title menu is START GAME / HOW TO PLAY / ENCYCLOPEDIA / HIGH SCORES. HOW TO PLAY is BASICS in 09b-howto.js: 7 short cards (load the ship, move, the air horn, don't get caught, squash them, combos, that's the basics) over live demos borrowed from Encyclopedia topics, a big title with the buttons drawn as chips (d-pad cross, A pink, B blue), two or three lines of large type, progress dots, no scrolling; B goes to the title; the last card's A opens the Encyclopedia. The ENCYCLOPEDIA is the old full How to Play (HOWTO), opening on its list of all 18 topics. Fast test howto runs both books (basics cards at most 135 characters); screens.py shoots both.
- Build 198 (Chris): commas in every score: the FINAL SCORE on the game over card, the high score board, the new-high-score card and the wide screen's side card (fmtNum; the HUD keeps its 8-digit counter). How to Play: DON'T GET CAUGHT now shows Buck being caught (a Pratt walks into him; `caught` cards check the game's own touch rule, G.howDie freezes the demo while drawDeath plays his fall, dyingNow()/dyingT() in 10g-actors.js, then the demo starts over), and SQUASH THEM is SQUASH AND RIDE (Chris: riders are very important): a frozen Pratt on the container rides it down while the one underneath is squashed.
- Build 199 (Chris, Workshop keys r1: "game is marimba, menus are what we have"): while you play, the honky-tonk piano's part of Dockside Rag (the tune and the ragtime left hand) is played on the marimba (keys r1 option G: marimbaNote in 02c-music.js, vol x0.89); the menus (title and its demos and high scores, How to Play, the Encyclopedia, initials, game over, and the pause menu, still at 35%) keep the piano. musMenu() and mus.menu; a change cuts over at once through musicCutover, like POWER RUSH. POWER RUSH is unchanged (celesta tune, mallet sparkle, triangle left hand, 1.3x; only its stop-time hits, which were the piano, are now the marimba). render_music.py records the in-game sound; --menu records the menus'.
- Build 200 (Chris): the stage fanfare is always on the menus' piano (playJingle sets mus.menu while it schedules; from 1-2 on it had come out on the game's marimba). Workshop rushend r1: big 3, 2, 1 for the end of POWER RUSH (A over Buck, B centre stage, C badge with a draining ring, D over Buck + RUSH OVER), videos with a shared beep, play copies that start each stage with a rush.
- Builds 201-202 (Chris's pick, Workshop rushend r1 C, and a rising whoosh): POWER RUSH's last three seconds count down 3, 2, 1 in a round badge over Buck's hat (indigo, the 1 pink), a yellow ring round it draining through each second, landing big and settling (drawRushCount in 10g-actors.js, drawn after the overtime look so it keeps its colours; RUSH_COUNT 180); the little meter over his hat gives way to it. A beep on each number (SFX.rushCount, the 1 higher). Under it a whoosh rises from the 3 to the end (SFX.rushRiser: noise and a saw sweeping up, slow then rushing), cut dead the moment the rush is over (rushRiserTick, every frame from goldMusic: also cut on pause, picked up part way on unpause), then goldEnd's falling notes as before. The Encyclopedia's POWER CRATE says so. render_cues.py now treats its offline audio as running (since build 185 the game's tone()/noise() skip sounds while the audio is asleep, and the offline render counts as asleep at each cue, so Workshop clips since then were missing those sounds).
- Build 203 (Chris: "the whoosh is no good"): the rising whoosh under POWER RUSH's countdown is gone (SFX.rushRiser, rushRiserTick removed). The countdown badge, the beep on each number and goldEnd's falling notes stay.
- Build 204 (Chris: on the top catwalk the countdown badge was behind the score bar): when the badge over his hat would reach the bar (Buck on the top catwalk, or the top of a ladder up to it), it sits just below the catwalk under him instead.
- Build 205 (Chris: on a broken catwalk Pratt and the Watchman "can't seem to find me", going to the other side): the chasers chose their way at a crossing by pointing at Buck (left or right toward his x, up or down toward his y), so with a gap between them they walked to the gap's edge and turned back, over and over. Now decide() uses the real walking distance to him (pathDist in 07-enemies.js: every 8-px step of the catwalks and ladders, worked out again when he moves to another step); the old pointing is only the fallback. The Watchman also no longer turns round for Buck behind him across a gap. On 1-2, a Pratt reaches Buck in 6.1 s on average (was 8.3 s, and 2 of 72 never did); 1-1 is unchanged (4.9 s), 2-4 7.0 s (was 8.0). Fast test pathfind.
- Build 206 (Chris): the Watchman a step harder than Pratt: (1) he never takes a wrong turn (chase 1, no random pick, no stepping aside for another enemy: with pathDist that's always the quickest way to Buck); (2) his flashlight: Buck on his catwalk in front of him within WATCH.beam (56 px, no gap between) and he runs at 1.3 times his speed (41 to 56 px a second on 2-1) until Buck has been out of it for half a second; the beam is drawn that long and burns brighter while he's running; one quick rising blip (SFX.watchSpot) as he spots you. The air horn (Chris): reaches 52 px in front (was 43) and 15 px behind him (was 3), with two small arcs puffing out behind as well as the three in front, which spread a little further. Encyclopedia THE AIR HORN and THE NIGHT WATCHMAN updated; fast test hornreach updated to the new reach.
- Build 207 (Chris: a bit more speed in his flashlight): the Watchman runs at 1.45 times his walk (was 1.3), capped just under Buck's own speed (0.98 against Buck's 1), so on the night shift his run is nearly as fast as you and walking straight away pulls clear only slowly; in overtime, where his walk is already near that, his run is a tenth more than his walk (watchRun).

- 2026-11-11, build 208: a friend on Android (Samsung Internet) saw the cream handheld turned brown with dark maroon buttons: that browser's "dark mode for websites" repaints pages it thinks have no dark theme. The shell now has a `prefers-color-scheme: dark` rule and a `color-scheme` meta, which tell such browsers the page handles dark mode itself, so they leave its colours alone. (Chromium's own forced dark already left the page alone; Samsung's needs to be checked on a real phone.)

- 2026-11-11, build 209: rider pips (Chris picked B on Workshop rider r1). A resting container with enemies on it who would ride it down if it dropped now shows a small pink tag on its top right corner, with a cream dot per rider (up to four, the newest pulsing). It uses the same test as the drop (`wouldRide` in 06-pieces.js, shared with startFall), so it never promises a rider who wouldn't go. It's drawn over the enemies (drawRiderPips, right after drawDeath). The Encyclopedia's RIDERS topic and How to Play's SQUASH AND RIDE card both mention the tag.

- 2026-11-11, build 210: the pips moved onto the catwalk (Chris picked A on Workshop rider r2: "on the platform below so they don't take up gameplay area").
  - **Pink tag**, under a resting container's right end: who'd ride it down if it dropped now (wouldRide).
  - **Blue tag** (Chris: "our blue"), under its left end: who it would squash on the way down (`wouldSquash` in 06-pieces.js). That's anyone in its path down to where it would stop, one catwalk plus one per rider, with the squash's own reach. It's a forecast: they can still step out.
  - **Past four:** four dots and a plus. Each tag grows away from its end, so the newest dot and the plus sit at the growing end: the left for pink, the right for blue (Chris).
  - The Encyclopedia's SQUASH and RIDERS topics and the SQUASH AND RIDE card explain the tags.

- 2026-11-11, build 211: made the squash pips accurate (Chris: "squash doesn't appear that responsive, make sure they're accurate", "a crab walking under me and the blue thing took a bit to arrive"). New tool: `node game/tools/pipcheck.js PAGE [trials] [seed]`. It drops random containers in random play and compares the pips with what really happened. Riders were already right every time (300/300).
  - **Before:** squashes were right 239/300. Most misses were the knock-ons: the containers it knocks down squash enemies too, often on the bottom catwalk.
  - **Knock-ons:** wouldSquash now follows the whole knock-on chain down (dropBottom).
  - **Look-ahead:** it looks ahead at each walker's pace (e.vx, smoothed in updateEnemies) to where he'll be when the container gets to him (fallFrames). The dot now comes on as an enemy walks in under it, not once his middle is already under. Now 289-294/300 on shifts 1-2.
  - **What's left:** sudden changes it can't foresee, like a Forklift or Crab starting a charge (about 80% right on 3-5).

- 2026-11-11, build 212: the blue pips are simple now (Chris: "I just wanted it to be lit when something is under it on any catwalk, seems a bit complex"). One dot for each enemy anywhere below the container, on any catwalk or ladder under it, walking or stunned (`enemiesUnder` in 06-pieces.js). The build-211 forecast (knock-on chains, the look-ahead at walkers, e.vx) is gone. pipcheck.js still checks that the riders are exact.

- 2026-11-11, build 213: difficulty (Chris: "ramp up just a tiny bit more a tiny bit quicker and the overtime reset should be a bit more of a difficulty bump").
  - **The data first.** The play log has only about 8 overtime stages, all on builds 145-147, before most of the tuning. The build-192 bots: the elite reached OT1 2-1 and died there, but OT1 1-1 cost fewer lives than 3-4 or 3-5. The reset was a step back: OT1 1-1 ran at difficulty 1.22 against 1.55 on 3-5, and its Pratts were slower (0.60) than on 1-3 (0.64).
  - **The ramp.** difficulty() is 0.06 a stage, was 0.05, so 3-5 is 1.66. Pratt's top is 0.66, was 0.64. The Watchman runs 0.72, 0.82, 0.86, was 0.70, 0.80, 0.84.
  - **The overtime reset.** Each overtime starts 0.35 higher, was 0.22, so OT1 1-1 is 1.35, about 2-4's level. Its walkers start 0.12 quicker, was 0.08, so OT1 1-1's Pratts start at 1-3's top speed.
  - **Further in.** OT1 2-4's Watchman is 1.03, was 0.96.
- Bot run 9 (build 213: the steeper ramp and bigger overtime bump; same tiers and seeds as run 8, no stage cap, plus 3 expert and 3 elite games started at OVERTIME 1). docs/botruns/2026-11-11-build213*.
  - **The reset is now a step up.** OT1 1-1 to 1-3 cost experts 2.0, 2.3 and 4.5 lives a stage, and elites 1.2, 2.5 and 2.0. The storm shift before it cost them 0-3 and 0-1. OT1 1-3's faster Pratts (0.89) are the new teeth.
  - **Pier 9 (2-4) is the wall.** It ends runs for every tier. On OT1 2-4 elites lost 7, 7 and 11 lives with 0 clears in 3 tries, nearly all to the Watchman, who now walks 1.03, faster than Buck. On 2-4, 10 and 8 lives went to Watchmen.
  - **The first stage of each shift is a breather.** 2-1, 3-1 and OT1 2-1 cost almost nothing.
  - **Novices fell at 1-2 this time.** That's mostly luck of the seeds: Pratt there only went 0.58 to 0.59.
  - **Scores still spread with skill and got longer at the top:** good runs reached OT1 twice, elite 401 made 4.0M.

- 2026-11-11, build 214: Buck speeds up in overtime (Chris: "buck can get faster for overtime scaling", but "it must keep getting harder", and the horn's stun and the POWER RUSH shorten "so these don't feel like they last forever when he's faster").
  - **buckSpeed() (04-levels.js):** 1 until overtime. There, once the stage's fastest walker passes 0.9, Buck gains 60% of every bit they gain past it, so the gap still closes. It first moves on OT1 2-3 (1.03). OT1 2-4: Watchman 1.01, Buck 1.07. OT2 2-4: 1.21 against 1.19. OT2 3-5: 1.16 each. It's worked out once a stage from the roster.
  - **Shorter stun and rush:** stunTime() and the POWER RUSH (p.goldMax; the meter reads from it) are 1/buckSpeed as long. That's 160 and 600 frames until Buck speeds up, then down to 150 frames on OT1 2-4.
  - **Tests and text:** the Encyclopedia's OVERTIME topic says so. fasttest's overtime check now allows the stun to shrink.

- 2026-11-11, build 215: the NO MISSES / ONE MISS stamp is gone (Chris: "I like how you did horns left... do how many misses after, if that applies"). On the SHIP LOADED card, after the horns, the right side becomes MISSES: NONE (pink) or 1. Its bonus pops up under it and flies onto the stage points like the time and horn bonuses, then reads "NO MISSES +5,000" in grey. With 2+ misses there's no panel. Timing in clearTimes() (ms0, mf0, mf1).

- 2026-11-11, build 216:
  - **New best / on the board (Chris's pick, Workshop best r1 C):** the stamp is gone. Once the final score has counted up (OVER_FLIP, frame 56), the game-over card's pink GAME OVER ribbon turns over like a sign to a yellow one reading NEW BEST! or ON THE BOARD!, with a ding. Cards can draw their own ribbon (o.ribbon in cardBody).
  - **The Forklift is now a burly driver on a plain little forklift** (Chris: the anthropomorphic forklift was "kind of lame"). ChatGPT sheet art/incoming/forklift-driver-r1.png, cut per grid box into art/forklift: drive1/2, rev, charge, dizzy, squash. The old art is in art/forklift-old. inkpack height 32, like the walkers. The Encyclopedia's FORKLIFT topic says who he is.
  - **Squash art:** only the Captain, the Forklift and the gull have a squash picture (G.flats, shown 40 frames). Pratt and the Watchman just vanish.

- 2026-11-11, build 217: squashes (Chris: the container was drawn in front of the squashed; the title too).
  - **Draw order:** the flattened enemies (drawFlats, 10-render.js) now draw after the falling containers, so the pancake shows in front of the container that hit it.
  - **Every enemy gets flattened:** Pratt and the Watchman used to just vanish. Until their own squash pictures come from ChatGPT, they show their dizzy picture pressed flat (sx 1.4, sy 0.3).
  - **The title:** its Pratt now shows flat in front of the crane's container for 40 frames (drawFlat).
  - **render_cues.py:** stops the page's own loop, studio intro and title music before rendering. Every clip used to start with the studio chime (Chris). It also drops the goldEnd that newGame() fires at 0.
- 2026-11-11, build 218: Pratt and the Watchman have their own squash pictures (ChatGPT, art/incoming/squash-pratt-watch-r1.png -> art/pratt/squash.png, art/watch/squash.png; inkpack FILE_SCALE makes them 36 field px wide), in place of the pressed dizzy stand-in. Every enemy now has a squash picture.
- 2026-11-11, build 219: dizzy stars move (Chris's pick, Workshop stars r1 E). game/src/js/10j-dizzy.js wraps art(). The first time a dizzy picture (Pratt, Watchman, Forklift, gull) is drawn, its stars (and the gull's feathers) are lifted out: the pieces not joined to the body, at least 150 px, and up top except for the gull. Those pieces ride round a shared ring through where they sat, smaller and behind at the back. The Captain's picture has no stars, so he gets three drawn ones circling his cap; the title's scaled Captain is left to its own.
- 2026-11-11, build 220: charges run out (Chris: "I should be able to outrun him"). The Captain's charge stops after CRAB.reach = 96 px (a container and a half), or earlier, as before, once he's past Buck or Buck has left the catwalk. The Forklift's stops after FORK.reach = 160 px, or at the end of the catwalk if that's sooner; it used to always run to the end. Run the moment one winds up and you stay ahead: the rev gives Buck a head start of 32 frames against the Captain and 54 against the Forklift. Encyclopedia CAPTAIN and FORKLIFT updated, fasttest forklift() too.

## Moved to port-stacker (2026-11-11)
- Chris: the concept turned into the real game, so it moved from christopherlunardi/stack-style to christopherlunardi/port-stacker with a
  fresh history (one starting commit). Every mention of other games was taken out of the docs, code and Workshop text, and release.py now
  refuses a build that names one. The old repo stays up only until the Retroids have the new launcher (it offers UPDATE APP), then Chris
  makes it private or deletes it.
- Not copied: game/workshop/img/ and game/workshop/play/ (old Workshop rounds' pictures and play copies, 750 MB). They stay on the
  published Workshop artifact; a republish keeps files it isn't sent.
- The launcher's play log needs a new PLAYLOG_TOKEN secret here (fine-grained token, port-stacker only, Issues read/write) and a "Play log"
  issue #1; until then the app keeps its log on the device.
- 2026-11-11, build 221 (Chris: no other game named anywhere, not even consoles): the horn is called horns in the code now (p.horns, blowHorn, SFX.horn; it had an old name). Comments, notes and Workshop files no longer name other games or consoles (8-bit, old handheld, console start-up instead). The repo's history was started fresh from this state as one commit.
- 2026-11-11, build 222: horning an enemy who's already stunned starts his stun over, the full stunTime() (Chris). Once per blast (c.hit), with the stun sound; it isn't a new combo move or a new stun in the stats. Encyclopedia THE HORN says so; fasttest hornreach checks it.
- 2026-11-11, build 223: overtime keeps scaling forever (Chris: "it should keep scaling", no point where it all stops). The hard limits became soft ones (softUp / softDown in 04-levels.js), which keep moving more slowly but never stop:
  - **Walker speed:** past 1.25 it grows logarithmically (it used to stop at 1.3), and Buck follows at 60%.
  - **Guard charges:** ease off past 2.3x; they used to stop at difficulty 1.7.
  - **Respawns:** shrink 12% an overtime once under 60 frames (the old floor was 50), never below 12.
  - **The Watchman:** his cool-off and his turn warning shrink 10% an overtime past 60 and 14 frames.
  - **Revs:** past half length they keep shortening.
  - **The gull's rests:** keep shrinking the same way.
  - **Extra walkers:** one per overtime to 6, then one more each time the overtime doubles.
  - **Points:** already climbed without limit (time x shift, worth x (1 + 0.25 per overtime)).
  - **Unchanged up to OT2.** For example, OT5 3-5: Watchman 1.51, Buck 1.36, respawn 57 frames, 10 enemies. OT19: 2.04, 1.68, 12, 14.
  - **Bots:** elite bots from OT5 and OT9 still clear stages, at 2 to 8 lives each, with nothing stuck.

## The Retroid web app (2026-11-12, builds 223-224)
- The Retroids are moving from the Android launcher to an installed web app on GitHub Pages: https://christopherlunardi.github.io/port-stacker/
  (Chris: it's for the Retroids only; the phone link stays the main game). The Android app keeps working until Chris says to retire it.
- release.py ends by running game/tools/web.py, which builds web/ from dist/stack-style.html (manifest, service worker sw.js caching the
  build as portstacker-<build>, pwa.js, icons). The push to main deploys it (.github/workflows/pages.yml, Pages source "GitHub Actions").
- Installed, the page gets body.pwa: fullscreen, no on-screen pad. A new build downloads in the background and swaps in only at the title.
- Test: python3 -I game/tools/webtest.py OUTDIR (manifest, worker, offline boot with sound, update swap, screenshots).
- Retroid install: Chrome, the menu, "Install app" / "Add to home screen". If the option is missing, the Home app (Daijisho) may be in the
  way: set the stock launcher as Home for the install, then set it back (Chris changes device settings himself).

## Wide screens: container stacks at the sides (2026-11-17, build 224)
- Chris: on the Pocket 6 lives and horns should leave the bottom and live in the side room, nothing shown twice, and the sides filled in
  nicely. Round 1 (icon columns, rope boards, steel towers, moved badges) was rejected; round 2 was designed by Fable (Chris asked), and
  Chris picked D, Container stacks: four big containers end-on at each side on a quay, one per side with its doors open showing Buck (left)
  or the horn (right), the count stenciled on the one below (the next-life bar under Buck's count), the dock's name on the top ones.
  Tweaked: Buck and the horn smaller and kept inside their container when they pop. 10k-sides.js; drawSides() in 10h-hud.js's place.
- Only when the side room is at least 48 game px (sidesWide()); the 2S and phones keep the bottom badges. The score is only in the top bar.
- 2026-11-25, build 229: the stacks are part of the stage, in front, so they stay bright at night and in the storm (they used to be dimmed).

## Lives (2026-11-17 to 2026-11-25, builds 225-229)
- Chris's runs on the Pocket 6 went on and on (one 27-minute run to OT2 1-3 at 7.7M, 23 lives earned against 30 deaths): points per stage
  grow with the shift number as fast as the life gaps did, so a good player got about a life a stage forever, and banked a dozen spare
  lives in the main game. Chris didn't want a cap on lives, or a life per shift ("boring").
- Build 225: past 2 million (LIFE_OT) each gap's growth grows by 8% a life (LIFE_OT_K); whole 50s so the score shown is the score it takes.
- Build 228 (Chris's pick): **extra lives are delivered.** A full life bar makes the crane lower a crate somewhere on open catwalk, well
  away from Buck (the far half of the walkable spots, never on a container, a ladder end or a catwalk's end); it bursts into a little Buck
  with 1UP; grab it within 8 s (7 in overtime) or the crane takes it back and the life is gone. One at a time; others wait in G.lifeOwed and
  come down 75 frames into play; one still out when the ship is loaded comes back next stage. 06c-lifedrop.js. Lives also scarcer from the
  start: LIFE_FIRST 50,000 (was 30,000), LIFE_GROW 25,000 (was 20,000). The main game a bit harder, no speed changes: respawnDelay starts
  at 185 frames (was 220), Pratt's chase 0.86 (was 0.8).
- Build 229 (Chris: way clearer): bells when the bar fills (not the 1UP sound: it isn't yours yet) and "1UP ON ITS WAY"; when it comes down
  a falling whistle and a big ribbon across the top, EXTRA LIFE! GO GET IT, and a pink ping ring every second round it; grabbed: a fanfare,
  EXTRA LIFE! ribbon and pop, a burst of rings and stars; missed: a sigh and EXTRA LIFE MISSED.
- Open (offered, not done): only points earned in play fill the life bar, so the stage-clear card's bonuses (time, horns, no misses, ship
  loaded, times the shift) stop handing out lives between stages. Chris noticed many lives arrive from the card.

## Charges longer again (2026-11-25, build 229)
- Chris: the Captain's and the Forklift's sprints were too short. CRAB.reach 160 px (two and a half containers, was 96), FORK.reach 256
  (four containers, was 160); the Captain still stops once he's well past Buck, and after 140 px (was 90) if Buck has left his catwalk.

## Play data to the studio site (2026-11-23, build 226)
- Like Lexicon Signal: a one-time "Help tune the dock" card on the title (SURE, SEND IT / NO THANKS); Pause > OPTIONS > SEND PLAY DATA
  switches it. With yes, every play log event goes to https://idlelooping.com/api/stacker/ (api/stacker.js in the idleloopingwebsite repo),
  one row per event in the table stacker_events of the Neon project lexicon-plays (Lexicon's plays table is beside it). Anonymous: a
  random player id; owner = this device has the dev code. Events wait on the device until sent. Game side: 12b-share.js. On the claude.ai
  link the events still go to the artifact's database (and a no stops that too). Copies opened from a file never ask or send.
- Read it with the Neon connector (run_sql). Columns: pid, eid, owner, at, kind, sid, build, device, place (web, webapp, app, link), label,
  score, dev, data (the whole event).
- The pause menu was reorganized at the same time: RESUME, INFO, OPTIONS (sound, music, print look, play data), the update lines,
  RESTART GAME, QUIT TO TITLE.
- Ribbons always leave at least their own height of room either side of the words (Chris: words right against the ends looked terrible).

## The phone link's notch padding (2026-11-23, build 227)
- claude.ai started padding the page's :root by the phone's safe areas; our layout already pads by them, so the game sat far down the
  screen in the Claude app. The shell sets :root{padding:0!important}, like Lexicon Signal.
