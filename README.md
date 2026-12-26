# Punch the Sea

A 3D anime sailing adventure for iPad and phone that runs in Safari. Gran left you a leaking rowboat, a rude pelican and forty years of notes about an island nobody can agree on. It's getting slower. Somebody has to go.

Ten captains stand between you and best pirate in the land. Comb beaches and wrecks for ship parts, turn a rowboat into a galleon, and beat the names on the board. Once you have a title, people come to take it. When the gold bar is full, punch the sea and it punches them.

The weather changes how the sea behaves: wind for big jumps, fog, rain, thunder, snow and glowing nights.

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
| Whack, or fire the cannons at sea | The pink burst button | F or J |
| Leap at sea, roll on land | The pale burst button | Shift, Q or K |
| Punch the sea | Fire, when the gold bar is full | F or J |
| Fish | Stop the boat or stand by the water, then the blue burst button. Hold to reel | F, hold to reel |
| Satchel | Top right | Escape |

Look speed is in the satchel, under Rest.

The game saves when you step on or off the boat, on that device only.

## What is where

| File | What it does |
|---|---|
| `story.js` | Everything people say, and what happens when |
| `game.js` | Sailing, walking, fights, food, shops, menus |
| `pirate.js` | Loot, ship building, rival captains, sea fights |
| `saga.js` | What each captain knows, and the ending |
| `fun.js` | Weather, waves, wreckage, leaps, the big punch, rings, smugglers |
| `fish.js` | Fishing, the 24 kinds of fish, the fish book |
| `garb.js` | Belts, braid, jewellery and tattoos |
| `places.js` | The islands and what is on them |
| `world.js` | Land, sea, sky, weather, buildings |
| `cast.js` | People, faces, clothes, weapons, Colin |
| `toon.js` | The painted look, light and film colour |
| `art.js` | Brush strokes, menus and item pictures |
| `ui.js`, `ui.css` | Speech balloons, buttons, pages |
| `sfx.js` | Sound effects and playing the songs |
| `m_*.mp3` | The songs |

## Credits

[three.js](https://threejs.org) (MIT). Fonts: redrawn from Kaisei Tokumin and Yuji Boku (SIL Open Font License). The songs are original, played on instruments from GeneralUser GS by S. Christian Collins.
