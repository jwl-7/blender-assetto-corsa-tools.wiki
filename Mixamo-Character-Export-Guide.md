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
4. In the **Layout** tab, switch to **Edit Mode**.
5. Click **Armature → Assetto Corsa Mixamo → Add acroot Bone**.
6. Switch back to **Object Mode**.
7. Select each root mesh node (body, face, hair, etc.) → `Ctrl + A` → **Apply Rotation**.
8. Export to FBX with the same settings as Part 1.

---

## Making Texture Files .dds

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

set count=0

for %%f in (*.png) do (
    set /a count+=1
    echo [%%count%%] Converting %%f...
    %NVTT% "%%f" --format bc3 --output "dds_textures\%%~nf.dds"
)

echo.
echo Done! %%count%% file(s) converted.
pause
```
1. Paste the code in `.bat`
2. Drop the batch file in same folder as textures
3. Run the file and the `.dds` files will be exported to a `/texture` folder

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
| txDiffuse | Texture with color/detail |
| txNormal | Same as txDiffuse (unless a normal map exists) |
| txMaps | `NULL.dds` (unless a suitable map exists) |
| txDetail | `NULL.dds` |

5. Go to **File → Save Persistence**.
6. Open the persistence file and verify each mesh has the following properties:

```
ACTIVE=1
PRIORITY=0
VISIBLE=1
TRANSPARENT=0
CAST_SHADOWS=1
LOD_IN=0
LOD_OUT=0
RENDERABLE=1
```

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
7. Switch to the **Animation** tab.
8. In the bottom window, switch to **Action Editor**.
9. In the middle, make sure the correct animation is selected.
10. On the right side, enable **Manual Frame Range**.
11. Go to **File → Export → Assetto Corsa Animation**.
