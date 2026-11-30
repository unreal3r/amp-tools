# Scatter on Plane

Scatters a mesh (or random picks from a collection) over the faces of a mesh, with three
ways to control the distance between copies. Works on flat planes and on bumpy ground.

## Quick start

1. Select the mesh to scatter on (you can select several).
2. Open the sidebar (**N**) in the 3D Viewport, go to the **AMP Tools** tab, and click
   **Scatter on Plane**.
3. In the new modifier (Properties > Modifiers), pick the **Object** to scatter.
4. Pick a **Distribution** and set its distance.

Clicking the button again on an object that already has the modifier just selects that
modifier; it doesn't add a second one.

## Scattering only on some faces (crevices, panels, inlays)

1. Select the object, press **Tab** for Edit Mode, and select the faces copies may go on
   (e.g. the bottoms of the crevices in a bas-relief).
2. Click **Scatter on Plane**. It saves those faces as the object's *scatter area* and turns
   on **Selected Faces Only**. You can go back to Object Mode; the area stays.
3. To change the area later, select different faces in Edit Mode and click the button again.

Selecting faces on its own doesn't change anything (Blender doesn't let modifiers read the
live Edit Mode selection); the button is what saves it. Turn **Selected Faces Only** off to
use the whole surface again. Works with every Distribution.

## Distribution: controlling the distance between copies

| Mode | Use it for | Settings |
|---|---|---|
| **Random** | Natural-looking scatter where nothing overlaps (rocks, trees, props). | **Minimum Distance**: no two copies are ever closer than this. The area fills up as densely as that allows. |
| **Grid** | Regular patterns: tiles, posts, planting rows. | **Grid Spacing**: distance between grid points. **Jitter**: shifts each point randomly, as a fraction of the spacing (0 = perfect grid, 1 = up to half a spacing either way). |
| **Density** | A set amount per area, where overlaps are fine (grass, debris). | **Density**: copies per square unit (per m² at the default unit scale). |
| **Packed** | Filling an area as tightly as possible **without copies ever overlapping** (gems in a crevice, studs). | Spacing is worked out from the scattered object's own size: its bounding box around its origin, times **Scale**, allowing for the biggest **Random Scale**. **Gap**: extra space on top. With a collection, the biggest object sets the spacing. |

Only the settings for the chosen mode are used; Blender greys out the others.

## Other inputs

| Input | What it does |
|---|---|
| **Selected Faces Only** | Only scatter on the saved scatter area (see above). Turned on automatically when you click the button in Edit Mode with faces selected. |
| **Source** | **Object**: scatter one mesh object. **Collection**: pick a random object from a collection for each copy. |
| **Object** / **Collection** | What to scatter. The object's location in the scene doesn't matter; copies are placed by its origin. |
| **Seed** | Changes every random choice: positions, jitter, picks, spin and scale. |
| **Align to Surface** | On: each copy's **+Z** points along the surface normal (good for slopes). Off: copies stay upright. |
| **Random Rotation** | Random spin around each copy's own Z axis, from 0° up to this angle. 360° = fully random. |
| **Rotation** | Extra rotation for every copy, in its own local space. |
| **Position Offset** | In the surface object's own axes. **Grid:** the two axes across the surface slide the grid pattern itself, so copies move to new spots but stay on the surface (and the outline still trims them); sliding by a whole Grid Spacing looks the same as 0. **All modes:** the axis the surface faces (Z for ground, X or Y for an upright letter or wall) lifts copies off the surface along its normal; negative sinks them. **Scale** doesn't change the distance. Random and Density patterns can't be slid; change **Seed** instead. |
| **Scale** / **Random Scale** | Size of the copies; Random Scale 0 = all the same, 1 = sizes vary from 0 to 2x **Scale**. |
| **Keep Surface** | Also show the surface (on by default). |
| **Realize** | Turn the copies into real mesh, needed for export or for modifiers further down the stack. |

## Tips

- **Which way the grid faces:** the grid is laid out across whichever of the surface
  object's own axes (X, Y or Z) most of its faces point along, and dropped straight onto the
  surface along that axis. Ground lying flat uses Z; an upright letter or a wall uses X or Y.
  So the spacing is even as seen from the front, and on a thick object only the side facing
  the positive direction of that axis (+X, +Y or +Z) gets copies. Points that miss the surface (holes, outside an irregular outline, or
  jittered past the outer edge) are skipped. To turn the grid, rotate the surface object.
- **Thick objects with Random or Density:** those modes use every face, so a thick letter gets
  copies on its front, back and sides. Use Grid to cover only the front.
- **Tiny spacing on a big surface:** the number of copies grows with the square of
  1 / spacing, so start with a larger Grid Spacing or Minimum Distance and reduce it.
- **Random mode and big areas:** a very small Minimum Distance on a very large surface
  makes a lot of copies; raise it first if Blender slows down. Random, Density and Packed
  never try more than about a million spots per surface, so Blender won't freeze.
- **Packed and long or flat objects:** Packed uses a sphere around the object's bounding box
  so copies can't touch whatever their rotation. Long or flat objects therefore get more space
  than they strictly need. If you want them tighter, use **Random** with your own Minimum
  Distance instead.
- **Size of the copies vs. distance:** the distance is measured between the copies' origins.
  To stop large objects from touching, set Minimum Distance (or Grid Spacing) to at least
  their width.
- The modifier uses a regular Geometry Nodes group named *Scatter on Plane*, so you can
  open it in the Geometry Nodes editor if you want to tweak it.
