---
title: The Workspace
layout: default
nav_order: 2.7
---

# The Workspace
{: .no_toc }

Everything you do with a project happens on one page, the **Workspace**: your project as a tree on the left, the aircraft in 3D in the middle, and the properties of whatever you have selected on the right.

![The Workspace with a livery loaded: the project tree on the left, the aircraft in the middle and the selected texture's properties on the right](assets/images/workspace-overview.png)

1. TOC
{:toc}

---

## The tree

Everything in the project is one tree:

- **The project** at the top. Select it to rename the project in its title, and to edit its **Package** details, the fields that go into `manifest.json`. They save as soon as you leave each box, and the app re-reads `manifest.json` first, so an edit you made to that file by hand is never overwritten. Its **Liveries** section lists every livery: click a name to load it, use the buttons on its line to duplicate or delete it, or select **Add new livery** on the section's heading.

  ![The project's properties: its Liveries list, Overview, Package and Advanced sections](assets/images/workspace-project-sheet.png)

- **Each livery** below it. One livery is *loaded* at a time: it is the one you are working on, the one drawn in the viewport, and it is marked by an accent bar down the left edge of its rows. Double-click another livery, or right-click it and choose **Load livery**, to switch.
- **Under the loaded livery**, one node for each part of a livery:
  - **Aircraft model**: every part of the aircraft, with controls to hide parts from the preview and from your thumbnails. See [The viewport](#the-viewport).
  - **Aircraft animations**: saved poses of the aircraft's own animations, such as gear down, controls centred or canopy open. Select a pose to show it in the viewport. Poses belong to the aircraft, so every livery and project on it shares them. The **?** in the sheet's header opens **How poses work**, a short guide.
  - **Reference images**: drawings of the aircraft to line your markings up against. See [Reference images](#reference-images).
  - **Model**: your own 3D model, if the livery has one, and its **Mesh decals** folder. See [Mesh liveries]({{ '/mesh-liveries.html' | relative_url }}) and [Mesh decals]({{ '/mesh-decals.html' | relative_url }}).
  - **Textures**: one row per texture, each with a small thumbnail of your artwork. Hover a row for a larger preview. See [Creating liveries]({{ '/creating-liveries.html' | relative_url }}).
  - **Thumbnails**, **Registration number**, **Details** and **Availability**.
- **Add new livery...** is always the last row under the project, and **Add textures...** the last row in every Textures folder.

Select any row and its properties appear on the right, with the name at the top and the row's main actions as buttons beside it. Sections you rarely need, such as **Advanced**, start folded, and the app remembers which ones you open. Right-click a row for everything you can do with it. To rename a livery, a project, a mesh decal or a pose, edit its name at the top of its properties. A mesh decal or a pose can also be renamed in the tree: click its name again after a moment, press **F2**, or select **Rename** on its menu. Icons are coloured by type, the way Blender colours its outliner; if you prefer plain icons, turn on **Monochrome icons** in [Settings]({{ '/configuration.html' | relative_url }}).

Opening a project takes you back to the row you last had selected, or to the loaded livery's Textures folder. A project with no liveries yet goes straight into adding one.

### Opening folders in Windows Explorer

Right-click the row the folder belongs to:

- **The project row**: Open workspace folder, Open built package folder, Open base aircraft folder.
- **A livery row**: Open livery artwork folder, Open deployed livery folder.
- **Aircraft model**: Open base aircraft folder.

Folder paths shown in the properties panel also have their own **Copy** and **Open** buttons.

### Duplicating a livery

Right-click a livery and select **Duplicate livery...**, or use the same button at the top of its properties, then choose what kind of copy:

- **Full copy:** copies the textures. The two liveries are independent from then on.
- **Share this livery's textures:** the copy has no textures of its own and uses this livery's through its fallback, such as for a second registration on the same paint scheme.

Give the copy a **Name** that no other livery in the project uses, and a **Registration**. A copy that shares textures can take them later: right-click it and select **Copy textures from** the original.

### Deleting a livery

**Delete livery...** is the last item when you right-click a livery, and a button at the top of its properties, behind a red confirmation. It removes the livery from the project, deletes its built folder and deletes its source artwork.

If other liveries use its textures through their fallback, the confirmation names them, because they would show the base aircraft's textures in their place. **Copy textures and delete** copies the textures into those liveries first, **Delete only** deletes it as it is, and **Cancel** keeps it.

---

## The viewport

The middle of the Workspace shows the aircraft in 3D, with your own artwork on it. It updates by itself when your artwork changes in the app, after **Extract from aircraft**, **Generate placeholder** or **Clear image**. After saving a repaint in Photoshop, select **Refresh** on the viewport's toolbar.

If the model is not loaded yet, select **Load aircraft model**. Large aircraft take several seconds to read, and the rest of the app stays usable meanwhile. [Settings]({{ '/configuration.html' | relative_url }}) can load it for you whenever a project opens.

![The viewport with a part selected: outlined on the aircraft, its row revealed in the tree and its details on the right](assets/images/viewport-selection.png)

- **Click a part** to select it. Its row is revealed in the tree, and its name, model file, material and textures appear on the right. Selecting a row in the tree selects the part in the viewport too.
- **Ctrl-click** adds a part to the selection or takes it out. **Drag a box** to select everything it touches; hold **Shift** to take only parts entirely inside the box, or **Ctrl** to add to the selection. Clicking empty space clears it.
- **Auto-scroll**, above the tree, opens the tree at a part's row and scrolls to it when you click the part in the viewport. With it off, the row is still selected but the tree stays where it is; right-click the part and select **Show in tree** to go to it. Mesh decals always scroll into view.
- **Parts your livery paints** carry a small paintbrush on their icon in the tree: a full one on a painted part, a faded one on a group that holds some painted parts.

### Hiding parts

Every part in the Aircraft model node has two columns:

- **The eye** hides a part from the preview, so you can see past it while you paint. It never changes what gets built.
- **The camera** leaves a part out of your rendered thumbnails, for example ground equipment, covers or a pilot.

**H** hides or shows the selected parts, **Ctrl+Z** undoes, and the viewport's right-click menu does the same. **Restore all painted parts** on the Aircraft model row brings back any painted part you hid. Your choices are remembered per aircraft.

### Preview modes

The toolbar switches between three views of the same aircraft:

- **Livery preview**: your artwork, with the eye column's hidden parts left out.
- **Thumbnail preview**: exactly the parts your rendered thumbnails will include. Here **H** hides a part from the thumbnails.
- **Coverage preview**: colours every part by where its textures come from: your livery, the base aircraft, or nowhere, using the simulator's own pink for anything missing. See [Texture fallbacks]({{ '/creating-liveries.html' | relative_url }}#texture-fallbacks).

Elsewhere on the toolbar:

- **Hidden objects** shows **both** visible and hidden parts (hidden ones ghosted), **only visible** parts, or **only hidden** parts, which is the quickest way to bring back something you hid by mistake.
- **Aircraft visibility** draws the rest of the aircraft as solid grey, a faint ghost, or not at all.
- **Projection** switches between perspective and orthographic, a flat view with no foreshortening for judging whether a stripe is straight.
- **Zoom to fit** and **Zoom to selected** frame the view, and **Refresh** re-reads your painted textures and your livery's model after you save or re-export them.

### Display options

- **Shading**: Wireframe, and Colour by material, which gives every material its own colour.
- **Lighting**: Studio, Even and Dramatic, all of which light the underside too, so you can check gear bays and belly panels. **Base colour** shows the livery's textures and decals unlit, in their true colours, for judging a colour without shading.

![The same view under Studio lighting](assets/images/workspace-lighting-studio.png)

![The same view in Base colour](assets/images/workspace-lighting-base-colour.png)
- **Normal depth**: how strongly normal maps are applied. Turn it down until it matches what you see in MSFS.
- **Model alignment**: how your livery's own model is placed. See [Mesh liveries]({{ '/mesh-liveries.html' | relative_url }}).
- **Tree**: **By file** lists every part under its model file. **Node hierarchy** lists them the way the aircraft's developer built them, each part under the node it hangs from. Long chains of empty nodes are merged into one row, and hiding a part hides everything inside it.
- **Overlays**:
  - **Statistics**: a table in the corner of the view: the model, its geometry, textures and decals, and video memory. With a mesh decal selected, it also shows that decal's triangle count. The **Video memory** figure in the top corner always shows. It is the app's real video memory use, read from Windows, and turns amber if the scene is getting heavy.
  - **Mesh decal wireframe**: draws the selected [mesh decal's]({{ '/mesh-decals.html' | relative_url }}) triangles faintly over it. On by default, and only offered when the livery has mesh decals.
  - **Floor**: a faint metre grid on the ground under the aircraft, for a pose that is on the ground.

### Centre of rotation

The view normally turns about what it is looking at. To turn about one spot instead, such as a door you are working on, **Alt+middle-click** it, or right-click it and select **Orbit about here**. A marker shows the centre. **Full stop** frames the selection and turns about its centre. **Home**, **Shift+F**, or **Reset centre of rotation** on the right-click menu puts it back; Shift+F leaves the camera where it is.

Glass is drawn see-through and glossy in every view, so windows never hide the cockpit.

{: .note }
> Parts your livery does not repaint are shown in plain grey, not in the aircraft's own paintwork. In the simulator those parts fall back to the base aircraft's textures, so the preview answers "where does my paint land, and is it the right way up" rather than "what will this aircraft look like on the ramp".

### The navigation triad

The triad in the bottom right corner of the viewport turns the view to a standard side. A faint aircraft at its centre shows which way the aircraft faces.

- **Click a circle** to look from that side. Click the circle that already faces you for the opposite view.
- **Drag** the triad to turn the view.
- **Right-click** it to choose its **Labels**, **Axes (X, Y, Z)** or **Aircraft sides (F, B, L, R, U, D)**, to go to **Front**, **Back**, **Left side**, **Right side**, **Top**, **Bottom** or the **Opposite view**, and to switch between **Perspective** and **Orthographic**. The menu shows each view's number pad key.

![The navigation triad and its right-click menu](assets/images/viewport-triad.png)

### The breadcrumb

When you select a part, a row of arrow-shaped chips appears at the top of the viewport showing where it sits: the part, the node it hangs from, its model file and the aircraft.

![The breadcrumb over the viewport, with a material chip open](assets/images/model-breadcrumb.png)

- **Click a chip** to select that level. **Double-click** to zoom to it.
- **The small arrow** in each chip lists what is inside it. Hover an entry to see it highlighted on the aircraft.
- After a single part, a **material chip** lists the textures that part uses. A texture already in your livery takes you to its row; one that is not opens Add textures with it already selected.
- **Right-click a chip** for the same menu as its row in the tree. **Alt+Up** selects the level above, and **Esc** clears the selection.

### Find in aircraft model

**Ctrl+F**, or the box above the tree, finds parts by name. Type part of a name and every match is outlined on the aircraft, with a count. Then **Select all**, **Hide all** or **Show all** act on every match at once, and each is one step for Ctrl+Z.

![Find in aircraft model, with several matching parts outlined in the viewport](assets/images/find-in-model.png)

### Reference images

A reference image is a drawing of the aircraft from one side, such as a page of a painting guide, shown in the viewport to line your markings up against. It is never painted onto the aircraft and never goes into the livery.

1. Right-click **Reference images** under the livery and select **Add reference image**, then the view it shows: **Front**, **Back**, **Left side**, **Right side**, **Top** or **Bottom**. Pick a PNG, JPEG or WebP file. Each view takes one image.
2. Right-click the image's row and select **Align to aircraft**. The view turns to the image. Click a point on the image, then the same point on the aircraft, such as the tip of the spinner. Do the same with a second point far from the first, such as the tip of the rudder. The image is scaled, turned and moved to match. **Esc** cancels.

A reference image shows only in the orthographic view, looking straight along its side; turn to it with the [triad](#the-navigation-triad) or the number pad. It shows in Texture Paint too. Clicks go through it to the aircraft, so it never gets in the way of painting or placing decals.

![A left side reference image in front of the aircraft in the orthographic view, with the reference images button on the toolbar beside Projection](assets/images/viewport-reference-image.png)

![A reference image's properties: its preview and its Placement section](assets/images/reference-image-sheet.png)

- **The image's properties**: **View**, **Position** (**In front of the aircraft** or **Behind the aircraft**), **Flip**, and for fine adjustment **Width (metres)**, **Rotation (degrees)**, **Horizontal offset (metres)** and **Vertical offset (metres)**. The buttons at the top are **Align view to image**, **Align to aircraft**, **Replace image file...** and **Remove reference image**.
- **Show or hide them all** with the reference images button on the viewport's toolbar, beside **Projection**. Its arrow sets their **Opacity**. The button shows only when the livery has a reference image. The **Eye** on the Reference images row does the same, and the Eye on an image's row hides that one.

![The reference images button on the viewport toolbar, with its Opacity slider open](assets/images/reference-images-opacity.png)

The app keeps a link to your file, not a copy. If the file moves, the image's properties say **File not found.**, with **Locate file**.

---

## Paint kit models

An aircraft the simulator protects has no 3D view of its own. If its developer publishes a paint kit with a 3D model, you can import that model to paint on instead.

![The padlock prompt with Import model...](assets/images/workspace-paint-kit-import.png)

1. Select **Import model...** on the viewport's padlock prompt, and pick the kit's model: glTF, GLB or FBX.
2. A **Paint kit model** row appears under the aircraft's row, above the liveries. Its properties show the file's path, with **Replace...** and **Remove** at the top.
3. **Kit materials** lists the kit's materials that have no match among the aircraft's textures, and any you changed, with how many were **Matched by name**. Choose a texture for each one that needs it.

![The Paint kit model row and its Kit materials](assets/images/workspace-paint-kit-model.png)

Select a part of the kit model to see its **Kit material** and what it is **Painted with**: one of the aircraft's textures, or **Not painted (grey)**. Change it there if the match is wrong.

On the kit model, [Texture Paint]({{ '/texture-painting.html' | relative_url }}) and clicking a part to add its texture work as usual. Extract UV map, thumbnails and the coverage check don't, and the aircraft can't be posed. The kit's model can differ from the aircraft in the simulator, so check the result there.

If the model file has moved, the prompt offers **Locate model...** instead. **Remove** keeps your Painted with choices, in case you import the model again.

---

## Working with the simulator closed

Stock and Marketplace aircraft are read through the simulator's Virtual File System (VFS), which is only there while the simulator runs. The toolkit can keep its own processed copy of each of these aircraft's 3D models, so that once you have loaded one, it shows in the viewport and in Add textures with the simulator closed, and mesh liveries for it still build.

The first time a VFS aircraft's model finishes loading, the app asks whether to keep these copies:

![The question the app asks once: Cache 3D models of VFS aircraft?](assets/images/model-cache-prompt.png)

It asks only once; you can change your answer, move the cache or clear it in [Settings]({{ '/configuration.html' | relative_url }}#vfs-model-cache).

When the viewport shows an aircraft from its saved copy, the **Aircraft model** row says so with a small disk mark. Hover it to see when the copy was saved:

![The Aircraft model row with its disk mark, and the tooltip saying the aircraft is shown from the offline copy because the VFS isn't connected](assets/images/model-cache-disk-mark.png)

A saved copy may be out of date if the simulator has since updated the aircraft. The next time the aircraft is shown with the VFS connected, the copy is refreshed.

Only the 3D models are kept, never textures, so **Extract from aircraft**, **Extract UV map**, **Render thumbnails** and the [Paintkit Builder]({{ '/paintkit-builder.html' | relative_url }}) still need the simulator running for these aircraft. Encrypted aircraft are never cached.

---

## Mouse and keyboard

The mouse and key hints are always along the bottom of the viewport. The mouse controls follow Blender by default. If you are used to Substance 3D Painter, choose it under **Viewport navigation** in [Settings]({{ '/configuration.html' | relative_url }}#3d-models); it applies to the 3D view and the 2D paint panel alike. The full set:

| Action | Mouse (Blender) | Mouse (Substance 3D Painter) | Keyboard |
|---|---|---|---|
| Rotate | Middle button drag | Alt + left drag | Arrow keys, or number pad 2, 4, 6 and 8 |
| Pan | Shift + middle button drag | Alt + middle drag | Ctrl + arrow keys, or Ctrl + number pad 2, 4, 6 and 8 |
| Front, right or top view | | | Number pad 1, 3 or 7 |
| Back, left or bottom view | | | Ctrl + number pad 1, 3 or 7 |
| The opposite of the current view | | | Number pad 9 |
| Switch between perspective and orthographic | | | Number pad 5 |
| Zoom | Wheel, or Ctrl + middle button drag | Wheel, or Alt + right drag | Z to zoom in, Shift+Z to zoom out |
| Frame the whole aircraft | | | Home |
| Frame the selection, or everything with nothing selected | | | F |
| Frame the selection, and turn about it | | | Full stop |
| Put the centre of rotation back | | | Shift+F |
| Turn about a point | Alt + middle-click, or right-click > Orbit about here | |
| Select | Left click, Ctrl-click to add or remove, drag a box | |
| Hide or show the selection | Right-click menu | H |
| Undo | | Ctrl+Z |
| Find parts by name | | Ctrl+F |
| Select the level above | | Alt+Up |
| Clear the selection | Click empty space | Esc |

The keyboard controls work on a trackpad, which has no middle button. The number pad works as in Blender, with either mouse setting, and needs NumLock on. A number pad view turns the camera about the centre of rotation and keeps its distance.

---

## Tasks

Adding a livery and adding textures are guided **tasks**. While one runs, the task's own list takes the tree's place and the viewport stays beside you, set up for the job. **Previous** and **Next** move between steps without losing anything; **Esc** or the back arrow cancels. See [Creating liveries]({{ '/creating-liveries.html' | relative_url }}).

**Compile**, at the top of the Workspace and on the project row's right-click menu, opens the build screen in place of the Workspace. The back arrow, the project name at the top, or **Esc** returns you to where you were. See [Compiling]({{ '/compiling.html' | relative_url }}).

### Texture Paint

**Paint texture** on a texture, or on a part of the aircraft, changes the Workspace into [Texture Paint]({{ '/texture-painting.html' | relative_url }}): the tree folds away, a 2D panel takes the left half and the aircraft stays in 3D on the right. The header shows **Save**, **Discard** and **Done**, and Compile is locked until you leave.

---

## Messages and saving

Status and warning messages float over the top right of the viewport, so nothing jumps as they appear. A success message closes itself after a few seconds (hover it to keep it). Warnings stay amber and errors red until you close them.

Almost everything saves as you make the change: the project's details and a livery's Details when you leave a box, texture flags, the paintkit folder, fallbacks, registration numbers and textures straight away. While a livery's or the project's settings are selected, **Ctrl+Z** undoes the last of these changes. **Availability** is the one that waits for you: select **Save availability** at the bottom of its properties, and the app asks before you leave it with a change not saved.
