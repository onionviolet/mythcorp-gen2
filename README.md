# MYTHCORP

My personal site, [mythcorp.org](https://mythcorp.org). It's half portfolio, half art installation. **Most of it is locked right now.** The public only gets the front page and one paper.

![The front page: an ASCII-rendered spectre, a live readout and the Work In Progress title](docs/assets/installation.png)

## Huh?

I wanted a personal site that doesn't look like every other personal site. No hero banner with three feature cards. Instead you land in a "holding installation": a 3D specimen drawn in ASCII, a fluid you can stir with your cursor, and a readout that reports real values (the time in Chicago, where the sun is, how much you're moving).

Behind the lock there's more: four full themes, a 3D lab, interactive walkthroughs of how the site is built, and a back room of half-finished sketches I keep on purpose.

## The fun parts

On the live front page:

- **The ASCII fluid.** The background is a little fluid sim rendered as characters. Move your cursor and it swirls, and the title type erodes into it so you can see through the letters.
- **The specimen watches you.** The 3D model turns its head to follow your pointer, then goes back to its turntable when you leave it alone.
- **A real sky.** The model is lit by where the sun actually is over Chicago right now. Your own sun sets the horizon line. The server only hands back a rounded sun position and your timezone, and it never returns or logs your location.
- **Drag the horizon** to scrub time forward or back a whole day. It eases home when you let go.
- **There's a cat.** It follows your cursor around, and once per visit it walks over to the horizon and nudges the clock itself.
- **Press and hold** and everything gathers toward the specimen.
- **Four rooms.** Installation, a Tour of locked projects, Let Go (the words fall and you can throw them), and a console with real commands (`help`, `ls`, `open`, `rooms`...).
- **Hidden stuff.** Add `?ledger=1` and the readout starts counting which of eight hidden behaviours you've found. It's stored in your browser and never sent anywhere.

The one open page, [the AI cybercrime paper](https://mythcorp.org/wc/papers/ai-cybercrime):

- Written like AI 2027: evidence first, then a dated scenario with two endings.
- A slider for how fast AI task length doubles, which redraws the forecast.
- Both endings are presets of one backlog model (do bugs get found faster than they get fixed?), so you can see what would have to change.
- A dated amendments log for when the evidence moved and the claims changed with it.

Behind the lock (run it locally to see these):

- **Four themes that are actually different.** Cyberpunk, luxury, paper and plain each change the corners, shadows, motion and interaction, not just the colors.
- `/experience`: a 3D simulation lab, including a Universe 25 mode.
- `/wc/learn`: walkthroughs of how the site works, where the demos run the real components.
- `/wc/lab/canvas`: a bench for every canvas effect, with live props on sliders.
- `/og`: the back room. Rough sketches with a draft banner on them, rough on purpose.

## How?

Next.js 15 and React 19, with Three.js through react-three-fiber for the 3D, GSAP for animation and Tailwind v4. It runs on Cloudflare Workers via OpenNext. The ASCII fluid and the sun math are hand-written, no libraries.

## Run it

You need Node 22.

```bash
npm ci
NEXT_PUBLIC_SITE_UNLOCK=1 npm run dev
```

Open http://localhost:3000. Leave off `NEXT_PUBLIC_SITE_UNLOCK=1` to get the locked version the public sees.

Useful URL flags on the front page: `?scene=Signal` (or `Suspension`, `Drift`, `Surface`), `?sun=dusk` (or `dawn`, `noon`, `night`), `?room=console`.

Before committing:

```bash
npm run check        # lint, text rules, unit tests, build, types
npx playwright install chromium   # once
npm run test:smoke   # browser checks
```

## Jank

- A few canvas effects need a Chrome origin trial that only covers mythcorp.org, so they sit still on localhost.
- `/og/orbit` breaks on phones, and the 3D lab has no low-power mode yet.
- Deploys are stuck until I pick between an OpenNext flag and a Next 16 upgrade.

## Working on it

Read [STATUS.md](STATUS.md) for where things stand, [MAP.md](MAP.md) for where the code lives, [DESIGN.md](DESIGN.md) for taste, and [CLAUDE.md](CLAUDE.md) for the rules. `npm run check` stays green and nothing goes straight to `main`.

## License

None. It's public so I can build it from any machine, not so you can reuse it. My code, writing and designs stay mine.

Borrowed bits keep their own licenses: the canvas effects in `src/app/components/canvasui/` come from [Canvas UI](https://github.com/DavidHDev/canvas-ui) (MIT + Commons Clause), Geist Mono is under the OFL, and `/fmhy` is a snapshot of [fmhy/edit](https://github.com/fmhy/edit).
