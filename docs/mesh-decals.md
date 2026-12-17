---
title: Mesh decals
layout: default
nav_order: 3.6
---

# Mesh decals
{: .no_toc }

A **mesh decal** is a logo, sign, placard, line of text, stripe, area of colour or painted-on door outline added to the aircraft as thin geometry just off its skin, instead of being painted into its textures. An SVG decal, a text, a path or an area stays sharp however close you get. A PNG decal is still an image, but it covers only its own small patch of the aircraft, so it can carry far more detail there than the aircraft's own texture. None of them needs a 3D modelling tool: you pick a decal from the library, give the toolkit an SVG or a PNG, type a text or draw a path or an area, and the toolkit cuts it to the shape of the skin and builds it with your livery.

![A mesh decal placed on the aircraft, with its properties on the right](assets/images/mesh-decals-overview.png)

1. TOC
{:toc}

---

## Which aircraft

Mesh decals work on **MSFS 2024 aircraft**, both monolithic and modular, including stock aircraft read through the Virtual File System, and on **MSFS 2020 aircraft**, where they need the MSFS 2020 SDK to compile. On a monolithic aircraft whose model has no node ids, the identifiers the simulator merges by, decals are attached instead of merged (see [Mesh liveries]({{ '/mesh-liveries.html' | relative_url }}#when-the-toolkit-falls-back-to-attaching)). They are not available for aircraft the simulator protects (Marketplace purchases usually are), or for modular aircraft with no node ids. On those, the **Mesh decals** row is greyed out and says why. See [Supported aircraft]({{ '/supported-aircraft.html' | relative_url }}).

---

## Kinds of mesh decal

- **An SVG** becomes one solid colour per shape, with no texture, so its edges stay clean at any size. Solid colours and linear gradients are supported. This suits logos and lettering.
- **A PNG** becomes one textured rectangle, much sharper than the aircraft's own texture, for small signs and placards. The image can be up to 4096 pixels on each side; the toolkit never resizes it. A PNG can also have its own [comp and normal maps](#comp-and-normal-maps).
- **A text** is a line of lettering in any font installed in Windows, such as a registration. It is shapes like an SVG, so it stays sharp, and you can change the text at any time. See [Text](#text).
- **An area** is one colour inside a curve you draw on the aircraft, such as a belly colour. Its edge is geometry, so it stays sharp however close you get, and it runs cleanly across texture seams. See [Drawing an area](#drawing-an-area).
- **A path** is a stripe of one colour along a line you draw on the aircraft, such as a stripe up the tail. Its width can change along it, and it can have shaped ends and an outline. See [Drawing a path](#drawing-a-path).
- **A rounded rectangle** is a band of colour round a rounded rectangle you place on the aircraft, such as the outline of a painted-on door. Its edges and corners can be moved, bent and shaped. See [Rounded rectangles](#rounded-rectangles).

{: .note }
> Convert any text to paths in your vector editor before you export an SVG, or the text can't be shown. For a line of text on its own, use [Add text](#text) instead.

---

## Adding a mesh decal

Load the livery's aircraft in the viewport. In the [Workspace]({{ '/workspace.html' | relative_url }}) tree, open the livery's **Model** node, then the **Mesh decals** folder, and select **Add mesh decal...** (or right-click the folder). Then choose:

- **From library**: opens the [decal library](#the-decal-library) beside the 3D view.
- **From image...**: an SVG from a link or a file, or a PNG from a file. See below.
- **Draw area**: see [Drawing an area](#drawing-an-area).
- **Draw path**: see [Drawing a path](#drawing-a-path).
- **Rounded rectangle**: see [Rounded rectangles](#rounded-rectangles).
- **Add text**: see [Text](#text).

![The Add mesh decal menu](assets/images/mesh-decals-add-menu.png)

### From an image

1. In **Link or file**, paste a link to an SVG file or a Wikimedia Commons file page, or select **Browse...** to pick an SVG or PNG file. A link must be to an SVG; save a PNG and add the file instead. Give the decal a **Name**.
2. Click the aircraft where the decal should go. **Esc** cancels.

![The Add mesh decal dialog](assets/images/mesh-decals-add.png)

The toolkit keeps its own copy of the file in the livery's workspace. A PNG also stays linked to the file you picked, so when you change the image, the decal updates (**Reload image**, on its **Artwork** section, checks again).

### What an SVG can't use

A mesh decal is flat shapes, so some SVG features can't be shown:

- **A radial, repeating or partly transparent gradient** stops the SVG being added. Use linear gradients instead.
- **Other features**, such as an SVG's own masks, are ignored. The dialog warns you first and lets you **Add anyway**, and the decal's **Differences from the SVG file** section lists what was ignored. To trim a decal, give it a [mask](#masks) instead.

---

## The decal library

The decal library opens beside the 3D view while the **Mesh decals** folder or a decal is selected, and when you choose **From library**. It is the same folder as Texture Paint's [sticker library]({{ '/texture-painting.html' | relative_url }}#stickers), showing its PNG and SVG files and its library decals. **Samples** holds the decals that come with the app, and **My library** your own. The arrow folds the pane to a narrow bar, and it floats over the 3D view, so the aircraft doesn't move when it opens.

![The decal library beside the 3D view, with the Details samples showing](assets/images/mesh-decals-library.png)

- **Click** a tile, then click the aircraft where the decal should go. **Esc** cancels.
- Or **drag** a tile onto the aircraft. Letting go off the aircraft, or outside the view, cancels it.

A loose PNG or SVG in **My library** becomes a library decal the first time you place it: the file moves into a new folder of its own. To do this without placing it, right-click the file and select **Make decal**.

### Library decals

A library decal is a folder whose name ends in `.ltdecal`, holding its artwork and the width it starts at, and for a PNG, its finish and maps. You can share one by copying its folder. Right-click a library decal and select **Edit decal...** to change it:

- **Width (metres)**: the width a new decal starts at on the aircraft.
- **Finish** (PNG only): **Roughness** and **Metallic**, as on a [placed decal](#colours-finish-and-draw-order).
- **Maps** (PNG only): a **Composite map** and a **Normal map**, each with **Add...**, **Change...** and **Remove**.
- **Other PNG files**: PNGs in the folder that aren't the artwork or a map. Select **Use as comp** or **Use as normal** for each. The toolkit never guesses a map from its file name.

Changes are saved at once. A decal you have already placed keeps its own copy until you refresh it (see below).

Samples are read-only. Right-click one and select **View decal...** to see how it is set up, then **Copy to my library** on its sheet to make a copy you can change.

![A sample decal's sheet: its width, a finish from its comp map, and its comp and normal maps](assets/images/mesh-decals-edit-decal.png)

### Comp and normal maps

A PNG decal can have two maps of its own, shown in the 3D view and in the simulator:

- **A comp map** gives the decal its own roughness, metal and ambient occlusion, packed one per colour channel as in the aircraft's own composite textures. It replaces the Finish settings, which then show **From the composite map**.
- **A normal map** gives the decal its own bumps, such as the rim of a static port.

Each map needs the artwork's proportions, and is resized to the artwork's size in the build. **Samples > Details** has four static ports with both maps, to show how they work.

A PNG decal you placed has the same two maps in the **Finish** section of its properties: **Composite map** and **Normal map**, each with **Add...**, then **Change...** and **Remove**. So a decal added from an image file doesn't have to go through the library first.

### A placed decal and the library

A decal placed from the library shows **From library** with the library decal's name in the **Information** section of its properties. Three buttons sit on its **Artwork** section's heading:

- **Refresh from library** reads the library decal again, after you change its files or its settings.
- **Replace from library** waits for you to select another tile, and puts that tile's artwork in place of this decal's. The decal keeps its place and width. **Esc** cancels.
- **Save to library** saves the decal's artwork, maps, width and finish as a new library decal in **My library**, named after the decal. Setting a decal up on the aircraft and then saving it is the easy way to a good library decal.

Refresh and Replace are each one step for **Ctrl+Z**. SVG and PNG decals have these buttons; texts and areas don't.

---

## Text

**Add text**, on **Add mesh decal...**, adds a line of lettering as a mesh decal. The new text follows the pointer; click the aircraft to place it, then type the text on its properties.

![A text mesh decal on the aircraft, with its Text and Colours settings](assets/images/mesh-decals-text.png)

- **Text**: **Text**, **Font** (any font installed in Windows), **Letter height (cm)**, the height of a capital letter, **Letter spacing (%)** and **Skew**, which leans the letters, for a font with no italic.
- **Colours**: **Fill**, **Outline**, **Outline thickness (cm)** (0 for none) and the outline's **Corners**, **Round** or **Sharp**.

These are the same settings as text in [Texture Paint]({{ '/texture-painting.html' | relative_url }}#text). **Ctrl+wheel**, or **[** and **]**, changes the letter height. Everything else, from placing and masks to finish and draw order, works as for any mesh decal.

The text is fixed when the livery is compiled. For a number the simulator sets for each aircraft, use [Registration numbers]({{ '/creating-liveries.html' | relative_url }}#registration-numbers) instead. If a text's font is no longer installed, only its font can be changed until you choose one that is.

---

## Drawing an area

![Draw Area: the drawing view on the left, the aircraft on the right](assets/images/mesh-decals-draw-area.png)

1. In the **Mesh decals** folder, select **Add mesh decal...**, then **Draw area**. The Workspace switches to **Draw Area**: a flat drawing view on the left, with a blue edge, and the aircraft in 3D on the right. You place points only in the drawing view; the 3D view shows the result and turns as usual.
2. Choose a **View**: **Left**, **Right**, **Top**, **Bottom**, **Front** or **Back**.
3. With the **Pen** (**P**), click the aircraft to add points. The fill updates as you go.
4. Select **Done** at the top right of the page, or press **Esc**. **Discard** leaves without keeping your changes, and asks first if anything changed.

An area is mirrored: you draw one side, and the other side follows. To change an area later, select **Edit area** on its row's menu or at the top of its properties.

In the drawing view, the wheel zooms, a right or middle drag pans, and **Ctrl** with a middle drag zooms too.

**Show textures** shows the livery's own textures on the parts it paints, and the rest grey, so you can trace an area along a line already in the livery, such as a cheat line. It is off by default, and the toolkit remembers your choice.

![Draw Area with Show textures on, an area traced along the livery's paint](assets/images/mesh-decals-area-show-textures.png)

### The centre line

- In **Top**, **Bottom**, **Front** and **Back**, the centre line is drawn, and a point close to it snaps onto it and shows a diamond. Hold **Alt** while dragging to keep a point off it.
- With **both** ends of the curve on the centre line, the two sides join into one area across the aircraft, such as a belly. With **neither**, each side is a patch of its own. With only one end on it, the area isn't finished, and **Done** says why.
- In **Left** and **Right**, a point on the centre line slides along where the skin meets it, so you can take it round the nose or over the roof. It can't leave the centre line there: drag it sideways in **Top**, **Bottom**, **Front** or **Back** for that.

### Editing points

- **Edit points** (**A**) drags points and never adds them. With the **Pen**, clicking the curve inserts a point.
- **Shift** lines a new point up with the one before it, and keeps a dragged point on its row or column.
- **Double-click** a point, or **Alt+click** it, to make it a sharp corner or smooth again.
- Right-click a point for **Corner** and **Delete**. For a mirrored point, **Unlink** lets each side move on its own, **Link again** puts them back together, and **One side only** keeps it on one side. **Ctrl+click** adds a point on the side you click only.
- **Delete** removes the selected point, and **Ctrl+Z** undoes the last change to the points.
- A point drawn grey and dashed faces away from this view. Hover over it to see which view to edit it from.

### What it covers

- **Flip fill** fills the other side of the line. A curve splits the parts it is drawn on in two, and an arrow in the drawing view points into the side that is filled.
- **Part scope** lists the parts the area covers: the parts your points land on, and their twins on the other side. In the area's properties, select **Add parts** on the right of the **Part scope** heading, then click parts on the aircraft to add or remove them. An **Adding parts** bar shows at the top of the viewport until you select **Done** or press **Esc**. **Show all parts** in the drawing view shows the parts the area isn't on as well.
- The area's **Fill** section holds its **Colour**, which shares Texture Paint's recent colours and favourites, with **Flip fill** on its heading. **Finish** works as for any mesh decal (see below), and **Draw order** is under **Advanced**.

![An area along the underside of the aircraft, with its properties: Fill, Finish, Part scope and Advanced](assets/images/mesh-decal-area.png)

{: .note }
> Areas are designed round a single fuselage. On a twin-boom aircraft or a flying wing, an area may come out partly drawn, or not at all, so check it in the 3D view before compiling.

---

## Drawing a path

A path is drawn straight on the aircraft in the 3D view.

![Drawing a path up the fin with the Pen](assets/images/mesh-path-draw.gif)

1. In the **Mesh decals** folder, select **Add mesh decal...**, then **Draw path**. The Workspace switches to **Draw Path**, and the tree and properties close to give the 3D view room.
2. With the **Pen** (**P**), click the aircraft to add points. Clicking the path inserts a point. Clicking the first point of a path with three or more points closes it.
3. Press **Enter**, or double-click, to end the line.
4. Select **Done** at the top right of the page. **Discard** leaves without keeping your changes.

A path needs at least 2 points. A new path starts with the last path's settings. To change a path later, select **Edit path** at the top of its properties.

### The centre line

While you draw, the aircraft's centre line is drawn on the skin, and a point close to it snaps onto it, with a red ring where it will land. Hold **Ctrl** to keep a point off it, or drag a point away to free it. A mirrored path that crosses the centre line, or ends on it, joins its other side smoothly there, as one arch. Make the point a **Sharp corner** for a mitred join, a V.

![A path snapping to the centre line over the top of the fuselage](assets/images/mesh-path-centre-line.png)

### Editing points

- **Edit points** (**A**) drags points, widths and the tangent handles, and never adds points.
- Right-click a point for **Sharp corner** (or **Alt+click** it), **Reset handles** and **Split at crease**.
- Where the path crosses a sharp crease in the skin, such as the edge of a fin, the toolkit puts a joint there, shown as a gold diamond. It slides only along the crease. Clear **Split at crease** on it to move it freely.

![Sliding a gold joint along a crease](assets/images/mesh-path-crease.gif)

### A path's properties

- **Fill**: the path's **Colour**.
- **Shape**:
  - **Width (cm)** sets every point at once. It is blank when the points differ.
  - **Closed** joins the last point to the first. It needs three points. A closed path is a loop with no ends, and is never filled inside.
  - **Mirrored** draws the same path on the other side of the aircraft. Each side stops at the centre line.
- **Point**, in Draw Path: the selected point, with arrows either side to step through the points, its own **Width (cm)**, and **Sharp corner** for a point between two others. The path tapers between the points' widths.

![A path's Shape section](assets/images/mesh-path-width.png)

- **Outline**: select the check box on its heading for an outline, with its **Thickness (cm)**, its **Position** (**Inside**, **Centre** or **Outside** the path's edge) and its **Colour**.

![A path's Outline](assets/images/mesh-path-outline.png)

- **Ends**: **Start** and **End**, each **Square**, **Round**, **Pointed**, **Triangular**, **Forked** or **Runs off**. A closed path has none.

![A path's Ends](assets/images/mesh-path-ends.png)

- **Finish** and **Part scope**, with **Add parts**, as for any mesh decal, and **Draw order** under **Advanced**.

---

## Rounded rectangles

A rounded rectangle puts a band of paint round a rounded rectangle on the aircraft, such as the outline of a painted-on door or hatch. You place it, then shape it on the aircraft until it matches.

![A rounded rectangle round a door, selected, with its dots and its properties](assets/images/mesh-decals-rounded-rectangle.png)

1. In the **Mesh decals** folder, select **Add mesh decal...**, then **Rounded rectangle**.
2. Click the aircraft where it should go. A new rounded rectangle starts with the last one's settings.

### Shaping it on the aircraft

With the rounded rectangle selected, its outline shows on the skin with dots on it:

- **Drag the shape**, or its arrows, to move it over the skin, and the ring to turn it.
- **Drag the outline** between the dots to move that edge.
- **The round white dot** on each edge bends the edge, through the dot, for a door side that curves. Hold **Shift** to keep the bend in the middle of the edge.
- **A white square** at each corner moves that corner freely, such as for a sloped door top. Hold **Shift** to move it straight across or straight up.
- **The round gold dots**, where a corner's curve meets each edge, set how far the curve reaches. **The gold diamond** on the curve sets its shape: towards the corner is squarer, away is rounder.
- Hold **Ctrl** for whole centimetres. **Esc** cancels a drag, and each drag is one step for **Ctrl+Z**.

![Bending an edge, then moving a corner](assets/images/mesh-decals-rounded-rectangle-bend.gif)

Point at a dot and press **full stop** to fly to it and turn about it. Right-click the rounded rectangle and select **Reset to rectangle** to straighten bent edges and moved corners again.

### A rounded rectangle's properties

- **Shape**: **Width (cm)** and **Height (cm)**, the size of the box round the shape, and **Rotation (°)**.
- **Corners**: **Link left and right** and **Link top and bottom** keep the corners matching. Then the size of each corner's curve, **Across** the top or bottom edge and **Up** the side, and its **Shape**: 0% is a straight cut, 50% a quarter ellipse, 100% nearly square.
- **Fill**: the band. Its **Position**, **Inside** or **Outside** the shape's edge, the **Gap (mm)** between the edge and the band, its **Width (cm)** and its **Colour**.
- **Outline**: an outline round the band, as on a [path](#a-paths-properties).
- **Finish** and **Part scope**, with **Add parts**, as for any mesh decal, and **Draw order** under **Advanced**.

**Copy to other side** and **Duplicate** work as for any mesh decal. A copy on the other side is the mirror image.

---

## Placing and moving

![A selected mesh decal with its handles in the 3D view](assets/images/mesh-decals-handles.png)

With the decal selected, in the tree or by clicking it on the aircraft:

- **Drag** it on the aircraft to move it.
- **The handles**: drag an **arrow** to move it, a **ring** to turn it, or the **scale handle** to size it. Hold **Ctrl** for whole centimetres, or 5 degree steps when turning.
- **The corners**: when a decal is large on screen, such as when you zoom in on one end of a long one, its outline has a square at each corner. Drag one to resize the decal from the opposite corner. Hold **Shift** to resize from the centre, or **Ctrl** for whole centimetres.
- **Ctrl+wheel**, or **[** and **]**, changes its width.
- **Shift+wheel** turns it 15 degrees, **Ctrl+Shift+wheel** 1 degree. At 0 degrees it is level, whatever the camera angle.
- **Right-click** it in the 3D view for the same menu as its row.
- **Delete** removes it, after asking.
- **Ctrl+Z** undoes the last change while a decal's row is selected.

It shows as a see-through flat plate while it moves, then as the finished decal, cut to the skin, when you let go.

The selected decal's triangles are drawn faintly over it, so you can see how heavy it is, and **Statistics** shows how many there are. To turn the wireframe off, clear **Display options > Overlays > Mesh decal wireframe** on the viewport's toolbar.

![A selected mesh decal with its corner handles and its wireframe](assets/images/mesh-decals-corners.png)

The **Placement** section has the exact values: **Width (metres)**, **Rotation (degrees)**, **Flip** horizontally and vertically, and for a PNG, **Sharpness** in pixels per metre. **Reposition on aircraft**, on the decal's right-click menu, moves the decal to the next place you click.

To see exactly how a decal is projected, right-click it and select **Align view to decal**, or select the same icon on the heading of its **Placement** section (**Shape** for a rounded rectangle). The view turns to look straight at the decal, in the orthographic view, and turns about its centre.

![A mesh decal's Placement section](assets/images/mesh-decals-placement.png)

- **Lock in the 3D view** stops a drag, the handles or the wheel moving the decal by accident. The values on its properties still work.
- **Wrap angle (degrees)**, under **Advanced**: how far round a curve the decal reaches. Set about 90 to reach round a leading edge, such as a fin's from the side. Near the edge the artwork stretches, which a plain colour hides but lettering doesn't.

### Off the surface

Normally a decal sits on the skin and faces it. Change **Projection direction** from **Surface normal** to a side, such as **From left**, and it comes off the surface: it is then projected from where it is, the way it aims, onto the parts in **Part scope** in front of it. **Position (metres)** and **Aim (degrees)** set exactly where it is and which way it points. **Snap to surface** puts it back on the skin.

### Copies

- **Copy to other side**, on the decal's menu or at the top of its properties, adds a separate decal in the mirror position on the other side of the aircraft, mask included. The artwork isn't flipped, so lettering still reads the right way round.
- **Duplicate** makes a copy in the same place.

### Appending from another livery

To reuse decals from another project on the same aircraft, right-click the **Mesh decals** folder and select **Append decals...**.

![The Append decals dialog](assets/images/mesh-decals-append.png)

1. In **From**, choose a recent project, or **Browse for a project...**.
2. Select the decals to bring in. **Filter by name** and **Select all** help with a long list. Decals with the same artwork, such as one stencil placed several times, are grouped together.
3. Select **Append** with the number of decals.

Only decals from the same aircraft can be appended. A decal whose parts aren't all on this aircraft shows **Some parts missing**, and comes in on the parts that are. One with none of its parts here **Can't be placed**, and is left out. One **Ctrl+Z** undoes the whole append.

{: .tip }
> Keep decals to a sensible size. A decal wider than the curve of the fuselage can take is stretched where the surface turns away, and the properties warn you when more than 5% of it is stretched.

---

## Which parts it lands on

**Part scope** lists the parts the decal reaches. It is folded when the decal is on one part. Only the selected parts take the decal; any other part, such as an aerial in the way, is ignored and the decal continues on the surface beneath it. The part you click when placing is selected for you. Select more, for example to carry a logo across a door.

A decal that crosses a door or a control surface is cut into pieces, and each piece moves with its own part, so the logo opens with the door.

On a modular aircraft, some parts can't take a livery's geometry at all. They are dimmed in the list, and that piece of the decal won't appear in the simulator.

On MSFS 2024 modular aircraft, decals also go on parts that flex, such as a wing that bends, and bend with them. On other aircraft a flexing part is dimmed, with the reason: "Can't take mesh decals on this aircraft: this part flexes."

---

## Masks

A mask trims an SVG or PNG decal to outlines you draw on it in the 3D view, for example to stop a logo at the edge of the tail.

![A mask outline being drawn on a mesh decal](assets/images/mesh-decals-mask.png)

1. Select **Add mask** on the decal's menu, or the **+** on the **Mask** section of its properties. A **Mask** row appears under the decal, with an empty outline, and the **Pen** is ready.
2. Click the decal to add points, or click an edge to insert one. Right-click a point to remove it. **Enter** or **Esc** finishes. An outline needs at least 3 points before it trims anything.
3. **Add outline** on the Mask row, or the **+** on the Mask section, adds another outline.

Each outline keeps what is inside it. Select **Cut away the inside** on an outline to cut its inside away instead. To change an outline later, select **Edit points** on it, or the pencil beside it in the Mask section.

The mask moves, turns and resizes with the decal, and each outline and the mask itself have an **Eye** to switch them off. **Delete mask** makes the decal whole again.

---

## Colours, finish and draw order

![A mesh decal's Finish section](assets/images/mesh-decals-sheet.png)

- **Colours** (SVG only): exclude a colour to remove it from the decal, such as a panel behind a logo. The rest of the logo keeps its size and position.
- **Finish**: select **Roughness** or **Metallic** to give the decal its own finish; cleared, it keeps the finish of the surface underneath. **Blend** sets how much of the value replaces the surface's own. With several colours, **Apply to** picks one colour or **All colours**. The viewport shows an approximation of the finish. A PNG decal with a [composite map](#comp-and-normal-maps) takes its finish from the map instead, and has **Roughness**, **Metallic** and **Occlusion**: how much of each composite map value replaces the paint's.
- **Colour**, in **Finish**: how much of the decal's own colour replaces the paint's. At 0% the paint's colour shows, and the decal adds only its bumps and finish, so a rivet or fastener can take its colour from your paint.
- **Draw order**, under **Advanced**: where decals overlap, the higher draw order is on top, from -999 to 999. The **Mesh decals** folder lists every decal with its draw order, and right-clicking a decal offers **Move up**, **Move down**, **Move to top** and **Move to bottom**. The viewport layers every decal by draw order, as the simulator does: your mesh decals, your own model's decals and the aircraft's. The **i** beside **Draw order** lists the decals this one overlaps, under **Draws over**, **Same draw order** and **Draws under**.

The **Eye** on a decal's row hides it in the viewport and leaves it out of the build.

---

## Working on several decals

### Selecting several

**Ctrl+click** decals in the tree, or **Ctrl+click** them in the 3D view, to add them to the selection or take them out. **Shift+click** a row to select a run of them. Start with a plain click on one decal. Decals of any kind can be selected together. A selection with an area, a path or a rounded rectangle in it offers only the folder actions: **Move to new folder**, **Move to folder**, and **Move out of folder** when they are in one.

With only image, text and library decals selected, right-click any of them, in the tree or the 3D view, for what works on all of them: **Refresh from library**, **Duplicate**, **Copy to other side**, **Move to top**, **Move to bottom**, **Select all mesh decals** and **Delete**. The labels say how many decals each one reaches. The properties panel shows the same actions at the top, and the settings every one of them has: **Width**, **Rotation**, **Flip** and **Lock in the 3D view**, and **Colour**, **Roughness** and **Metallic** in **Finish**. A setting that differs between them shows **Mixed**, and a change sets it on all of them. Copies are selected when they are made, so you can move them on together. One **Ctrl+Z** undoes a change or a refresh of them all.

### Folders

Folders keep related decals together, such as a row of fasteners. Select decals, right-click and select **Move to new folder**. Type the folder's name straight away.

A folder is a block in the stack of decals, like a layer group in Photoshop:

- Its decals keep their draw orders together, so moving a decal into a folder can change what it draws over.
- **Move up**, **Move down**, **Move to top** and **Move to bottom** on a folder move all its decals as one.
- Its **Eye** hides or shows all its decals.
- Click a folder to select all its decals.

Right-click a decal for **Move to folder** and **Move out of folder**, and a folder for **Rename folder** and **Ungroup**, which removes the folder and keeps its decals. A new decal goes into the selected folder.

![The Mesh decals folder with two folders of decals open](assets/images/mesh-decals-folders.png)

---

## Stock aircraft

The simulator can't run while a livery compiles, but a stock aircraft can only be read from the Virtual File System while it runs. So the toolkit cuts its mesh decals against a saved copy of the aircraft's model.

The **Mesh decals** folder's **Compile** section shows the **Status**. The copy is saved while the livery is open with the simulator's VFS Projector on, and saved again after the simulator updates the aircraft. Until it says **Ready**, open the livery once with the VFS Projector on. **Clear cache...** in [Settings]({{ '/configuration.html' | relative_url }}#vfs-model-cache) removes it.

---

## Compiling

Compile as usual. Every visible mesh decal of the livery is built into one model, which the simulator merges with the aircraft, the same way as a [mesh livery's own model]({{ '/mesh-liveries.html' | relative_url }}). A livery can have both your own model and mesh decals. The progress bar shows the decals being prepared, which can take a while on a large aircraft.

Decals that look the same are combined into fewer draw calls, so a livery with many decals, such as rows of fasteners, costs the simulator much less to draw. Decals that overlap still draw in the right order.

Check the result in the simulator, and open the doors to confirm a decal across one moves with it.

### Levels of detail

On MSFS 2024 aircraft, each of the aircraft's levels of detail (LODs) gets only the mesh decals still large enough to see at that distance, with simpler copies of the artwork on the farther LODs. Decals always disappear before the aircraft does. Without this, too many decal vertices can make the simulator switch the aircraft to its simpler LODs too soon, or hide it altogether at a distance. Rebuild a livery made before version 2.7 to get it. MSFS 2020 builds are unchanged.

To see which decals drop off early without compiling, right-click the livery's **Model** or **Mesh decals** row and select **Check LODs**, or select **Check LODs** at the top of the Model node's properties. The result lists each decal that drops early and the first LOD it is missing from. Simplify a decal's artwork to keep it on more LODs. After a check or a build, a decal that drops early also shows a caution in the tree, until you change it.

![Check LODs on the Mesh decals folder's menu](assets/images/mesh-decals-check-lods.png)

The limits are in `mesh-decal-lods.json` in `%LOCALAPPDATA%\MsfsLiveryToolkit`, which explains each setting. Changes apply to the next build or check. Delete the file to restore the defaults.
