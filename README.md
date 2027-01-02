# Talus Rigid Body Physics — User Manual

**Version:** `1.0.0`  
**Author / Publisher:** Talus Labs  
**Compatibility:** Blender `4.2 LTS` – `5.x` (Windows x64, Vulkan 1.2+ GPU with automatic CPU fallback)

Talus is a GPU-accelerated rigid body physics engine built for Blender, powered by an Augmented Vertex Block Descent (AVBD) Vulkan compute solver. It is designed for two everyday artist workflows and one interactive dressing tool:

1. **Rigid Body** — Standard hero simulations (props, stacks, interlocking chains, animated kinematic wrecking balls, pre-fractured destruction with breakable glue, explosions, and force fields).
2. **Scatter** — Massive physical object scattering (100,000–1,000,000+ instances of rocks, debris, props, etc.) across sculpted landscapes with attribute/slope/elevation masking, native float-curve scale distributions, independent viewport & render camera culling, and 1-click **Simulate & Freeze**.
3. **Sprinkle** — An interactive viewport physics brush to pour and push real mesh objects onto surfaces with an independent real-time clock.

> **Important Note on Public Docs:** This repository contains **documentation and user instructions only**. Product downloads and updates are distributed through Superhive under **Talus Labs** (https://superhivemarket.com/creators/talus-labs).

---

## Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Blender:** `4.2 LTS`, `4.x`, or `5.x`
- **GPU:** Vulkan 1.2+ compatible GPU recommended (NVIDIA RTX, AMD RX, Intel Arc). If Vulkan is unavailable, Talus automatically falls back to its multi-threaded CPU solver and displays an info banner in the UI.
- **No extra runtimes required:** Talus bundles its self-contained native engine binary (`talus_engine.dll`) with zero external dependencies beyond `KERNEL32.dll`.

---

## Installation

1. Download `talus_physics.zip` from your Superhive library.
2. Open Blender and go to **Edit → Preferences → Get Extensions**.
3. Click the dropdown arrow (top right) and select **Install from Disk…**.
4. Choose `talus_physics.zip` and enable **Talus Rigid Body Physics**.
5. Press `N` in the 3D Viewport and open the **Talus** tab.

---

## Interface Overview

The **Talus** N-Panel tab starts with a 3-mode workspace selector:

`Rigid Body` | `Scatter` | `Sprinkle`

Each mode only shows controls relevant to that workflow, with **Status & Telemetry** and a collapsed **Advanced** section at the bottom. Every slider and button includes a plain-English tooltip with SI units (`kg`, `m`, `m/s`, `m³`, `N`, `N·m`).

---

## Mode 1: Rigid Body

Use **Rigid Body** for individual hero objects, collections, set dressing, interlocking chains, and destruction.

### Quick Start
1. Select your floor or environment mesh and click **Add Static Obj** (or **Add Static Col**).
2. Select your dynamic meshes or collection and click **Add Active Obj** / **Add Active Col**.
3. Press **Play** on the Blender timeline (`Space`) to simulate live, or click **Step Simulation** to advance one frame.
4. Return to **Frame Start** (`frame_start`, usually frame `1`) to rewind and restore original rest poses automatically.

### Per-Entry Settings
- **Role:** `Active` (simulated) or `Static` (immovable triangle-mesh collider).
- **Body Type (Active):** `Dynamic` (driven by physics) or `Kinematic` (driven by Blender animation/keyframes, pushes dynamic bodies).
- **Collision Shape:**
  - `Convex Hull` — Fast default for rocks, debris, and convex props.
  - `Auto Box` — Tight axis-aligned box for crates, bricks, and blocks.
  - `Sphere` / `Capsule` — Smooth rolling or rounded shapes.
  - `Concave Compound` — Automatically decomposes concave shapes (up to 32 convex parts) per disconnected mesh island. Solid convex islands stay a single clean hull, while ring/torus islands are sliced into 12 wedges with open holes. *Tip:* For multi-part assets like a wrecking ball with a hanging eyelet, join the sphere and torus with **`Ctrl+J`** without welding them so the eyelet stays wide open for chain links.
  - `Static Mesh` — Exact world-space triangle mesh collider for static terrain, walls, and bowls.
- **Material Presets:** Choose **Rock**, **Terrain**, **Gravel**, **Concrete**, **Wood**, or **Metal**, then tune **Density (kg/m³)**, **Static Friction**, **Restitution**, and (under *Damping & Dynamic Friction*) **Dynamic Friction**, **Linear Damping**, and **Angular Damping**. Editing any slider switches the preset to **Custom**; click the **Reset** icon to restore the preset defaults.
- **Weight Mode:** Choose **Density** (mass computed automatically from mesh volume × density) or **Mass** (fixed mass in `kg`). Click the **Refresh** icon beside the list to recompute volumes after editing mesh geometry.
- **Set Dressing:** Click **Apply Transforms** to lock selected bodies at their current simulated pose as their new rest pose. Click **Apply & Freeze** to lock poses and disable Talus physics on those objects.
- **Duplicate & Delete Sync:** Duplicating an enabled Rigid Body (`Shift+D`) automatically adds it to the list. Deleting an object in Blender automatically cleans up its entry from the list.

> **Performance Tip:** Whenever you have many identical rigid body objects (chain links, bricks, crates, etc.), use **linked Object Data** (`Alt+D` when duplicating, or select all copies and press `Ctrl+L → Link Object Data`). Shared mesh data lets Talus reuse a single collision shape in GPU cache for faster setup and better simulation speed.

### Destruction, Glue & Forces
Expand **Destruction, Glue & Forces** (inside Rigid Body mode):
1. Add your pre-fractured shards or bricks (e.g., created with Blender's Cell Fracture) as an Active **Collection** in **Rigid Body Setup**.
2. Choose that collection in **Target Collection** (enable **Anchor to Static** if you also want touching objects bonded to nearby static floors or walls) and click **Generate Glue**.
3. Tune breaking thresholds:
   - **Glue Max Gap** (`m`) — Maximum surface distance for bonding adjacent shards.
   - **Break Force** (`N`), **Break Torque** (`N·m`), **Break Impulse** (`N·s`).
   - **Area Weighting** — Scales bond strength with contact area so tiny splinters break more easily than wide slabs.
4. Click **Add Explosion** to spawn an Empty that fires a radial impulse at **Explosion Frame**, or **Add Force Field** to add a continuous radial/directional field.

### Cache & Keyframes
Expand **Cache & Keyframes** to bake final timing:
- **Bake .talus Cache** — Streams frames directly from C++ into a compressed `.talus` binary cache (press `ESC` to cancel mid-bake). Supports instant timeline scrubbing and Cycles subframe motion blur.
- **Load .talus Cache / Clear Cache** — Open or close a `.talus` cache. Clear Cache before simulating changes.
- **Bake Keyframes** — Writes dynamic object location and rotation directly into native Blender Actions/FCurves (compatible with Blender 4.2–5.x, including parented objects and smooth quaternion continuity) so you can hand off `.blend` files with no plugin needed. Live timeline playback pauses automatically while baked keyframes are active.
- **Clear Keyframes** — Removes Talus-baked Actions from dynamic objects, restores their Frame-1 rest poses and original rotation modes, and re-enables live simulation (preserves user-authored Kinematic animations).

---

## Mode 2: Physical Scatter (Settle & Freeze)

Use **Scatter** to drop tens or hundreds of thousands of rocks, pebbles, and boulders onto a landscape and freeze them into a single lightweight vertex-only **Point Cloud + Geometry Nodes** instancer—with zero `.talus` cache files on disk.

### Quick Start
1. Assign your **Landscape** mesh.
2. Adjust the **Surface** friction/restitution card (Terrain, Rock, Gravel, etc.) so rocks settle realistically on slopes.
3. Click **`+`** in **Scatter Layers** to add one or more layers (e.g., *Boulders*, *Medium Rocks*, *Scree*), and assign each layer a **Prototype Collection** containing mesh objects.
4. Choose **Density (obj/m²)** or **Fixed Count**, set **Scale Min / Max**, and optionally shape the size distribution using the native **Float Curve** widget.
5. Click **Simulate & Freeze Scatter**. Press `ESC` at any time during simulation to abort cleanly.

### Masking
Restrict where rocks spawn under **Masking**:
- **Mask Attribute** — Supports any mesh attribute (including live **Geometry Nodes** output attributes!) or Vertex Group. Includes **Invert** and **Threshold**.
- **Slope Mask** — Constrain spawn angles in degrees (`0°` = flat, `90°` = vertical cliff).
- **Elevation Mask** — Constrain spawn height by world `Z` (`m`).

### Safety Cap & Unsupported-Object Cleanup
- **Max Density Count** caps combined density-mode layers so an accidental high density value never freezes your machine.
- **Usable Area & Estimated Rocks** updates immediately below the density controls. For high-poly landscapes (`> 50,000` uncached faces), click the **Refresh** icon once to cache geometry; subsequent mask slider drags run instantaneously.
- **Max Settle Time (s)** sets the maximum physical duration before freezing scatter (independent of Blender scene FPS).
- **Remove Unsupported on Freeze** runs a final physical support-graph cleanup that deletes any scattered object not supported by the landscape mesh or grounded scattered objects (removing airborne, bouncing, off-edge, and unspawned instances).

### Display & Culling (Viewport & Render)
Camera **Distance Cull** and **Frustum Cull** can be toggled independently for **Viewport** and **Render** (Cycles/EEVEE), while **Display Mode** and **Viewport Display %** always stay strictly viewport-only:
- **Display Mode (Viewport only):** `Full Mesh`, `Bounding Box` (fast pre-baked per-prototype proxy cubes), or `Points Only`.
- **Viewport Display % (Viewport only):** Randomly thin viewport instances without affecting final renders.
- **Distance Cull (Viewport / Render):** Smooth fade-out between `Min / Falloff Min` and `Max / Falloff Max` relative to the active scene camera.
- **Frustum Cull (Viewport / Render):** Hides instances outside the active scene camera frustum (with padding in degrees and optional **Extend to Camera**). Click **Sync Camera FOV & Resolution** after changing camera lens or render resolution; Talus also auto-syncs on `render_pre` right before rendering. *(Note: when enabling **Render** culling, increase Padding if off-camera objects cast shadows or appear in reflections.)*

---

## Mode 3: Interactive Sprinkle Brush

Use **Sprinkle** to pour real Blender mesh objects directly onto terrain or props like a physical paint brush.

### Quick Start
1. Set **Prototype Collection** (objects to pour) and **Output Collection** (defaults to `TalusSprinkled`).
2. Add one or more **Static Colliders** using **+ Selected**, **+ Collection**, or **+ Landscape**. Enable **Virtual Floor (Z = 0)** only if you want an invisible flat floor at `Z = 0 m`.
3. Click **Start Sprinkle Mode** inside a 3D Viewport.

### Brush Controls
| Control | Action |
|---|---|
| **Hold `LMB`** | Pour objects under the cursor |
| **Hold `RMB`** | Push nearby objects radially and in the cursor's direction |
| **`[` / `]`** | Decrease / increase brush radius |
| **`Shift + Scroll`** | Adjust inflow rate (`obj/s`) |
| **`Scroll` / `MMB` / `Alt+LMB`** | Normal Blender viewport zoom and orbit |
| **`Space`** | Step forward `+15` frames immediately |
| **`ESC` / `Enter`** | Pause and exit Sprinkle mode (all transforms stay applied) |

### Post-Sprinkle Actions
- **Let Settle** — One-click settle to bring sprinkled objects to rest without holding a button.
- **Add Sprinkled to Rigid Body** — Transfers sprinkled objects (and optionally your static colliders) directly into the **Rigid Body** tab for hero playback or destruction.
- **Convert Sprinkled to Point Cloud** — Converts real sprinkled meshes into a single lightweight Tier 2 Geometry Nodes point cloud.

---

## Advanced Settings & Reset

Expand **Advanced** at the bottom of the Talus panel for solver tuning:
- **Backend:** `Auto (GPU Preferred)`, `Vulkan GPU`, or `CPU Reference`.
- **Physics Rate (Hz):** Fixed internal physics tick rate (`60 Hz` default, independent of Blender scene FPS). Together with **Substeps** (`4` default → `240 Hz` solver), simulations behave identically at `24`, `25`, `30`, `60`, or `120 fps` using sub-tick interpolation.
- **Substeps / Iterations / Speculative Distance / Thick Shell Depth.**
- **Sleeping Thresholds:** Linear/angular velocity, sleep time threshold, wake impulse threshold.
- **World Origin Offset:** Automatic double-precision offset for scenes far from `(0, 0, 0)`.
- **Copy Diagnostic Report:** Copies Talus version, Blender version, GPU device/driver/VRAM, backend status, and last step telemetry to the clipboard for support.
- **Reset All Talus Settings** (red button at bottom): Confirms, closes active simulations/caches, clears all Rigid Body/Scatter/Sprinkle lists, removes hidden scatter curve nodes, and resets every Talus setting on the scene and all objects back to defaults.

---

## Troubleshooting

- **Objects pass through thin static geometry:** Enable **Static Mesh** on static colliders, and increase **Substeps** (e.g., `4` → `6` or `8`) or **Thick Shell Depth** under **Advanced**.
- **Interlocking chain links explode or separate:** Ensure the links' collision shape is set to **Concave Compound** (not `Convex Hull`).
- **Scatter frustum culling shows nothing:** Make sure your scene has an **Active Camera** set and click **Sync Camera FOV & Resolution**.
- **Running on CPU Fallback banner:** Verify your GPU supports Vulkan 1.2+ and drivers are up to date, and that `Backend` under **Advanced** is set to `Auto` or `Vulkan GPU`.
- **Need to report an issue?** Click **Copy Diagnostic Report** under **Advanced** and attach the copied text along with your Blender version and a brief description of the scene.
