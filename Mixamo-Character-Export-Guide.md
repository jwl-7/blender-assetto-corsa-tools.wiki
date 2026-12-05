# Making a Pedestrian Mod for Assetto Corsa

---

## Exporting Model -> FBX for Mixamo

1. Get your 3D model ready in Blender.
2. Remove any colliders or bones from the original model.
3. Export to FBX with the following settings:

**Transform**
| Setting | Value |
|---|---|
| Scale | `1` |
| Apply Scalings | `FBX All` |
| Forward | `-Z Forward` |
| Up | `Y Up` |
| Apply Unit | `Yes` |
| Use Space Transform | `Yes` |
| Apply Transform | `No` |

**Geometry** — leave everything as default.

**Armature**
| Setting | Value |
|---|---|
| Only Deform Bones | `No` |
| Add Leaf Bones | `No` |

**Animation** — disabled.

4. Import the FBX into [Mixamo](https://www.mixamo.com) and use their Auto-Rigger.
5. Pick any animation.
6. Download the animation with **With Skin** selected.

---

## Exporting the Mixamo Model -> FBX

1. Open a new, empty Blender file.
2. Import the FBX downloaded from Mixamo.
3. Left-click on the root node (the **Armature**).
4. Press `N` → **Assetto Corsa** tab → **Mixamo Tools** → **One-Click Mixamo Fix**.
   - Adds the `acroot` bone, renames `mixamorig<N>:` bones to `mixamorig:`, and fixes the armature scale
   - The individual buttons (**Add acroot Bone**, **Rename Rig Bones**, **Fix Scale**) are below it if you only need one
5. - Select each mesh node (body, face, hair, etc.) → `Ctrl + A` → [Apply] **Rotation & Scale**.
   - Do NOT do this to the root `Armature` node (icon looks like an orange stickman)
6. Verify that each mesh node has their rotation & transform applied and has following properties:

**Transform**
| Setting | Value |
|---|---|
| Rotation X | `0°` |
| Rotation Y | `0°` |
| Rotation Z | `0°` |
| Mode | `XYZ Euler` |
| Scale X | `1.000` |
| Scale Y | `1.000` |
| Scale Z | `1.000` |

7. - Set the root `Armature` node to have `[Transform] Rotation X: 90°` applied to it with the model oriented correctly in blender
   - If the model is already upright, select the `Armature` and click **Character Tools** → **Add 90° rotation to armature**
     - This sets `Rotation X: -90°`, applies the rotation, then sets `Rotation X: 90°` (model stays upright and oriented correctly)
8. (optional) If you're making an atlas or extra texture maps, do [Texture Atlas & Maps](#texture-atlas--maps-optional) now, before exporting.
9. Export to FBX with the following settings:

**Transform**
| Setting | Value |
|---|---|
| Scale | `1` |
| Apply Scalings | `FBX All` |
| Forward | `-Z Forward` |
| Up | `Y Up` |
| Apply Unit | `Yes` |
| Use Space Transform | `Yes` |
| Apply Transform | `No` |

---

## Texture Atlas & Maps (optional)

Combines every material into one texture, then fills the normal, maps, and detail slots so the character isn't flat. Do this before exporting the FBX.

> **Keep textures at 1024×1024 or smaller.** Pedestrians are small on screen, so bigger textures only cost file size and VRAM. If you skip the atlas, resize each texture before converting it to `.dds`.

1. Install [Shotariya's Material Combiner](https://github.com/Grim-es/material-combiner-addon).
2. Press `N` → **MatCombiner** tab.
3. Select all materials, then set:

| Setting | Value |
|---|---|
| Atlas Size | `Strict Custom` |
| Width / Height | `1024` / `1024` |
| Atlas PBR Maps | `Off` |
| Save Location | your texture folder |

4. Click **Create Atlas**. Every mesh now uses one material (`material_atlas_<id>_1`) with one texture (`Atlas_<id>.png`).
5. Open `Atlas_<id>.png` in [NormalMap-Online](https://cpetry.github.io/NormalMap-Online/) and download these maps into the same folder:

| Map | Save as | AC slot |
|---|---|---|
| Normal | `Atlas_Normal_Map_<id>.png` | `txNormal` |
| Roughness / gloss | `Atlas_Roughness_<id>.png` | `txMaps` |
| Specular | `Atlas_Specular_<id>.png` | `txDetail` |

   - The NVIDIA Texture Tools Exporter can also make the normal map, but not the other two.
6. In the **Shading** tab, select the atlas material and add an **Image Texture** node for each of the three maps (Color Space: `Non-Color`). They don't need to be connected to anything.
7. Select each node → `N` → **Assetto Corsa** → set **Shader Input Name** to its AC slot from the table above.
   - The default is `txDiffuse`, so all three must be changed.

---

## Making Texture Files .dds

**Quick way (in Blender):** Save the `.blend` in the folder you'll export to, then click **Track Tools** → **Convert Textures to DDS**.
- Requires [NVIDIA Texture Tools Exporter](https://developer.nvidia.com/texture-tools-exporter) (set the path to `nvtt_export.exe` in the add-on preferences if it isn't installed at the default location)
- Works with packed textures, no need to unpack
- Writes `<image name>.dds` for every image node into the `/texture` folder, plus `NULL.dds` (includes the atlas and the three maps from [Texture Atlas & Maps](#texture-atlas--maps-optional))
- Every texture is `BC3`, so files are larger than picking a format per texture

**Manual way (smaller files):**

1. Open your Blender file.
2. Go to **File → External Data → Unpack Resources**.
3. Open the **Nvidia Texture Tools Exporter**.
4. Import each texture file and apply the appropriate settings:

| Texture Type | Format | Image Type |
|---|---|---|
| Has transparency | `BC3` | Color Map |
| No transparency | `BC1` | Color Map |
| Normal map (purple/blue) | `BC3` | Color Map |
| Grayscale (no color) | `BC1` or `BC3` | Grayscale |

5. Save each image as a `.dds` file.
6. Place all texture files into a `/texture` directory.

If you don't care about microptimizing for filesize, then paste this code into a `.bat` file:
```batch
@echo off
set NVTT="C:\Program Files\NVIDIA Corporation\NVIDIA Texture Tools\nvtt_export.exe"

if not exist "dds_textures" mkdir "dds_textures"

echo.
for %%f in (*.png) do (
    %NVTT% "%%f" --format bc3 --output "dds_textures\%%~nf.dds"
    echo  %%f
)

echo.
echo Done!
pause
```
1. Paste the code in `.bat`
2. Drop the batch file in same folder as textures
3. Run the file and the `.dds` files will be exported to `/dds_textures`

---

## Making the Persistence File fbx.ini

1. Open **ksEditor**.
2. Go to **File → Open FBX** and open your model.
3. Go to **File → Save Persistence** — this will create a `/texture` folder containing a `NULL.dds` file.
4. Select each mesh, switch to the **Material** tab, and configure each material:

**Shader:** `ksSkinnedMesh`

| Property | Value |
|---|---|
| BlendMode | `eOpaque` |
| ksAmbient | `0.3` |
| ksDiffuse | `0.2` |
| ksSpecular | `0.1` |
| ksSpecularEXP | `10` |
| txDiffuse | Main texture: `color/detail` |
| txNormal | Bump texture: `purple/green` (alt: `mainTexture.dds`) |
| txMaps | Roughness texture: `black/white` (alt: `NULL.dds`) |
| txDetail | Specular texture: `black/white` (alt: `NULL.dds`) |

5. Go to **File → Save Persistence**.

**Shortcut for the material values:** after step 3, in Blender click **Character Tools** → **Configure Persistence File (fbx.ini)** and pick the `fbx.ini`. It writes into every material:
- `ksAmbient 0.3`, `ksDiffuse 0.2`, `ksSpecular 0.1`, `ksSpecularEXP 10`
- Alpha blend and alpha test off
- `txDiffuse` / `txNormal` / `txMaps` / `txDetail` = the `.dds` of the image node with that **Shader Input Name** (the same names **Convert Textures to DDS** writes)
- Slots without an image get `NULL.dds` (`txDiffuse` falls back to `<material name>.dds`)

The shader still has to be set to `ksSkinnedMesh` in ksEditor.

---

## Exporting the Model -> .kn5

1. Open **ksEditor**.
2. Go to **File → Import FBX**.
3. Go to **File → Load Persistence**.
4. Go to **File → Save KN5 → Car**.

---

## Exporting the Animation -> .ksanim

1. Open your FBX file in Blender.
2. Change the display mode to **Blender File**.
3. Click **Actions**.
4. Delete any animations that aren't the one you want to use.
5. Change the display mode back to **View Layer**.
6. Click on the root **Armature**.
7. (optional) Switch to the **Animation** tab, set the bottom window to **Action Editor**, and check that the correct animation is selected.
8. Go to **File → Export → Assetto Corsa Animation (.ksanim)**.
   - Exports the full frame range of the animations in use, so no need to set the frame range manually
