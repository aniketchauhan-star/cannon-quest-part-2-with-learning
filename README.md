<div align="center">

# 💥 Cannon Quest 2, with its learning section

**Learn to keep an equation balanced with Zippy first, then load operation orbs into a cannon, fire at
the equation, and free x from its cage.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)

<img src="art/start_screen/start_mockup.png" width="100%" alt="Cannon Quest title screen: the Cannon Quest logo above a wooden deck, with a teal and gold cannon on the left, a round Play button in the middle and a purple x locked in a golden cage on the right">

</div>

## About

This folder joins two games into one. **Zippy's Sneaky Swap** (Zippy's Crown Quest, Part 2) is the
learning section, and **Cannon Quest 2** is the game that follows it. The game opens on the learning
section's own start screen; tap its **Play** and the learning section plays first: crowns and gold bars
on a balance, then four word problems. When
it ends, x's question board says two lines, one after the other: *"We’ve balanced equations to collect
crowns."* and *"Now, let’s use what we’ve learned to free x!"*. Then the cannon game starts.

Cannon Quest is a 2D algebra game about solving linear equations with **x on both sides**. A purple
**x** is locked in a golden cage, and the cloud shows an equation such as **3x + 7 = 4x + 2**. The
player loads two operation orbs (−3x, −2, ×6, ÷3 …) into a cannon and fires. Each shot applies its
operation to **both whole sides** of the equation, and when x stands alone the cage bursts open. It
is designed for learners aged about 11–15. The learning goal: whatever you do to one side, you do to
the other; gather the x-terms on one side, the numbers on the other, then divide.

## Highlights

- **Six two-step rounds, all with x on both sides:** 5x = 3x + 8, 3x + 7 = 4x + 2, 12 − 2x = x,
  3(x + 2) = 2x (a bracket and a negative answer), x/2 = x − 3 (multiply by −2) and
  (x + 4)/3 = x/2 (clear the fractions with ×6)
- **Two orbs, one blast:** every round is played on the two-socket cannon. The player loads two
  orbs, in order 1 → 2, and one FIRE solves the equation (−3x, ÷2: 5x = 3x + 8 → 2x = 8 → x = 4);
  x alone on the right ("5 = x") swaps round to "x = 5"
- **Real algebra on screen.** Each orb splits into two identical terms that land on both sides,
  like terms join, cancelling terms vanish, and a bracket is multiplied out on screen. Exact
  fractions and negatives are used, and any route that frees x in the round's volleys is accepted
- **Orbs colour-coded by operation:** + orange, − cyan, × green, ÷ violet, with high-contrast labels
- **Gentle feedback.** A miss is never called "wrong". The first miss gets a retry, and a second
  miss shows the solution step by step
- **A big win moment.** The cage cracks slowly, x bursts out and dances, and the cloud explodes into
  puffs before the next equation forms
- **Spotlight tutorial** on the first screen (equation, cannon, orbs, tap −3x, tap ÷2, tap FIRE), with a
  hand to show each step and an idle hint after a few seconds
- **Recorded voice-over** with captions that appear word by word, plus recorded CC0 sound effects
  and background music
- **Game feel:** camera lean-ins, screen shake and cannon-blast particles, all built from GSAP
  timelines. Reduced-motion is supported, and slower devices automatically get fewer particles
- **Works offline** from `index.html`, with fonts and sound effects embedded. Every string is
  looked up by key, so the game is ready for translation (`?lan=xx`)

## The flow

1. **Start screen** (Zippy's Sneaky Swap, the learning section's own): its opening brings in Zippy,
   Grumble and the crown, then its wooden **Play** button. Tap it.
2. The **learning section** plays: Zippy's intro, three balances (B1–B3), four word problems (Q6–Q9) and
   the finale.
3. When the finale is over, the learning section fades out onto the empty deck. The question board says
   the two lines above, one by one, voiced from a recording (`recordings/3.mp3`).
4. The **cannon game** starts as before: the welcome line, the scene builds, the spotlight tutorial,
   then six rounds.

The end screen has three buttons. **Play again** starts the next cannon game straight away.
**Replay** plays the whole game again from the beginning: Zippy's start screen, the learning section,
the two lines, then the cannon game with its tutorial. **Home** opens the Cannon Quest 2 start screen,
whose **Play** goes straight to the cannon game. That start screen is also what shows if the `learning/`
folder is missing.

| Shortcut | What it does |
|---|---|
| `?sound=0`, `?lan=xx` | Passed on to the learning section (see [learning/README.md](learning/README.md)) |

There are no testing shortcuts and no buttons in the corners (asked 17 Dec 2026): `?learn=0`,
chapter links such as `#Q6` and `?qa=1` are gone, so the game always starts at the learning
section's intro and plays in order.

## How to play

1. Press **Play** on Zippy's start screen, play through the learning section, then read the equation on
   the cloud.
2. Tap or drag two orbs from the tray into the cannon's two sockets. They fire in order, 1 then 2.
3. Tap **FIRE**. Each orb's operation is applied to both sides of the equation in turn.
4. Get **x** alone to free it from the cage. After six rounds, the quest is complete.

Keyboard: `1`–`8` load an orb, `Backspace` removes the last one, `Enter` fires. In the learning
section, `Esc` pauses it.

## Tech stack

- **HTML5, CSS3 and vanilla JavaScript**, written as source files in `src/` and joined by `build.sh`
- **GSAP 3.15.0**, bundled locally in `libs/` for all animation
- **Web Audio** playback of Opus (`.webm`) sound effects, music and voice clips
- **WebP** sprites and a key-based i18n layer (`js/i18n.js`, `locales/locales.json`)
- **The learning section** runs in a frame over the page (`#learn`, `src/38_learn.js`) and talks to
  the cannon game with `postMessage`. It is its own vanilla JavaScript game, with no build step, its
  motion on the Web Animations API, its own MP3 voice clips, and Opus (`.webm`) music and sound effects
- **Tooling:** Node.js for the build, and Python (Pillow, NumPy, SciPy, OpenCV) with FFmpeg for
  cutting art, voice clips and music

## Run locally

In this folder, run:

```bash
npx serve .
```

Then open the address it prints, or simply double-click `index.html`. The game is already built.
After editing anything in `src/` or `locales/locales.json`, rebuild with:

```bash
./build.sh
```

The learning section (`learning/`) has no build step: edit it in place (see
[learning/README.md](learning/README.md)).

## Project structure

```
cannon quest part 2 with learning/
├── index.html      # the built game page (open this to play)
├── learning/       # the learning section, Zippy's Sneaky Swap: its own game, played first in a frame
├── js/             # built game script, embedded sound effects, i18n helper
├── libs/           # GSAP, bundled locally
├── locales/        # every on-screen and spoken line, by key (English)
├── assets/         # sprites (WebP), sound effects, music, voice clips and fonts
├── src/            # game source; build.sh joins it into index.html and js/script.js
├── tools/          # scripts that cut sprites, voice clips and the music loop
├── art/            # source art sheets and mockups (not loaded by the game)
├── docs/           # voice-over scripts, the text dialogue, design review notes, developer notes
├── recordings/     # the voice recordings the clips are cut from (not loaded by the game)
├── build.sh        # rebuilds the game from src/ and locales/
└── CREDITS.md      # music, sound effect, font and library credits
```

For the full behaviour of every screen, editing tables and asset pipelines, see
[docs/DEVELOPER-NOTES.md](docs/DEVELOPER-NOTES.md). The design review and what changed for each
point are in [docs/DESIGN_REVIEW.md](docs/DESIGN_REVIEW.md).

## Credits

- Design & development: **Aniket Chauhan**, UI/UX Designer & Developer
- Design review feedback: Karan
- Music: "War on Water: Chapter 1" by yd (CC0), mixed with CC0 nature and cannon recordings by
  Joseph Sardin (BigSoundBank)
- Sound effects: CC0 and public-domain recordings from Kenney, rubberduck, BigSoundBank and
  Wikimedia Commons
- Fonts: Poppins and Trig Text (SIL Open Font License), Swifty Math (GUST Font License)
- Animation: GSAP by GreenSock

Full sources and licences are listed in [CREDITS.md](CREDITS.md). The learning section's credits
are in [learning/README.md](learning/README.md).
