# Shreyas games

Free, kid-friendly browser games, live at
**https://pranavadlinge.github.io/shreyas-games/**.

Everything here is plain static HTML: no build step and no server code.
Each game is one self-contained `index.html` in its own folder. The only thing
loaded from outside is the Fredoka font from Google Fonts. Without it the pages
fall back to a system font. Players need nothing but a web browser.

| Path | What it is |
|---|---|
| `index.html` | The games home page, a card for each game |
| `ridge-kart/index.html` | Ridge Kart, a hill-climb kart game |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Ridge Kart

Drive over bouncy hills on four tracks (Sunny meadow, Sunset canyon, Snowy peaks,
Moon jump). Fuel burns only while Gas is held. Coins come from pickups,
air time and flips, and they buy engine, suspension, tire and 4WD upgrades in the
garage. Music and sound effects are generated in the browser with Web Audio.

Progress (coins, upgrades, best distances, sound settings) is saved in the
player's own browser with `localStorage` under the key `ridge-kart-1`. Keep that
key, or convert old saves, so a player's progress survives updates. Progress
does not move between devices or browsers.

Controls: the green Gas pedal or the right arrow key to drive, the red Brake
pedal or the left arrow key to brake and reverse. In the air, Gas tips the kart
back and Brake tips it forward. P pauses.

## Run it locally

```bash
python3 -m http.server 5178 --bind 127.0.0.1
```

Then open http://localhost:5178/ and pick Ridge Kart.

## Publishing

GitHub Pages serves the `main` branch from the repository root. A push to
`main` goes live within a minute or two, so push when a change is meant to be
seen. Links between pages are relative (`ridge-kart/`), so they work both under
`/shreyas-games/` and on a custom domain.

## Adding a game

Put it in a new folder with its own `index.html`, then add a card for it to the
home page `index.html`.
