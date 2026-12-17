<div align="center">

# 👑 Zippy's Sneaky Swap

*Zippy's Crown Quest, Part 2*

**Class 8 linear equations with the variable on both sides, on a balance scale and then in word problems.**

[![Live demo](https://img.shields.io/badge/▶_Play-live_demo-00C7B7?style=for-the-badge)](https://crown-quest-ten.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)

<img src="assets/title/logo.webp" width="70%" alt="Zippy's Sneaky Swap title sign: a wooden board with leaves and golden lettering">

<img src="assets/title/zippy.webp" height="150" alt="Zippy the monkey, mid-swing">
&nbsp;&nbsp;
<img src="assets/title/crown.webp" height="110" alt="The golden crown">
&nbsp;&nbsp;
<img src="assets/title/grumble.webp" height="150" alt="Grumble, the purple monster who guards the treasure">

</div>

## About

Zippy's Crown Quest is a story-led browser game that teaches **linear equations in one
variable** to Class 8 learners (ages 12–14). In Part 2 the guardian's treasure room is full of
crowns, and he only allows fair swaps: Zippy the monkey may take a crown only by giving a gold
bar of exactly its mass. If the balance tips, an alarm wakes Grumble, the sleepy monster who
guards the treasure. Now there are crowns on **both** pans, so the balance becomes an equation
with x on both sides, solved by doing the same to both sides; then more crowns are won with word
problems: two delivery carts that charge differently, Zippy's target game in the castle, a treasure
chest locked with a secret number, and a race between two runners by the castle wall, each turned
into an equation and solved.

## Highlights

- **Three balances, then four word problems.** Balance 1 (3x + 2 = x + 10) and Balance 2
  (4x + 3 = 2x + 11) are worked through on the balance, step by step, and checked by putting x back
  in; in Balance 3 (3x + 2 = x + 12) the child tries any bar and checks it. Then x on both sides,
  brackets, fractions and decimals, each in a word problem
- **A balance that really weighs things.** Pans tip by the mass on them. The child taps the same
  crowns or coins off one pan (the balance tips) and then the other (it is level again), and each step
  is written beside the balance as it happens, its right side once the right pan's are off; the
  crowns and coins stand in neat rows, easy to count
- **Choose boxes.** A blank in the working is a box: tapped, its answers drop out under it as
  golden tiles, and the child drags (or taps) one in. Wrong answers shake and are struck out; after
  two misses the right one glows
- **A word problem.** In a castle, two delivery carts charge differently (Cart A: 9 coins and 2 a box;
  Cart B: 3 coins and 5 a box). The child picks the equation that says both cost the same
  (2x + 9 = 5x + 3), then how many boxes make it true, and each cart's charge for 2 boxes checks it
- **Zippy's target game.** Three rounds of x + 2 points each score the same as a final score of
  x + 14. The child picks the equation 3(x + 2) = x + 14, then x = 4, and Zippy's arrow flies into
  the bullseye
- **The locked treasure chest.** Two clues give the same result: subtract 1 from the number, then
  divide by 3; add 3 to it, then divide by 5. The child picks the equation (x − 1)/3 = (x + 3)/5,
  then x = 7, and the 7 flies into the padlock: the chest opens
- **The castle race.** Runner A starts 1.2 km ahead and runs 0.5 km an hour; Runner B starts 2.4 km
  ahead and runs 0.2 km an hour. The child picks the equation 0.5x + 1.2 = 0.2x + 2.4, then x = 4,
  and the race is run, a clock counting the hours and the track sliding by, until both
  reach the finish line together, under the finish flag that stands still at the right
- **Help when it is needed.** In every word problem, x is asked for once the equation is made, a
  first try (asked 2026-12-17: Q8 and Q9 had gone straight to solving it together). A wrong first
  answer is worked through together ("Let's solve it together."), a row at a time,
  one operation on both sides per step (the x term first, then the number), the whole working in view
  at one size; a wrong equation is built in a small calculation panel under each card, an instruction
  over its expression: on the carts from each cart's total, one row at a time;
  in the target game from the 3 rounds, (x + 2) + (x + 2) + (x + 2) = 3(x + 2), and the final score;
  at the chest each clue is written as a fraction, and the two fractions make the equation;
  in the race each runner's distance, from its speed and its head start
- **The learning in focus.** Each word problem's story is told in its scene (the castle, the
  treasure room, the race track); as the facts come, the scene fades to dark, so the cards, the
  equation, its help and its working have the screen to themselves; the scene comes back for the
  ending, where it plays its part
- **Nothing in the way.** No buttons sit in the corners, and nothing skips a line or jumps ahead: the
  story plays in order from the intro (asked 2026-12-17). Esc pauses the game
- **Runs anywhere.** Works offline from `index.html`, keeps a 16:9 stage on any screen, installs
  full screen on tablets, and supports reduced motion and a light mode for slow devices

## How to play

1. Press **Play** on the title screen and meet the crowns, Zippy and Grumble. (On the title screen, tap Zippy,
   Grumble or the crown to hear them.)
2. Solve the first two balances step by step: tap the crowns and coins off the pans, choose what
   goes in each blank, check the answer, then give Zippy the 4-unit bar and he swaps it for a crown.
3. On Balance 3, give Zippy any bar and work out each side with it: if the balance stays level he
   swaps it; if it tips, try another value.
4. Help Zippy pick a delivery cart: choose the equation that says both carts cost the same, then the
   number of boxes that makes it true. Tap **Next**.
5. Play Zippy's target game: choose the equation that says the 3 rounds score as much as the final
   score, then x. Tap **Next**.
6. Open the treasure chest: choose the equation the two clues make, then the secret number x. Tap
   **Next**.
7. Watch the castle race: choose the equation for when both runners have gone as far, then x, the
   hours they run. Tap **Next**.
8. Watch Zippy dance in the finale.

## Tech stack

- **HTML5, CSS3 and vanilla JavaScript** with no framework and no build step
- **Web Audio API** plays the recorded music and sound effects; the browser's speech synthesis as a fallback
  for any line without a clip
- **Music, ambience and sound effects** as Opus in WebM (`assets/audio/<name>.webm`), made from the MP3s
  on 16 Dec 2026 to shrink the download: 3.2 MB became 2.2 MB, with every band of each sound within
  1 dB of its MP3 and the music's and jungle's loop points in the same place. One short effect stays
  MP3 (`balance-clang`): at the same quality its Opus copy came out bigger. A new recording made as an
  MP3 is converted the same way, then named in `js/content.js` (`audio`). An effect or the ambience:
  `ffmpeg -i in.mp3 -map_metadata -1 -c:a libopus -b:a 40k -vbr on -application lowdelay out.webm`.
  Keep `lowdelay`: it makes Opus use its music mode from the first sample. Without it, Opus starts
  in its speech mode, which dulls a short effect's 2–10 kHz by 2–3 dB and made the jungle's first
  3.5 s (where its loop starts again) 2 dB quieter. The stereo music:
  `-b:a 56k -vbr on -application audio` (it comes out at about 77 kbps, like the cannon game's
  `battle.webm`)
- **Pictures** as WebP. On 16 Dec 2026 most were re-encoded at the lowest quality (75 to 90) that looks the
  same as before (SSIM 0.995 or more, no 32 px patch under 0.98, transparency untouched), to shrink the download
- **Every word by key** in `locales/locales.json` (English only so far; `?lan=` picks a language),
  read with `T('key')` (`js/i18n.js`)
- **Voice-over** as one MP3 clip per line, named by its key (`assets/vo/en/<key>.mp3`)
- **Motion** on the browser's Web Animations API, not GSAP (see *Exceptions* below)
- **WebP** images, with fonts embedded in `styles.css` so the game works offline
- **Web app manifest** for full-screen, landscape launch from a home screen

## Run locally

In this folder the game is the learning section of **Cannon Quest 2**: open the top folder's
`index.html`, and this game's title screen is the first screen; tap its Play and it plays first (see
*In Cannon Quest 2* below). It still runs on its
own too: double-click `learning/index.html`, or serve this folder and open the address it prints:

```bash
npx serve .
```

| Shortcut | What it does |
|---|---|
| `?sound=0` | No sound at all (for automated tests) |
| `?lan=hi` | Play in that language, once `locales/locales.json` has it (English only so far) |
| Esc | Pause, with Music, Sound effects, Voice and Reduced motion switches (the voice holds mid-line and goes on from there) |

The testing shortcuts are gone (asked 2026-12-17, "remove dev tools"): no chapter links
(`index.html#B2`), no `?qa=1`, no chapter list in the pause menu, and → or PageDown no longer skip a
line. The game only plays from the start, in order.

## In Cannon Quest 2

Since 16 Dec 2026 this game is also the learning section that plays before Cannon Quest 2's cannon
game. The cannon game's page opens it in a frame as `learning/index.html?embed=1` (`src/38_learn.js`
in the top folder), and in that mode (`CQ.embed` in `js/main.js`):

- Its title screen is the first screen of Cannon Quest 2 (asked 16 Dec 2026: "In starting, I want
  learning section start screen"). The cannon game's page shows the frame at once, and the game boots
  as it does on its own: its loading screen, then its title screen and its opening.
- Its Play tells the cannon game at once, inside the tap (`CQ.embed.play()`: it calls `CQHost.play()`
  in the page where the browser allows it, one origin, and says `play` as a message too), so the cannon
  game can open its own sound in that same tap. Then the story begins as ever, at the intro, with a fresh
  start every time (no saved progress, no "seen" hints carried over). Embedded, it doesn't ask for full screen.
- At the end of its finale, where Play again would come, it stops its music and ambience and tells the
  cannon game it is done (`activities.js`). The cannon game then fades it out, and its question board
  says "We’ve balanced equations to collect crowns." and "Now, let’s use what we’ve learned to free x!".
- The messages, all to the cannon game: `{ cq: 'here' | 'hello' | 'play' | 'done' }`. `here` comes from
  a small script at the top of `index.html` as soon as the page starts to load, so the cannon game can
  tell this game from an error page (if the folder is missing, it shows its own start screen instead).
  `hello` comes from `js/main.js` once the game's scripts have run. The cannon game checks each message
  comes from its frame.

Opened on its own (without `?embed=1`), the game is exactly as before.

## Project structure

```
crown-quest/
├── index.html            # page shell and script order
├── styles.css            # all styling, with the fonts embedded
├── p2.css                # the styles of what Part 2 adds
├── chest.css             # the treasure chest's own styles (Q8)
├── race.css              # the castle race's own styles (Q9)
├── manifest.webmanifest  # full-screen, landscape install on phones and tablets
├── locales/
│   ├── locales.json      # every word the game shows or says, by key (edit here)
│   └── locales.js        # the same, for the game opened from disk (made by tools/gen_locales.py)
├── tools/
│   ├── gen_locales.py    # locales.json → locales.js, and checks every language has English's keys
│   └── clear_background.py  # the scene behind the balance uncluttered: no mountains, no far trees, one cloud
├── js/
│   ├── i18n.js           # T('key'), the language (?lan=) and each line's voice clip
│   ├── content.js        # every balance, word problem and answer, and which words each part shows
│   ├── flow.js           # the story: intro, the three balances, finale
│   ├── part2.js          # the Choose box of a blank
│   ├── carts.js          # Q6, the delivery carts: a word problem made into an equation and solved
│   ├── targets.js        # Q7, Zippy's target game: 3 rounds and a final score, 3(x + 2) = x + 14
│   ├── chest.js          # Q8, the locked treasure chest: two clues, (x − 1)/3 = (x + 3)/5
│   ├── race.js           # Q9, the castle race: two runners, 0.5x + 1.2 = 0.2x + 2.4, and the race run
│   ├── engine.js         # stage scaling, tweens, camera, dragging, pause, save
│   ├── world.js          # jungle layers, Zippy, Grumble, the balance, gold bars
│   ├── ui.js             # captions, hints, the pause menu, the balances' working
│   ├── activities.js     # the side view, rows written in, the finale
│   ├── tiles.js          # the answer tiles of a Choose box
│   ├── audio.js / voice.js / vo_lines.js   # sound, voice playback and word timings
│   └── main.js           # loading and the animated title screen
├── docs/                 # every voice line to record: VO_RECORD_ALL.txt, vo_batch.csv (the studio's batch), vo_map.csv (clip → line)
└── assets/               # WebP art, music and sound effects (audio/, Opus .webm, one MP3), voice clips (vo/<language>/, MP3); carts/: Q6's castle, carts and treasure box; targets/: Q7's target, arrow and trophy; chest/: Q8's treasure room, chest, padlock, clue scrolls and Zippy's poses; race/: Q9's track, the two runners' poses, the banner and the finish flag; zippy/pose-*.webp: Zippy talking, thinking, pointing and cheering (Q6, Q7, Q9)
```

Every word lives in `locales/locales.json` and every number in `js/content.js`, so they can be changed
without touching the game logic. After editing `locales.json`, run `python3 tools/gen_locales.py`, so
that the game opened from disk reads the same words. Every voice line is recorded in one woman's voice
(Aamir's studio, Female Teacher), one clip per line as `assets/vo/en/<key>.mp3`, with its word timings
in `js/vo_lines.js`. A line said in more than one place has one clip, under the key that says it first;
the game finds a clip by the line's words. The 107 clips (2026-12-16) were cut from one recording of
every line read in order: a speech recogniser (Whisper small) found each line's words, each cut is in
the pause between two lines, and the recording was brought up 1.5 dB to Part 1's loudness (−18.7 LUFS)
with a limiter. A line whose words change has no clip until it is recorded again; until then the
device's own voice reads it: a woman's where the device has one, Indian English first. How the lines
are recorded, and the tools that make the clips, sounds and timings, are in Part 1's folder:
`crown quest/docs/VOICEOVER.md` and `crown quest/tools/` (`vo_studio.mjs` drives the studio). Comments
in the code that name `docs/` or `tools/` mean that folder; a few name tools that are only in the
Crown Quest Part 2 project's git history (`git show da54eb3^:<path>` there: this copy has no git
history).

## Exceptions

- **No GSAP.** The project's animation rules ask for GSAP, bundled locally. Part 2 keeps the browser's
  own Web Animations API instead (decided in the QA of 2026-12-08), and follows the rest of those rules:
  only `transform` and `opacity` move, motion is time-based, things ease out as they come in and ease in
  as they leave, reduced motion is honoured, and animations are cleaned up when a screen ends.
- **No Skip, no buttons in the corners.** The animation rules also ask for a Skip button. The user asked
  for none (2026-12-17: "remove this skip button no need skip and remove these buttons and skip and
  other 2 corner from all game whole game"), as the cannon game did on 26 Nov 2026. So there is no
  Skip, no screens list, no replay button and no Back or Next at the top, and no key skips a line: the
  story plays through, and Esc still pauses it. The one Next left is the one at the bottom right after
  each word problem is won (asked 2026-11-23). The step engine that drove Back and Next (`CQ.beats`,
  `CQ.ff`) is still in the code, unused.
- **Word cues.** Each line's marks come as the voice says certain words of it (`glowOn`, `rowOn` and the
  rest, in `js/content.js` and `js/flow.js`). Those words are English pieces of the lines. A translation
  needs them in its own words too: a piece that isn't found in its line comes as the line begins.

## Credits

- Design & development: **Aniket Chauhan**, UI/UX Designer & Developer
- Design review feedback: Karan
- Sound effects and the jungle ambience are cut from recordings, most of them Freesound CC0
  (public domain) clips
- The music and its chimes are played on the recordings of a chamber orchestra,
  [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE) (CC0, public domain)
- Fonts: Baloo 2 (SIL Open Font License) and Swifty Math for the x, based on Latin Modern Math
  (GUST Font License, see `assets/fonts/GUST-FONT-LICENSE.txt`)
