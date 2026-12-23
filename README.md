# 3D Roller Coaster Simulation

<img width="1000" height="620" alt="orbit_hills" src="https://github.com/user-attachments/assets/065cb090-9ac1-484f-a28d-95e16bfa5a5f" />

*Classic Hills track, orbit camera.*

A roller coaster ride built on a custom mini graphics pipeline in Python. Matplotlib is used to display flat 2D polygons; the project implements the 3D camera, projection, clipping, lighting, shadows and fog.

## Install and run

Python 3.10+ is recommended. On Windows, double-click `run.bat`, or run:

```bash
pip install -r requirements.txt
python main.py
python main.py --quality 0
python main.py --preset 1 --camera 0
python main.py --screenshot out.png --frames 120
python benchmark.py
```

## Controls

| Key | Action | Key | Action |
|---|---|---|---|
| Space | Pause/resume | C | Next camera |
| + / - | Simulation speed | V | Perspective/orthographic |
| P | Next track | T | Shadows on/off |
| F | Friction and drag | G | Graphics quality |
| L | Sun animation | R | Reset train |
| [ / ] | Sun lower/higher | S | Save screenshot |
| H | Help | Q | Quit |

## Computer graphics concepts

| Topic | Implementation |
|---|---|
| Curves and splines | Bezier, Catmull-Rom, arc-length resampling |
| Transformations | Homogeneous 4x4 matrices, oriented boxes |
| 3D viewing | Look-at, perspective and orthographic projections |
| Animation | RK4 and Euler train dynamics |
| Rendering | Near-plane clipping, Lambert shading, planar shadows, fog, painter's algorithm |

## Code map

- `main.py`: interactive application, HUD, controls and CLI
- `track.py`: Bezier track, resampling, parallel-transport frame and banking
- `physics.py`: train dynamics, energy and rider G-forces
- `transforms.py`: view, projection, rotation and shadow matrices
- `renderer.py`: software rendering pipeline
- `mesh.py`, `cart.py`, `scene.py`: geometry
- `camera.py`, `presets.py`: four camera modes and five track layouts
- `benchmark.py`: energy conservation and rendering speed measurements

## Core computation

The track is resampled by arc length and uses a rotation-minimising frame with banking. The train dynamics include gravity, rolling friction and air drag, integrated with RK4 or explicit Euler. The renderer transforms vertices into clip space, clips the near plane, projects, shades and sorts polygons.

## Results

Recorded measurements in `results.csv`: energy drift without friction over 10 laps was 0.28–0.99% for RK4 and 5.25–11.51% for explicit Euler. Recorded balanced-quality frame rates were 23.2–29.7 FPS across camera measurements. Performance varies by machine.

## Simulation gallery

| Chase camera — Loop the Loop | Chase camera — Classic Hills |
|---|---|
| <img width="1000" height="620" alt="chase_loop" src="https://github.com/user-attachments/assets/2ac8ecce-5b73-4b07-820e-ce90b31de74e" />
|<img width="1000" height="620" alt="chase_hills" src="https://github.com/user-attachments/assets/650e85c7-1949-421b-85ed-fbafff37b7b8" />|

| Overhead camera — Classic Hills | Rider camera — Mountain Peak |
|---|---|
| <img width="1000" height="620" alt="overhead_hills" src="https://github.com/user-attachments/assets/5d5a300c-1ef1-4276-a731-20f0b3969207" />
 | <img width="1000" height="620" alt="rider_mountain" src="https://github.com/user-attachments/assets/5cad284e-1413-4041-8b9c-41d4a18e2764" />|

## Declarations

**AI tools used:** z.ai and Claude (Anthropic).
- z.ai: brainstorming and choosing the project idea, a first demo, and the first version of the code (nine files) with a README template.
- Claude: reviewed that first version and rebuilt most of it. The final code for the track (Bezier, arc length resampling, frame, banking), physics (RK4), transforms, software renderer (projection, clipping, shading, shadows, fog), cameras, scene, cart, benchmark script, and the report were written with Claude's help. Claude also found and fixed bugs (rails drawn on top of each other, washed out ground fog, lag).

**Written by me:** the project choice and direction, running and testing the prototype on my own computer, reporting problems for the AI tools to fix, the measurements I ran with benchmark.py, the demo video and the report decisions.

**Adapted from elsewhere (with links):** no code was copied from GitHub or tutorials. The ideas used are standard graphics methods (Bezier curves, Catmull Rom splines, parallel transport frames, Sutherland Hodgman clipping, Lambert shading, planar shadows).

**Libraries:** numpy and matplotlib only.
