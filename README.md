# NEON TIDE: San Verano

An open-world GTA-style coastal city sandbox built autonomously in ~10 hours using **MiniMax M4** with **Godot 4.7** (Forward+, Jolt Physics) and **Blender**.

Drive, fly, sail, and explore **San Verano** — two islands connected by a bridge, with a downtown skyline, waterfront promenade, night fireworks, airport with drivable planes & helicopter, marina with boats, Ferris wheel, monorail, day/night cycle, dynamic weather, weapons, pedestrians, traffic, and a 5-star police wanted system. Every 3D model is procedurally generated via the Blender scripts in `tools/blender`, and every texture and sound effect is synthesized by the Python scripts in `tools`.

## How to Play

1. Download the project archive from the [latest GitHub Release](../../releases/latest) (or clone this repo).
2. Install **[Godot 4.7+](https://godotengine.org/download/)** (tested with Godot 4.7.2; requires a Vulkan-capable GPU).
3. Unzip the archive and run from the project folder:

```bash
godot --path .
```

Or open `project.godot` directly in the Godot Editor and press **F5**.

- **F11** toggles fullscreen
- **F4** cycles the quality preset (`Low` / `Medium` / `High` / `Ultra`, also in the pause menu)

## Controls

| Mode | Controls |
|---|---|
| **On foot** | `W A S D` move, `Shift` sprint, `Space` jump, Mouse look |
| **Weapons** | `1-6` or mouse wheel (fists, pistol, SMG, rifle, shotgun, RPG), `LMB` fire, `RMB` aim, `R` reload |
| **Cars** | `F` enter / exit, `W S` throttle / brake, `A D` steer, `Space` handbrake, `H` horn, `L` lights, `G` next radio track, `C` camera, `B` look back |
| **Planes** | `W S` pitch (`W` pushes nose down), `A D` roll, `Q E` rudder, `Shift` / `Ctrl` throttle, `Space` brake, `F` exit |
| **Helicopters** | `W S` pitch, `A D` roll, `Q E` yaw, `Shift` / `Ctrl` climb / descend, `F` exit |
| **Boats** | `W S` throttle, `A D` steer, `F` exit |
| **General** | `M` map, `T` skip time, `P` photo mode, `Esc` pause, `F4` quality, `F11` fullscreen, `F8` all weapons |

## What Is in the City

- **The city:** Two islands joined by a bridge. Downtown glass towers, pastel art-deco hotels, residential and industrial blocks; a port with gantry cranes and a container ship; a marina with docks and moored yachts; a beach with umbrellas, loungers, and lifeguard towers; a pier with a rideable Ferris wheel (`F`); a lighthouse; an airport with terminal, control tower, hangars, and jet bridges; a gas station and diner; a radio mast and hillside letters. A blimp, hot-air balloons, and seagulls circle overhead.
- **Vehicles & transit:** 8 drivable cars (hatchback, sedan, SUV, pickup, van, taxi, sports car, police car), 3 aircraft at the airport (propeller plane, jet, helicopter), 3 boats, and an elevated monorail looping through downtown.
- **Weapons & police:** 6 weapons with recoil and reloads, explosions, 5 wanted levels with pursuing police cars, plus cash, health, armor, ammo, and weapon pickups.
- **Living world:** Road traffic and pedestrians who stroll, chat, use phones, flee, cower, fight, and shoot back; waterfront promenade crowds (night market, cafe terrace, drive-in cinema, fountain court), a street guitarist, seafront joggers, and marina fishermen.
- **Atmosphere:** Full day/night cycle with neon signs and lit windows, dynamic weather, night fireworks, stunt ramps, a 4-track car radio, and reactive props (knockable street lamps, bursting hydrants).

## Project Layout

```text
project.godot, scenes/main.tscn   Main game scene & Godot 4.7 configuration
scripts/                          main.gd and gameplay modules (core, world, characters, peds,
                                  traffic, vehicles, aircraft, boats, weapons, police, pickups,
                                  props, player, ui, fx, audio, ambient, stunts)
shaders/                          Sky, water, roads, facades, foliage, neon, and VFX shaders
assets/                           Procedural GLB models, textures, and synthesized audio
tests/                            Headless module tests
tools/                            Blender & Python asset generators and test runner
```

## Running Tests

Headless module tests (each prints `PASS` / `FAIL` lines and ends with `TEST OK`):

```bash
bash tools/run_tests.sh traffic peds police pickups props weapons aircraft ui boats fireworks knockdown seagulls stunts weather monorail fall
```

Scripted windowed runs (`--out` sets the screenshot output directory):

```bash
godot --path . -- --autotest=tour --out=.shots/tour
godot --path . -- --autotest=mono --out=.shots/mono
godot --path . -- --autotest=npc  --out=.shots/npc
godot --path . -- --autotest=play
```

## Regenerating Procedural Assets

```bash
blender -b --python tools/blender/gen_props.py -- [ids...] [--no-render]
blender -b --python tools/blender/gen_landmarks.py -- [ids...] [--no-render]
blender -b --python tools/blender/gen_airport.py -- [ids...] [--no-render]
blender -b --python tools/blender/gen_craft.py -- [ids...] [--no-render]
blender -b --python tools/blender/gen_cars.py -- [ids...] [--no-render]
blender -b --python tools/blender/gen_char.py -- [m f] [--no-render]
blender -b --python tools/blender/gen_weapons.py -- [ids...] [--no-render]
python3 tools/gen_textures.py
python3 tools/audio/gen_sfx.py
python3 tools/audio/gen_music.py
python3 tools/audio/gen_busker.py
```

After regenerating models, textures, or sounds, run `godot --headless --path . --import` once.

## Known Rough Edges

- The on-foot camera can clip through a passing cabin when standing on the Ferris wheel boarding platform.
- Ferris wheel riders cannot be hit, and monorail trains cannot be shot or boarded.
- Strolling pedestrians occasionally stall briefly against solid props.
