# games_vebixautomation

Free, kid-friendly browser games for **games.vebixautomation.com**.

Everything here is plain static HTML: no build step, no Node app, no server code.
Each game is one self-contained `index.html` in its own folder. The only thing
loaded from outside is the Fredoka font from Google Fonts. Without it the pages
fall back to a system font.

| Path | What it is |
|---|---|
| `index.html` | The games home page, a card for each game |
| `ridge-kart/index.html` | Ridge Kart, a hill-climb kart game |

## Ridge Kart

Drive over bouncy hills on four tracks (Sunny meadow, Sunset canyon, Snowy peaks,
Moon jump). Fuel burns only while Gas is held. Coins come from pickups,
air time and flips, and they buy engine, suspension, tire and 4WD upgrades in the
garage. Music and sound effects are generated in the browser with Web Audio.

Progress (coins, upgrades, best distances, sound settings) is saved in the
player's own browser with `localStorage` under the key `ridge-kart-1`. Keep that
key, or convert old saves, so a player's progress survives updates.

Controls: the green Gas pedal or the right arrow key to drive, the red Brake
pedal or the left arrow key to brake and reverse. In the air, Gas tips the kart
back and Brake tips it forward. P pauses.

## Run it locally

```bash
python3 -m http.server 5178 --bind 127.0.0.1
```

Then open http://localhost:5178/ and pick Ridge Kart. The Claude desktop app
can also start it from `.claude/launch.json`.

## Deploy (Hostinger)

1. In hPanel, go to **Domains → Subdomains** and create `games` for
   vebixautomation.com. Hostinger gives it its own folder.
2. In that subdomain's **Advanced → Git**, connect this repository on branch
   `main`, with the subdomain's folder as the install path. Each push to `main`
   then goes live. You can also upload the files by hand instead.
3. Check https://games.vebixautomation.com/ and
   https://games.vebixautomation.com/ridge-kart/.

A push to `main` is a deployment once Git deploy is connected, so push when a
change is meant to go live.

## Adding a game

Put it in a new folder with its own `index.html`, then add a card for it to the
home page `index.html`.
