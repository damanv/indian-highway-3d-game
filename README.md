# Indian Highway 3D

A 3D driving game set on an Indian highway. Dodge auto rickshaws, "HORN OK PLEASE" trucks, motorbikes, potholes and one very relaxed cow. It runs in the browser and was built with Claude and Three.js, using six prompts.

## ▶ [Play the live demo](https://dvtechedu.com/projects/indian-highway-3d-game-4yyvxc)

[![A red hatchback driving behind a colourful truck and an auto rickshaw, past a chai stall and a dhaba](images/indian-highway-3d.jpg)](https://dvtechedu.com/projects/indian-highway-3d-game-4yyvxc)

## Features

- Endless three-lane road with fields, trees, dhabas, chai stalls and electric poles
- Traffic that always leaves you a way through, with autos that change lane suddenly
- A cow that crosses the road, with a warning sign 2 seconds before. She is never hurt
- Potholes that shake the camera and halve your speed for a second
- +50 "Bach gaye!" bonus for a close overtake
- Difficulty that rises every 20 seconds, and a saved best score
- Touch controls for phones and tablets, in portrait and landscape
- Every model made from simple Three.js shapes, with no image or model files

## Controls

| Action | Keyboard | Touch screen |
|---|---|---|
| Change lane | ← and → | Left and right buttons |
| Speed up | ↑ | Automatic |
| Brake | ↓ | Brake button |
| Horn | H | Horn button |
| Mute | M, or the speaker button | Speaker button |

## Run it on your computer

1. Download this repository (**Code**, then **Download ZIP**) and unzip it.
2. Open `index.html` in a modern browser.

There is nothing to install. You need an internet connection, because Three.js r128 loads from cdnjs.

### Sound

The game takes its sounds from a separate file, `game-sounds.js`, which is not in this repository yet. Without it the game still runs, but silently. To turn sound on, put `game-sounds.js` in the same folder as `index.html`.

## Build it yourself with Claude

The game was built with six prompts. **[Get the free prompts at dvtechedu.com](https://dvtechedu.com/projects/indian-highway-3d-game-4yyvxc)**, then paste them into Claude one at a time, in order, in the same chat.

1. Build the highway
2. Add Indian traffic
3. Add a cow and potholes
4. Turn it into a full game
5. Make it work on phones
6. Add sound (needs `game-sounds.js`)

Your game will be similar to this one, not identical, because Claude's answer varies each time.

## Change the game

The main settings are at the top of the script in `index.html`:

| Setting | What it changes | Default |
|---|---|---|
| `MAX_KMH` | Top speed | 140 |
| `TOUCH_KMH` | Starting speed limit on touch screens | 90 |
| `MIN_GAP` | Clear road between groups of vehicles, in metres | 58 |
| `COW_WARNING` | Seconds of warning before the cow appears | 2 |
| `LEVEL_TIME` | Seconds between difficulty levels | 20 |

## Files

| File | What it is |
|---|---|
| `index.html` | The complete game |
| `images/indian-highway-3d.jpg` | Picture used in this README |

---

Made by **DV Tech Education** · [Website](https://dvtechedu.com) · [YouTube](https://youtube.com/@dv-tech-education)
