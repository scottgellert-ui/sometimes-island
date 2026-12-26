# Sometimes Island

A 3D anime sailing adventure for iPad and phone that runs in Safari. Gran left you a leaking rowboat, a rude pelican and forty years of notes about an island nobody can agree on. It's getting slower. Somebody has to go.

This is the first sea. More are planned.

## Play it

It is plain HTML and JavaScript, with nothing to build. The game loads its own files, so open it from a web address and not by double-clicking `index.html`.

- **GitHub Pages:** Settings, Pages, Deploy from a branch, `main`, `/ (root)`. The game is then at `https://<your-name>.github.io/sometimes-island/`.
- **On a computer:** run `python3 -m http.server` in this folder and open `http://localhost:8000`.

## Controls

| | Touch | Keyboard |
|---|---|---|
| Walk or sail | Drag on the left side | WASD or arrows |
| Look | Drag on the right side | Drag the mouse |
| Talk, dig, get in, bail | The big burst button | E, Space or Enter |
| Whack | The pink burst button | F or J |
| Satchel | Top right | Escape |

The game saves when you step on or off the boat, on that device only.

## What is where

| File | What it does |
|---|---|
| `story.js` | Everything people say, and what happens when |
| `game.js` | Sailing, walking, fights, food, shops, menus |
| `places.js` | The islands and what is on them |
| `world.js` | Land, sea, sky, weather, buildings |
| `cast.js` | People, faces, clothes, weapons, Colin |
| `toon.js` | The ink-and-paint look |
| `ui.js`, `ui.css` | Speech balloons, buttons, pages |
| `sfx.js` | Sound effects and playing the songs |
| `m_*.mp3` | The songs |

## Credits

[three.js](https://threejs.org) (MIT). Fonts: Reggae One, Shantell Sans and Mansalva (SIL Open Font License). The songs are original, played on instruments from GeneralUser GS by S. Christian Collins.
