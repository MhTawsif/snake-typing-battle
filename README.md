# Snake Typing Battle

A kid-friendly **rail-shooter typing game** that runs entirely in the browser.
Silly, goofy snakes ride their rails down the track toward the hero, and every
snake carries a word. Type the word correctly and the hero's blaster zaps the
snake in a burst of stars. Finish all five levels to become a Master Typer!

![Gameplay screenshot](screenshot.png)

**Built for [poidh bounty #1573](https://poidh.xyz/base/bounty/1573)** —
"Build a snake battle typing game for kids" (posted by kenny).

## How to play

1. Press **Start Playing**.
2. Look at the word bubble on a snake and type its letters one by one.
   - Correct letters fire the blaster and light up green in the bubble.
   - The snake you are typing is ringed in gold; typing the first letter of a
     lower (more dangerous) snake switches your target to it.
   - A wrong key just wiggles the screen and plays a soft boop. No harsh
     punishment, ever.
3. Finish a whole word to zap the snake and earn points. Long streaks earn
   combo multipliers (up to x5).
4. If a snake slides past the dashed line it tickles the hero and costs one
   heart. You have 3 hearts.
5. Clear all 5 levels to win, then keep going in Endless mode if you like.

**Progression:** Level 1 starts with single letters and tiny words
(`a`, `cat`, `sun`, `egg`). Every level adds longer words and faster snakes,
up to 7-9 letter words like `rainbow`, `dolphin` and `elephant` in Level 5.

**Controls:** your keyboard, or the on-screen keyboard that appears on touch
devices. `M` mutes the sound, `P` pauses.

## How to run it

No build step, no dependencies, no server needed:

- Just open `index.html` in any modern browser, or
- serve the folder with any static host, e.g. `npx serve .` or
  `python3 -m http.server`, or drop the folder on GitHub Pages / Netlify /
  Vercel.

The game works fully offline. Everything (art, animation, sound) is generated
in code: there are no image or audio assets to load.

## Tech

- A single self-contained `index.html` (HTML + CSS + vanilla JavaScript).
- Rendering on a `<canvas>`: snakes, hero bot, scenery, particles and beams
  are all drawn with canvas paths at runtime.
- Sound is tiny WebAudio bleeps synthesized in code (with a mute button).
- `og-image.png` (1200x630) is the Open Graph share image; the game page
  references it via `og:image` meta tags, as the bounty asked.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The complete game |
| `screenshot.png` | Mid-gameplay screenshot |
| `og-image.png` | Open Graph image referencing the poidh bounty |
| `LICENSE` | MIT license |

## License

MIT — see [LICENSE](LICENSE). Fork it, remix it, teach with it.
