# Beneath Blackwood

**[Play in your browser ↗](https://raidgamer1309.github.io/beneath-blackwood/)** · First-person horror mystery · Single player · Desktop and touch

[![Beneath Blackwood title screen. A lit doorway rises above a flooded forest under an orange moon.](docs/screenshots/title.jpg)](https://raidgamer1309.github.io/beneath-blackwood/)

> “Six weeks missing, and he's still getting deliveries?”

Dr. Ilya Voss disappeared 42 days ago while searching for a cure. Tonight, someone signed for a delivery in his name. You have 800 bongs in your pocket, three months of unpaid rent, and an offer of ten million to bring back his research.

**A game by [Raid Ali Siddiqui](https://github.com/RaidGamer1309)** · Story, game design, art direction and testing

## From the last open supermarket to Blackwood Reserve

| Mercy Mart | Blackwood Road |
| --- | --- |
| ![The shopping list and stocked aisles under Mercy Mart's fluorescent lights](docs/screenshots/store.jpg) | ![The hunter's car on a wet road in the forest](docs/screenshots/drive.jpg) |
| **The lost gate** | **Eidolon Annex** |
| ![A wristwatch reads 04:00 at the jungle gate](docs/screenshots/gate.jpg) | ![A flashlight points down a stark white corridor beyond the ruins](docs/screenshots/annex.jpg) |

The opening shopping trip teaches you how to search a room. Each new contract moves all seven supplies, and the hints follow them. Later, the ladder and rope you bought help you trace a delivery from Voss’s house to his workplace.

At the reserve, the flashlight reveals symbols on the gate and traps underfoot. Field recordings lead you to missing fragments. By the time you reach the annex, you’ll have to decide when to spend your ammunition and when to risk getting close.

## Field update

Follow the trail of Dr. Voss, recover his research and escape Blackwood Reserve alive.

| Find all seven supplies | Park at each stop |
| --- | --- |
| ![Mercy Mart with a changing aisle list and live inventory](docs/screenshots/checklist.jpg) | ![The parking rectangle turns green when the car stops inside it](docs/screenshots/parking.jpg) |
| **Look around the passenger seat** | **Read the warning before the slam** |
| ![Looking across the front seats toward the driver](docs/screenshots/passenger.jpg) | ![Voss raises his arm and an amber ring appears on the floor](docs/screenshots/deflect.jpg) |

Drive to Mercy Mart, Voss’s house and the Eidolon office. Bring the car to a stop inside each amber bay. When it turns green, get out and walk to the lit door. Impacts dent the car and change the sound of the engine.

At Blackwood, a new contract shuffles the trail landmarks, their recorded directions and the traps between them. Time the generator needle to light the temple. In the annex, watch Voss’s arm. Deflect his ground slam to leave him open to a counterattack.

## Design and engineering

I wanted the player to discover the route to Blackwood. In an earlier version, the opening broadcast gave it away. I rewrote that lead and connected two playable locations with a dispatch number. The number changes between runs and travels with the player’s checkpoint.

| Challenge | Implementation |
| --- | --- |
| Keeping dialogue in sync | The game schedules speech through the Web Audio API. Captions follow the audio clock and use a separate timer when voices are disabled. |
| Rendering dense scenes | Three.js batches repeated objects such as supermarket products. A limited pool of lights follows the player, and adaptive resolution responds to frame time. |
| Keeping retries fair | Checkpoints preserve the shopping layout and dispatch code. The pre-fight save also remembers equipment and opened ammo caches. |
| Keeping clues accurate | Each landmark determines its recorder placement and spoken directions. A saved layout keeps them together on a retry. |
| Keeping the camera steady | The mouse handler filters isolated movement spikes while preserving deliberate turns. Driving and walking share the same filter. |
| Catching progression bugs | Playwright tests exercise the story route, puzzle interactions, collision boundaries, checkpoint recovery and both combat strategies. |

Built with **JavaScript, Three.js, WebGL 2, Blender and Vite**. I used ChatGPT and Codex for development assistance, OpenAI image generation for selected textures and news images, and Piper for synthesized dialogue.

## Play

Open the [live game](https://raidgamer1309.github.io/beneath-blackwood/) in a desktop browser with WebGL 2. Choose **New Game**, enter an optional callsign and accept the contract. Click inside the game to capture the mouse. Progress saves in the current browser.

On your first contract, look below the map for guidance. The shopping list is at the top right, with inventory below. **Continue** skips the introductory guidance. On touchscreens, use the stick to move, swipe to look and tap an object’s label to interact.

The game includes jump scares, sudden sounds and flashes. **Settings** lets you reduce flashing and camera shake. Captions stay on if you disable voices.

<details>
<summary><strong>Keyboard and mouse controls</strong></summary>

| Action | Control |
| --- | --- |
| Move and look | WASD · Mouse or arrow keys |
| Run or crouch | Shift · C or Ctrl |
| Interact, collect or get out when parked | E |
| Accelerate · Steer · Reverse · Brake | W · A and D · S · Space |
| Cycle chase, driver and passenger cameras | V |
| Flashlight · Watch · Field pack | F · T · I |
| Eat · Drink · Heal | 1 · 2 · 3 or H |
| Adjust archive channels | 4 · 5 · 6 |
| Deflect a ground slam | Alt |
| Switch weapon | B |
| Attack | Left click or Space |
| Skip cinematic | Space |
| Pause or resume | Esc or P |
| Return to checkpoint | R |

</details>

<details>
<summary><strong>Run the release locally</strong></summary>

This repository hosts the compiled GitHub Pages release. The game code and visual assets are bundled in `index.html`. Keep the `audio/` directory beside it. The development sources, Blender projects and test scripts are maintained separately.

With Git and Python 3 installed, run these commands and open [localhost:8000](http://localhost:8000/).

```sh
git clone https://github.com/RaidGamer1309/beneath-blackwood.git
cd beneath-blackwood
python -m http.server 8000 --bind 127.0.0.1
```

</details>

<details>
<summary><strong>Music and asset credits</strong></summary>

All three music tracks are from Pixabay.

| Scene | Track | Artist |
| --- | --- | --- |
| Main menu | [Horror Game Atmosphere](https://pixabay.com/music/horror-scene-horror-game-atmosphere-166948/) | Universfield |
| Final confrontation | [Intense Horror Game Ambience](https://pixabay.com/music/ambient-intense-horror-game-ambience-418842/) | 51604229 |
| Ending and credits | [Game - Game Music](https://pixabay.com/music/video-games-game-game-music-620132/) | Andrii Zaitsev |

The engine and ray gun use [Revving_2 by FreeCarSoundsGaming](https://freesound.org/people/FreeCarSoundsGaming/sounds/535040/) and [Plasma Rifle Gun Shots by synthy95](https://freesound.org/people/synthy95/sounds/331240/). Both are [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

Surface materials come from [Poly Haven](https://polyhaven.com/). Voice models are from [Piper Voices](https://huggingface.co/rhasspy/piper-voices). Typography uses Anton, Barlow Condensed and IBM Plex Mono via [Fontsource](https://fontsource.org/). The in-game credits link to individual assets and tools.

</details>
