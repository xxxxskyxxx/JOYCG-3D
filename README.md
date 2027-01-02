# JOYCG 3D

*formerly SMART 3D — renamed in 1.7.0*

English · **[한국어](README_KO.md)**

**Current version: 2.0.3** (January 2027) · [What’s new](#whats-new-in-203) · [Change log](CHANGELOG.md)

A web-based 3D modeling tool — modeling, animation and AI image / video rendering in one program.
Free to use as a **Windows program (JOYCG3D.exe)** that runs without installation, or as an **HTML version** that opens in your browser.

![JOYCG 3D screen](docs/images/overview_en.jpg)

## Download

**[⬇ Get it from the Releases page](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest)**

| File | Description |
|---|---|
| `JOYCG3D_Setup_v2.0.3.exe` | Windows installer — Start menu · desktop shortcuts, uninstall from Settings ▸ Apps, no admin rights · updates itself |
| `JOYCG3D_v2.0.3.exe` | Windows portable executable — double-click to run (no installation) · all languages in one file |
| `JOYCG-3D_v2.0.3_html.zip` | HTML version for Chrome / Edge + picture help (English · Korean) |

Both contain all five languages — 한국어 · English · 日本語 · 简体中文 · Español — switch from the 🌐 button at the right of the menu bar (the exe starts in your Windows language the first time). From 1.6 the program checks for new versions by itself (Help ▸ Check for Updates…).

> **First run:** if Windows shows “Windows protected your PC”, click **More info → Run anyway**. (It appears because this independent program is not code-signed.)

## What’s new in 2.0.3

- **GI Render — faster Blackbox engine (0.4.5)** — the final render now uses Blackbox 0.4.5. On the test PC an interior renders in 6.6 s instead of 8.4 s, and small scenes take 65 – 76 % of the time they took. The brightness stays the same. The new engine prepares itself for the graphics card once more (1 – 2 minutes).
- **Smoke map** — the noise types now include Smoke of 3ds Max: a cloudy pattern with its own size, levels and exponent.
- **Mix map — layers and masks** — 16 blend modes, and up to 8 layers. Each layer can have a mask, a picture or a Smoke pattern, that decides where it shows. Transparent parts of a picture stay clear.
- **New maps of a Blackbox scene** — the Smoke and Mix maps of a `.bbscene`, and Smoke, Composite and Mix of 3ds Max, come in with their layers and masks.
- **Fixed** — the strength of Glare in Post no longer depends on the picture size · the map size was wrong on objects that share one shape · the Low value of an imported noise was lost in English, Japanese, Chinese and Spanish.

**From 2.0.2 (January 2027):**

- **Spline Clone — the number boxes work** — fixed: in 2.0.1 the number boxes of Spline Clone did nothing. Spacing, gap, offset, round corners and every number under Details now change the placement at once, typed or with the arrows.
- **Details shows only what is used** — settings the current mode does not use are hidden, and the number of pieces and faces follows every change.
- **Scene units** — with mm or m as the scene unit, all four number boxes of Spline Clone follow that unit.

**From 2.0.1 (January 2027):**

- **Spline Clone places things for you** — select a line and objects, press Spline Clone, and they are placed at once. Flat objects fill the floor, long ones are joined end to end, posts and trees are spaced out. To change it, just choose another place for an object.
- **One path from several lines** — add, subtract, keep the overlap only, or cut an opening for a gate. The line can be moved in or out and its corners rounded. Edit the original lines and the placement follows.
- **Materials of the segments** — every segment shows and renders with its own material and texture, and follows its original object.
- **Import RailClone from 3ds Max** — get the script with File ▸ Save the RailClone Export Script for 3ds Max…, run it in 3ds Max to save a `.jrc` file, and open that with File ▸ Import RailClone (.jrc)… Styles, segments, splines and materials come in. Random orders can differ from RailClone.
- **Details** — for finer work, set start, end and corner segments, operators and expressions yourself, as in RailClone.
- **GI Render — faster 2x sampling, truer brightness (Blackbox engine)** — with 2x sampling the light cache is ready sooner: an interior that took 12.0 s takes 9.6 s on the test PC. Interiors lit through glass no longer come out about 5 % too dark.

**2.0.0** — **Quad Remesh that does not freeze**: big 3D AI models are repaired first (loose points, holes, flipped faces) and then remeshed, and **Keep Texture** bakes their pictures onto the new faces.

**1.9.9** — **Light Layers you switch after the render**: a picture is kept for every light, so lights, layers, brightness and color can be changed afterwards without rendering again · **AI Render** opens in the place of the GI Render window · **Ctrl+Shift+F** = black outside Safe Frame

**1.9.8** — **material editor**: maps under their material, several nodes selected with a rectangle, Select Objects with This Material, and no more freezes in scenes with many materials (**panning is the middle button or Space + drag**) · the **file window** shows drive names and sorts like Windows Explorer · **Post of a Blackbox scene** comes in with its LUT and denoise amount.

**1.9.6** — **Blackbox scenes come in as they are** (scatter, clipped shapes, proxies, displacement, noise and AO maps, HDRI background) · a **progress bar** while a render is prepared · **2x sampling** and **Less color bleed** for the Blackbox engine · **right-click = default value** for Post sliders and number boxes · select a camera from its name in the viewport · Undo stops at the scene that was opened.

**1.9.5** — **GI Render with the Blackbox engine (RTX)** in the Windows program with an NVIDIA graphics card: a kitchen scene (900×1200) finished in 6.3 s on the test PC (RTX 4090), and the render ends by itself at the **Noise %** you set. The very first time takes a few minutes to prepare. **Post tab** (adjust after the render), **Import Blackbox Scene (.bbscene)**, **Bitmap options** for each map, real **SSS** (scenes that already used SSS look different) and a faster WebGL render.

**1.9.4** — **A faster GI Render — GI Cache**: the light that bounces between surfaces is gathered once early in the render and reused, so interiors finish the same number of samples about twice as fast, at the same brightness. The switch is **GI Cache** in the size row of the GI Render window (on by default).

**1.9.3** — **Long panels scroll with the hand**: hold the mouse over an empty place of the command panel — the cursor becomes a hand — then press and drag up or down, like the command panel of 3ds Max. Fields, buttons and lists work as before. It also works in the property panel of the material editor and the tabs of the GI Render window.

**1.9.2** — Material **Displacement** has **Close seams**: the displaced surface no longer opens at the edges of a box or where the UVs of two faces differ (on by default, Material Editor ▸ Bump · Normal). **Make an object from the displacement on screen** turns the displaced surface into a Modify Poly object at the same place, with the same material and UVs. In **GI Render**, every light layer of the Lights tab has a **colour box**, and the **AI Render** button sends the picture just rendered to AI Render as its image. The help texts that were printed under the controls of the **material editor** are now tooltips — hold the mouse over a control or a group name. **Scatter** takes lights and closed groups as sources: a light is placed as a real light of the GI render, a group (also one with lights, such as a lamp) as one piece. **Heavy scenes** (hundreds of objects, over a million faces) no longer stop after a few steps — Undo keeps only what changed — and the **material editor** shows Color Correct and Mapping ▸ Rotate on the sample ball and copies a material with Shift+drag in the node editor.

**1.9.1** — The **GI Render window** is laid out again: the **picture on the left**, the options in **tabs on the right** — **Background** (Post: Exposure · LUT · automatic denoise, Environment · HDRI, Background), **Lights** and **Channels** — and a row of buttons on top: Render · **Real-time On / Off** · Save PNG · **Clear Render** · **AI Render** · Denoise, with the picture size, print size, DPI, region, Bounces and Max Samples below. The **Lights** tab lists the lights of the render: switch one off or set its brightness in % and the picture is rendered again, without changing the scene. **Channels** switches between the final image and the raw render (before denoising). The Tone Mapping list of 1.9.0 is gone — the render is always ACES Filmic. GI Render also fixes the **shadow boundary on smooth objects with few faces** (it followed the faces like a staircase), and a new **Shell** starts with *Spline: auto-connect points* off.


**1.9.0** — **GI Render** gets **five stock LUTs** (Film Warm · Cinema Teal Orange · Bleach Bypass · Commercial Clean · Vlog Soft) and a **faster render loop**: on the test PC (RTX 4090, 1280 px, 200 samples) the same scene went from about 30 s to about 7 s. The spot light gets **five stock IES profiles** (Spot 15° · Downlight 36° · Flood 60° · Scallop · Wall Up · Down). The material editor now opens as the **Node Material Editor**, and a map connected to **Displacement** shows at once in the viewport and in GI Render. Materials gain **Sheen**, **Anisotropy**, map slots for **Metalness**, **Emission** and **Transmission**, and **Blend** — up to 4 materials layered with masks. A map icon’s right-click menu gets **Mix** (a colour or an image over the map), and **UV Random** shows a material differently on every object. **Scatter** gets 8 patterns (Grid · Brick · Hex · Honeycomb · Zigzag · Waves · Rings · Spiral), source placement in Patches · Clouds · Stripes, edge distance, even spacing along a line and **Fur and Grass** (strand tufts). *File ▸ Import* reads Blackbox scenes (.sgs), GI Render keeps the materials of scattered sources, and the screen now uses the neutral greys of 3ds Max.

![GI Render — stock IES profiles · Fur and Grass](docs/images/gi190.jpg)

**1.8.2** — Nano Banana 3 layer split you can rely on: every layer in the reply is kept, only the missing layers are asked for again, opaque layers are made transparent and every layer is scaled to the source so they stack exactly. **💾 PSD** saves the original, each layer split (as a group) and the other results as Photoshop layers in one file — with the masks of **Mask Render** in a hidden group if you like — and **💾 ZIP** saves them as PNG files (a layered SVG also split per group). The node editor and the Mask Render window get PSD saving too. The AI Render node window also gets a **↺ Reset** button (a clean start when earlier nodes show up again), and the 🍌 tools window and other windows now open above it.

![PSD layers](docs/images/psd_en.jpg)

**1.8.1** — Nano Banana 3 now follows the prompt: a prompt that asks for a cut-out, a sticker or a transparent background gets a **transparent background** from the start, and under each result **🍌 Next steps for this prompt** suggests the tools it needs (8K or poster → upscale, layers, SVG, depth or normal map), with **▶ Run all** in the right order. **Fix with a mask** works on 4K · 8K pictures — only the painted area is fixed and merged back at full resolution. The node editor gets a **🍌 NB3 tools node** for chains you can run again, and Nano Banana 3 takes up to **14 reference images**.

![Nano Banana 3 node chain](docs/images/nb3node_en.jpg)

**1.8.0** — **Nano Banana 3** in AI Render: with a Google Gemini key it is the default image model (gemini-nano-banana-3), with 8K output, the new 4:1 · 1:4 · 8:1 · 1:8 ratios, a transparent background, a thinking level and web / image search. The new **🍌 NB3 tools** work on any AI result: upscale to 2K · 4K · 8K, remove the background, split into layers, a layered SVG, depth and normal maps, and fix only a painted area with a mask. With a Higgsfield login, Nano Banana 3 is the default image model as well.

![Nano Banana 3 tools](docs/images/nb3_en.jpg)

<details>
<summary><b>Earlier versions — 1.7.9 to 1.5</b></summary>

**1.7.9** — FloorGen's UV options sit in a UV group and the command panel keeps its width when you switch patterns in full screen; Ctrl+click a Mask Render result to view it large; cameras an AI makes with a target now look at it; every picture in the help was taken again from the current version. Releases now carry only the JOYCG3D files: people still on **SMART 3D 1.6** see a note at the top of their update window and get JOYCG 3D with *Open download page* (the installer replaces SMART 3D and keeps settings and scenes).

**1.7.8** — **Create ▸ Geometry** shows the **Gravity** · **Particles** buttons as soon as the app opens (they used to appear only after the first click in a viewport).

**1.7.7** — **Mask Render** edges: with Object and Shadow both on, the object and its shadow join as one unbroken white shape; the edge against the black background is anti-aliased like the render (2 – 3× supersampling, same samples); no more holes in shadows behind see-through layers.

**1.7.6** — **Mask Render** shadow masks are worked out from the direct light of the lights only, so nearby objects no longer leak in as faint speckles, and a **samples slider** (16 – 4096 per pixel, with Fast · Medium · High · Final presets) takes the masks up to final quality.

**1.7.5** — **Mask Render**: the toolbar **Mask** makes mask layers (Mask1, Mask2 … from objects or materials) and renders each as a white-object, black-background image in one go — with object · shadow · reflection · refraction options. Also: **Free Slice** (cut along two clicked points, Shift = angle snap) and **Cap** for Slice, **U / V Offset** for FloorGen, a **Color Correct** node (invert · brightness · contrast · gamma · saturation · hue · curves) in the Node Material Editor, **Reset XForm**, Shift+Ctrl+drag to copy polygons, crossing selection that catches faces, **Space = selection lock** (play is now **/**), and chamfers that keep SmartUV mapping.

**1.7.4** — **Spline Surface sub-object levels**: under Spline Surface in the stack, **Vertex** and **Spline** (keys 1 · 2) show the original splines and points in orange over the surface; pick points or whole splines (Ctrl, box) — the picked ones turn red — and move, rotate and scale them with the gizmo or the X · Y · Z boxes while the surface follows. **＋ Add section** picks more spline objects in the viewport and adds them where they are; Delete removes picked points or splines.

**1.7.3** — **Modify ▸ Spline Surface**: select open or closed splines in the order to join them and get one surface through them. **Loft sections** reorders (▲ ▼) and flips (⇄) sections, matches different point counts by placing the points again along each shape, lines up closed sections, caps the ends and goes from the plain shape (smoothness 0) to Sub-D-like subdivision; **Match points** turns the section splines into Bezier control points, so moving points and handles in Vertex reshapes the surface. **Fill closed regions** finds the spaces closed off where 3 · 4 · 5 or more splines cross or touch and fills only those (Coons patches, N-sided patches), each region on or off.

**1.7.2** — AI connection fix: the new Claude Desktop (Store build, 2026) keeps its settings in `AppData\Local\Claude-Data`; JOYCG 3D now registers `joycg3d` there, so the tools appear after Claude restarts.

**1.7.1** — **AI connection (MCP)**: Claude Code, Claude Desktop (Cowork), ChatGPT desktop and Codex use JOYCG 3D’s features as tools — ask them in plain words (“build a solid-wood dining chair in JOYCG 3D”) and they build, change, look at (viewport captures) and export the model in the open scene. The exe registers itself in the AI apps it finds on the PC, starts JOYCG 3D when an AI calls a tool, and every AI change is one Undo step. 28 tools: build_model (the Claude 3D plan) · objects · meshes · splines · modifiers · materials · views · capture · files · every app command.

**1.7.0** — **SMART 3D is now JOYCG 3D**: the same program with a new name. Your settings, hotkeys, My Library and the scene you were working on come along on the first start; the installed version replaces the old SMART 3D install when it updates, and the old download address forwards here.

**1.6.4** — a **Windows installer** (`JOYCG3D_Setup_v2.0.3.exe`: Start menu · desktop shortcuts, uninstall from Settings, no admin rights, updates itself), **IES Size** (the light curve stays small at the light), a **Texture** for light colour, and **Object lights** (any object glows along its normals in GI Render). **Scatter** draws again on splines and surfaces and its **Exclude** takes 3D objects and other Scatters (with a gap), **Lock positions** keeps the spots fixed, sources sit by their **pivot** and the placed objects show edges like any object; **Quad Align** gets a 3D Scale and a detach for the placed objects, sources can be picked by dragging, the file dialog lists Desktop and the drives; **Create ▸ Geometry** keeps the command so you can keep making objects — right-click a button to go to Modify after one.

**1.6.3** — a **Clay colour** box next to the viewport Clay button, **Sharp Edges**: crisp Show Edges · Wireframe lines with your own thickness and colours (Edge Settings…), and a **◉ Capture right-click menu**: view captured videos, open / change the capture folder — the exe saves every capture automatically.

**1.6.2** — **Shapes ▸ Text** with the fonts installed on your PC (size · tracking · leading · left / centre / right, multi-line, spline outlines ready for Extrude, tube thickness that keeps its shape through corners), **Modify ▸ Bend** (axis · angle · direction · center · limits, a movable Gizmo center, with smart slices that cut just enough faces along the axis for a smooth bend), **Modify Poly ▸ Repoly** (no faces outside the shape when outlines overlap), an A–Z modifier list with **My Set** buttons, and **Sun ▸ Match HDRI**: turns the Sun light to the sun of the HDRI loaded in GI Render, and keeps it there while you turn the HDRI Rotation (shadows always match the sky).

**1.6.1** — a simpler **editing UI** (Modify Poly · Spline commands as buttons, options next to the mouse, Edit Geometry inside each level, spline Dot Select · Weld), lines drawn in the Left · Back · Bottom views on their own plane, an **Axis** for Extrude · Shell on splines (Auto = the view it was drawn in), **Boolean split** — subtract a zero-thickness surface from a solid or an open spline from a closed spline, Smart Loop Ctrl+Alt, an always-visible **Edit Pivot** tripod, Projection Spline that keeps hard edges, **Cloth** that keeps its shape when the triangle size changes, keeps concave outlines and keeps layers a thickness apart, and **drawing paper** A4–A0 at standard scales. Full list: [release notes](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest).

**1.6** — **Languages**: one exe for 한국어 · English · 日本語 · 简体中文 · Español, switched from the 🌐 button at the right of the menu bar (your scene stays open), **Automatic update**: the app checks GitHub for a new version and the exe downloads, verifies (SHA-256) and starts it for you, **Particles** (rect · circle · sphere emitters, source objects with Box / Simple / Full viewport display, rotation, collisions on the timeline), right-click a spinner’s ▲▼ for its default value, **Drawing** with isometric dimensions kept outside the object and Lines / Shade + Lines per view, **IES lights** that apply the file’s light shape · intensity · colour temperature. Full list: [release notes](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest).

**1.5** — **Road** tool with Korean road rules (lanes, junctions, crosswalks, road marks, on terrain), **Clay+** (new brushes, strokes · alphas, radial symmetry, layers, soft area, dynamic detail, clip), **FloorGen** with 13 parquet patterns and clean cuts, **SmartUV** (seams · Pelt · auto stitch · Cut / Stitch · Loop / Split UV · Arrange · UV editor with transform box and align icons), **Gravity** rigid / soft body simulation, **Sun Sky** environment, **Claude 3D** (image → model with studio / interior / architecture lighting), Scale gizmo plane handles with Shift+Scale new faces, a **Voxel** modifier (fill with boxes or any source object), **AI · SVG import** with **Optimize Shape** (clean splines with the fewest points), **VectorGen** (image → splines in Create ▸ Shapes), and Shift+drag polygon extrude that cleans up faces with no thickness. Full list: [Release notes](https://github.com/xxxxskyxxx/JOYCG-3D/releases/latest) · [CHANGELOG](CHANGELOG.md)

</details>

Every change of every version: [CHANGELOG.md](CHANGELOG.md)

## Features

- **Modeling** — primitives and splines, **Shapes ▸ Text** with the fonts installed on your PC, Modify Poly / Modify Spline editing (Extrude, Inset, Bevel, Chamfer, Bridge, Connect, Trim…), modifier stack (Spline Surface (loft sections · fill closed regions · Vertex / Spline sub-object levels · add sections), Slice (Cap · Free Slice), Bend, FloorGen (U / V Offset), Reset XForm, Multi Select, Projection Spline, Pattern surface tiling (tri · quad · hex), Shell, Noise…), Boolean, Mirror, Mask objects, SMART Utils ▸ Drop Surface; **SmartGrid** builds right on a surface; a create button keeps making the same object (right-click it ↪ = make one and go to Modify)
- **Selection** — Select Similar (objects with the same structure at any size, or matching elements), Dot Select (every N along a line, on every selected part), View Select (polygons facing the view within an angle, live while dragging), select a smoothing group by double-clicking its number
- **Languages · update** — 🌐 button in the menu bar: 한국어 · English · 日本語 · 简体中文 · Español, the choice is remembered and the scene stays open when you switch; automatic update check at start (Help ▸ Check for Updates… · Check for Updates at Start), the exe downloads the new version next to itself, checks SHA-256, reopens your scene in it and can delete the old exe
- **Particles** — Create ▸ Geometry ▸ Particles: rect · circle (0–180°) · sphere (0–360°) emitters, count · life · speed · gravity · drag, built-in shapes or several source objects, random size · rotation · spin, collisions with the floor and picked objects (bounce · stick · die), bake a frame into a Modify Poly
- **Road** — draw road centre lines with Korean road rules: lane counts and widths, centre line types, shoulders, highway median, bus lanes, junctions · T · L with rounded corners, traffic islands, automatic crosswalks and stop lines, lanes per segment with smooth tapers, composable road marks placed per lane, roads on terrain or with their own height
- **Clay Modeling** — sculpt any object like clay (Clay · Inflate · Smooth · Move · Flatten · Crease · Pinch · Mask · Detail, symmetry, pen pressure), Clay Buildup · Draw · Scrape · Polish · Layer · Carve · Clip brushes, strokes and alphas, radial symmetry, box / lasso masks, sculpt layers, soft area, dynamic detail and un-subdivide
- **FloorGen** — floor boards on any flat face or closed spline: Straight · Herringbone · Chevron · Double Herringbone · Brick · Stack · Checkerboard · Mosaic · Chantilly · Basket Weave · Double Basket · Versailles · Hexagon; holes and segmented planes cut cleanly, random Material IDs · UV · Rotate per board
- **Claude 3D** — middle-click the JOYCG 3D logo (hidden): images or a multi-view sheet (+ optional prompt) → a fabrication-minded model built from JOYCG 3D parts through your own Claude Code (Claude subscription · Windows exe only), with real-world UVs, materials from your PBR texture folder, an editable 1.5 mm product chamfer and lighting by category (product photo studio with sweep backdrop and softboxes · interiors keep their lights · architecture with Sun + Sky / HDRI)
- **Gravity** — Create ▸ Geometry ▸ Gravity: rigid (Hard) and soft body simulation on the Grid floor; add objects by click or box drag, hard presets set the weight (wood · plastic · steel · aluminium · glass · stone · rubber · styrofoam), soft presets jelly · rubber · sponge · cushion · clay with a softness slider; complex objects run on a light particle proxy
- **Sun Sky** — a Sun light turns the environment into a sky that follows the sun elevation (blue day · low sun · sunset · night) for GI renders and the viewport; an HDRI always wins
- **SmartUV** — a SmartUV modifier for any object (UV editor opens by itself, Modify Poly selections and Hard edges pass straight in): seams and Pelt (auto relax · texel size · auto stitch), Quick Peel, Loop UV (straighten a loop), Split UV (FloorGen boards in neat rows), Pack · texel · orient, move · rotate · align-to-edge the texture right on the object, Cut along edges / selection borders and Stitch polygons to their neighbours, a UV editor with Vertex · Edge · Polygon · Element selection, a scale / rotate transform box, align icons, checker map
- **Quad Remesh** — even quads that keep the shape; the desktop app runs the AutoRemesher 1.2.0 engine
- **Cloth** — real-time cloth: fabric presets, wind, collision, sewing, pins, freeze by selection; frozen parts can move or follow another object
- **Instances · Proxy · Groups** — Clone makes instances, display Full / Low Poly / Box / Wire Box, Scatter as GPU instances, Save as Proxy (.s3dproxy), Group menu (Ctrl+G · Open · Close · Add · Detach · Explode), auto Lights / Cameras layers
- **Copy** — Shift+drag, then set a count: fill between original and copy / more at the same spacing
- **Materials** — Material Editor (M) and **Node Material Editor** (Shift+M): PBR presets (matte · glossy · metal · mirror · glass · light), metal types whose colour you can change in Diffuse, **Coating** (amount %, colour, gloss roughness), transmission, **SSS**, **Displacement**, Roughness / Bump / Normal / Opacity maps, procedural **Noise · Gradient · Cell Pattern**, **Dirt** and **Distance** maps, Multi material with Material IDs, My Materials library, rendered previews, Random mapping, Color correct
- **Mapping modifier** — Box · Box Blur (soft seams) · Plane (Bend · Lattice) · Cylinder · Sphere · Spline
- **Viewport display** — **Sharp Edges**: crisp Show Edges · Wireframe lines with your own thickness and colours (Edge Settings…), Clay view with its own colour
- **GI Render** (F9) — GPU path tracing: soft shadows, bounced light, reflections, refraction, HDRI environment, AI denoise, LUT, 4K and print sizes (A4–A0, DPI) · **Lights**: Rect · Disk · Sphere · Spot with IES
- **Cameras** — Perspective / Orthographic, Camera Clipping (Near / Far), Interior / Exterior / Product presets, 2-point perspective (vertical correction), Safe Frame ratios
- **Animation** — timeline, ● REC auto key, keys for move · rotate · scale · parameters · cameras, Modify Poly shape keys, box-select / move / copy keys, RAM preview
- **Units** — m / cm / mm for length fields, transforms and the grid
- **Import · Export** — pick a format in File ▸ Import… / Export…: GLB (with animation) · FBX · OBJ · STL · PLY, AI · SVG vector import, video (MP4/WebM) · PNG sequence; file dialog with bookmarked folders
- **Auto Dim · Drawing** — CAD-style dimensions on 3D objects (⚡ automatic, editable, PNG / PDF), drawing sheet with aligned orthographic views (KS 3rd angle · 1st angle), hidden lines, centre lines, an automatic isometric view and dimension snapping
- **Mask Render** — toolbar **Mask**: mask layers made from objects or materials (Mask1, Mask2 …), each rendered as a white-object, black-background image with object · shadow · reflection · refraction options; saved as PNG · ZIP · PSD layers
- **AI Render (nodes)** (F10) — connect view capture · GI render · loaded images · references (material · mood · object · person) · prompt · image / video generators on a node canvas; results side by side with A / B compare; the timeline ◉ Capture records your view moves as a video source; **↺ Reset** clears the graph and starts again from the image template
- **AI Render** — images and videos in one window
  - Google Gemini (image) · **Google Veo (video)**
  - **Higgsfield Login** (plan credits, exe only) — model lists load automatically
  - **Nano Banana 3** (Google key · Higgsfield login) — 8K, a transparent background straight from the prompt, thinking level, web / image search, up to 14 reference images
  - **🍌 NB3 tools** (a window under any result, or nodes) — upscale 2K · 4K · 8K, remove background, layer split, layered SVG, depth / normal map, fix with a mask; next steps are suggested from the prompt (upscale and layer split need a Google key)
  - **💾 PSD / ZIP** — the original, each layer split (as a group) and the other results as Photoshop layers in one file, with the Mask Render masks in a hidden group
  - AI video from the animation capture (first / last frame + reference clip), before/after compare, viewport overlay, edit marks, 1–4 images per run
- **AI connection (MCP)** — Claude Code · Claude Desktop · ChatGPT desktop · Codex build and check models in JOYCG 3D through its tools (exe only · see below)

| Node Material Editor | Clay Modeling |
|---|---|
| ![Node Material Editor](docs/images/nodes_en.jpg) | ![Clay Modeling](docs/images/clay_en.jpg) |
| **Animation** | **AI Render (nodes)** |
| ![Animation](docs/images/anim_en.jpg) | ![AI Render](docs/images/aivid_en.jpg) |
| **Road** | **FloorGen** |
| ![Road](docs/images/road_en.jpg) | ![FloorGen](docs/images/floorgen_en.jpg) |
| **SmartUV** | **Gravity** |
| ![SmartUV](docs/images/smartuv_en.jpg) | ![Gravity](docs/images/gravity_en.jpg) |


## AI connection (MCP) — Claude Code · Claude Desktop · ChatGPT desktop · Codex

1. Start **JOYCG3D_v2.0.3.exe** (or the installed version) once. It finds Claude Code, Claude Desktop and ChatGPT desktop / Codex on this PC and registers the `joycg3d` MCP server in them (Windows PowerShell bridge — nothing else to install).
2. Restart Claude Desktop / ChatGPT desktop completely (Claude Code: start a new conversation).
3. Ask: *“Build a mid-century lounge chair in JOYCG 3D and check it from the front and the side.”*

The AI reads the JOYCG modeling method (`get_guide`), builds with `build_model`, looks at its work with `capture_view` and fixes it. Every change is one Undo step in JOYCG 3D. **Help ▸ AI connection** (or the **● AI** button in the menu bar) shows the connections, turns them on or off and lists recent calls. The server listens only on `127.0.0.1:47317`; the HTML version has no AI connection.
## Help

- In the program: **Help ▸ Feature guide (with pictures)** · hotkey list **F1**
- Separately: [docs/JOYCG3D_Help_EN.html](docs/JOYCG3D_Help_EN.html) (download and open in a browser)

## Requirements

- **exe**: Windows 10 / 11 (64-bit)
- **HTML**: current Chrome or Edge (WebGL 2)
- AI features need an internet connection and your own account / API key for each service.

## About the AI services

- API keys and login tokens are **stored only on your PC** and are never sent to the JOYCG 3D developer.
- Generation costs (credits) and terms of use are those of each service (Google, Higgsfield).
- Higgsfield account login (higgsfield.ai) works **in the exe only**.

## License

**Freeware** — free for personal and commercial work. Everything you create with the program is yours.
Selling, modifying / redistributing or reverse-engineering the program itself is not allowed. See [LICENSE.md](LICENSE.md).

Open-source components: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) (three.js, three-bvh-csg, three-mesh-bvh, three-gpu-pathtracer, oidn-web, Electron, AutoRemesher — MIT)

3ds Max is a trademark of Autodesk, Inc. JOYCG 3D is an independent product, not affiliated with Autodesk. Google, Gemini, Veo, Higgsfield and Claude (Anthropic) are trademarks of their respective owners.

## About this project

I built JOYCG 3D as a personal project for my own 3D modeling and AI rendering work, together with Claude (Anthropic), an AI coding assistant. I did the planning and testing, and the code was written through conversations with Claude. JOYCG 3D is an independent program and is not affiliated with Anthropic.

## Author

**xxxsky** · YouTube [joycg](https://youtube.com/joycg) · [Naver Cafe](https://cafe.naver.com/xxxsky)
