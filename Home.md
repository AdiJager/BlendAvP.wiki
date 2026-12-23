# BlendAvP — "Blender RIF Exporter"

Manual for the Blender extension **AvP RIF Exporter** version: 3.9.1

---

## Introduction

If you've found your way here, you're probably interested in modding Aliens vs Predator (1999/Classic) and creating content for it. The exporter currently fully supports creating your own levels, but you should know that even with this documentation, it requires a lot of knowledge, time, and skill.

First and foremost — the simplest part — you need extensive knowledge of how the original game works. AvP is a very old title with its own mechanical "quirks." For your map to be enjoyable, you need to know them in order to build geometry that works well with movement ranges, navigation, and the effective ranges of the characters involved in gameplay.

Second — and this is a bit worse — you absolutely MUST know Blender well. Working with the extension involves a lot of modeling (though simple, given the game's low-poly nature), even more UV mapping, and managing object settings.

Third — general Level Design knowledge will come in handy. Let's be honest — the original game is, at times, highly questionable in this area ;-) For some, that's a virtue; for others, a flaw. This is often visible, for example, on the Steam forum.

You won't learn any of these things from this text. It is entirely devoted to describing the Extension and passing on know-how. For beginners, I recommend taking a break here, going through a few good YouTube tutorials first, and only then coming back to modding the game :)
If, however, you're determined to devote your time to modding a game over twenty years old, then I invite you to read on :)

Adi

---

## Getting Started

### Download

The RIF Exporter is hosted by me on GitHub, and I recommend it as the most up-to-date source of ready-to-install releases. Additionally, I upload the extension to IndieDB/ModDB — however, these don't have every version and are generally a bit behind on releases.
I will also try to add the project to the official Blender Extensions hosting — but since it's manually moderated, it may lag the most behind the other sources.

GitHub: https://github.com/AdiJager/BlendAvP
ModDB: https://www.moddb.com/mods/blendavp-blender-rif-exporter
Blender Extensions: *Coming Soon*

---

### Requirements

The original version was developed on Blender 5.2, but the extension should work on any version of the editor starting from version 4.4.
Additionally (obviously), the game itself is required, as the extension accesses its resources. BlendAvP was tested with the Steam "Classic" version, but other editions of the game should work as well.

Optional: it's worth having a **shape_rifs** folder in the game installation folder from the official modding tools package, which will allow the extension to import models used in the game into the Blender scene. This is not required, but it greatly facilitates work. Otherwise, all level objects will have to be modeled manually. More on this in the [Configuration](#configuration) section.

---

### Installation

Installation is incredibly simple and no different from other Blender extensions. After saving the .zip archive to disk (in any folder), just open Blender and go to its settings via: "Edit => Preferences...".
In the newly opened window, go to the "Get Extensions..." tab and expand the "arrow" next to the "Repositories" field. From the expanded menu, select: "Install from Disc...", point to the downloaded zip... and voila — that's it :)
If the installation was successful, under the "Add" menu (in **Object Mode**) you should see an entire new entry named simply "AvP", and under the "Export" menu, the .rif format should be visible.

![](img/export.png)

---

### Configuration

After installation, the **Aliens vs Predator RIF Exporter** extension will appear in the Extensions list. However, to fully use it, a few additional steps are needed.

In the extension entry, expand the "Details" list:

![](img/view_details.png)

This will show the options needed for configuration:

![](img/ext_settings.png)

The most important step is to point to the game installation in the **"Game Directory"** field. It is along this path that the extension searches for resources necessary to build game levels.

After doing this, click **"Load Game Textures"**, which will load all game textures into the .blend file. You'll probably want to use them when constructing your level :)

To make it easier to manage materials and models, it's worth building preview scenes using the buttons: **Build Texture Gallery** and **Load Shapes** (Note: Load Shapes requires having the **shape_rifs** folder extracted into the game archive from **Fox Editing Tools**).

**Note: Running the process may cause Blender to become unresponsive — there are a lot of textures and materials to compile, which may take a while — be patient and simply wait. I highly recommend saving such a prepared .blend for the future.**

---

### Quick Start

Below is a quick recipe for a basic custom level:

**Geometry**

Model a room from a box with flipped faces, or add a basic module from the menu: **Add => AvP => Modules => Room**

![](img/room.png)

Scale it so it has a sensible size (in the example, 10x8x4m), assign it materials from the previously imported library, and generate UV mapping as you see fit (in the example below, the walls have a cliff texture, and the room uses Cube Projection):

![](img/basic_module.png)

**Spawn**

Add a spawn point from the menu: **Add => AvP => Multiplayer Spawn**

![](img/spawnpoint.png)

To complete the setup, it's also useful to have **"Global Generator Data"** from the menu: **AvP => Generators**. In the example export, we're not adding bots, but if you wanted them, you'd need one global generator and more than one linked module:

![](img/globalgenerator.png)

**Lighting**

A level prepared this way should already export, but for anything to be visible in it, it's worth adding a point light and setting the ambient:

![](img/pointlight.png)

![](img/ambient.png)

Both ambient (World tab) and point light are standard Blender objects and don't require special treatment.
**However, it's worth setting them brighter than what the Eevee preview shows. The disparity in light interpretation between Eevee and the game is still something that requires work and something I'm struggling with.**

**Validation**

Before exporting, it's worth running validation to see what it tells you about the current scene: **Add => AvP => Validate**. The script isn't perfect, but it should catch the most common errors.

![](img/validate.jpg)

**Export**

Finally, export: **File => Export => Aliens vs Predator RIF**. The file should be saved to the **avp_rifs\custom** folder — without this, it won't appear in the game's map selection list.

![](img/avp_export.png)

The map should launch both as Skirmish and multiplayer:

![](img/ingame_menu.jpg)

![](img/ingame.jpg)

---

## Extension Menus

Most of the extension's functionality is grouped in three places:

* **Object Mode: Add => AvP** — this is where game-specific, pre-configured objects of type **AvP Placeable** and **AvP Object** are added to the scene.
* On the **Object** tab — the **AvP Object** component defines the properties of the selected object used by the exporter.
* **World => World Data** — global settings for the exported scene.

It's also worth remembering:

* **File => Export** — the export tab contains settings for the saved .rif file.
* **Materials Tab** — each material block has an **"AvP Material"** roll-out, where you can find the few material settings that are exported (for sprites).
* **Extension Details** — the most important configuration settings of the add-on are located there, and that's where you should start after a fresh extension installation.

### Extension Details

Extension settings are also briefly mentioned in the [Configuration](#configuration) chapter.

![](img/ext_settings.png)

**Game Directory**

Pointing to the folder with the installed game is essential for the Extension to work properly. This path is used for:

* Functionality: **Load Game Textures** and **Load Shapes**.
* Searching for sound archives.
* Generating sound file previews.
* Importing and inserting pickup shapes.

**Load Game Textures**

The button loads textures into the currently open .blend file.

What exactly **Load Game Textures** does:

* It searches for the fastfile folder (according to the path specified in Game Directory) and archives named according to the pattern Tex#.FFL
* When found: it extracts their contents to the location specified in **Unpack Directory**.
* Then: it searches for textures in the specified folder and converts them from .rim to .png format.
* When the conversion finishes: it imports them all into the currently open .blend file.
* Based on the original paths from **Unpack Directory**, it generates a material for each texture, named according to the path. The names/paths are then used to re-assign textures during the export stage, which is why **their names must not be modified**.

**Unpack Directory**

Before loading textures, Blender must extract the archives and convert the textures from .rim to a format supported by Blender: .png.
**Unpack Directory** specifies this location. In most cases, the default setting (**FFL Dir** — a subfolder in the archives directory) is fine, but you can change it as you prefer to:

* **Game Dir** — the main game folder — useful in situations where you'd want to do something more with the textures. **Note: if your installation already contains modded files, this option will overwrite them**.
* **Custom Dir** — manually specifies the location

**Unpack Directory** — once set, it should generally not be changed for the currently open .blend file.

The **"Pack Images Into .blend"** option is fairly self-explanatory — when disabled, .png files are loaded via paths from disk.
When enabled, .png texture files are saved directly inside the .blend, so it can be moved without worrying about losing references. It's enabled by default.

**Note! By default, Blender purges unused materials and textures from the .blend file.**
To prevent this, you must assign a fake user to each of them... or "use" them — one more reason to generate galleries using: **Build Texture Gallery** & **Load Shapes.**

**Build Texture Gallery**

The button generates an additional scene in the .blend project. It's used to inspect imported materials and as a gallery for quicker orientation among the pulled-in resources. It's not required for work, but it's useful to have ;-)

![](img/mat_gallery.jpg)

The gallery will only be created if the .blend file already has textures and materials loaded via "Load Game Textures".

**Clear Texture Library**

If you ever need to remove previously pulled-in resources from the .blend file, you can use this button to delete them.

**Load Shapes**

This button will only work if the **"shape_rifs"** folder is present in the specified game directory. Default game installations don't have it.

**The archive with shapes can be obtained from the original "Fox Editing Tools."** After extraction, this folder is a working archive of all decorative models used in the game. Having it significantly facilitates work on your own content.
After downloading Fox Editing Tools, extract the **"shape_rifs.zip"** archive to the main game folder — e.g. **"#:\Steam\steamapps\common\Aliens versus Predator Classic\shape_rifs"**.

If the folder is already available, pressing **Load Shapes** will create a new scene in the open .blend file containing all game models used within the original levels.

![](img/shapes.png)

**Fox Editing Tools** itself must be found and downloaded from the Internet yourself. The extension doesn't include it and won't for licensing reasons.

### Export Window

The export window opens via: **File => Export => Aliens vs Predator RIF**. It's used to finally save the completed scene to a format understood by the game: .rif

It's described in the [Export](#export) section.

![](img/export_window.png)

### World Tab

Blender stores its scene settings in a data block on the "World" tab. To avoid complicating the workflow for those already familiar with the editor, the game level properties are also placed in this block.

**Ambient**

Ambient settings are shared with Blender's own — the game level will adopt the color and shadow depth according to the set **Color** and **Strength** from the **Surface** tab.

**Note: Since Eevee and the game's renderer operate on different light units, the Blender viewport preview currently does not match the actual in-game result. For now, you'll have to struggle a bit with trial and error.
Generally: lights in the game are always darker than what Eevee rendering produces.**

Lighting is described in the chapter: [Lighting](#lighting)

**AvP Level Settings**

The tab contains global settings for the Aliens vs Predator game level:

![](img/level_settings.png)

**Sound Directory**

Described in: [Audio](#audio)

**Sky**

You can read about the sky in the chapter: [Sky](#sky)

**Abilities**

Settings dedicated to special equipment for marine and predator characters. This is where you can decide whether these characters will have access to the jetpack and hook.

### Add Menu

The menu used to add objects of type **"AvP Placeable"** and pre-configured objects of type **"AvP Object"** to the scene.
The menu is only available in Blender's **Object Mode**:

![](img/add_menu.png)

**AvP Placeable**

These are special game objects added to levels to provide functionality. In the editor, their functionality is determined by their **"Kind"**, which the exporter handles automatically. For convenience, they're grouped into descriptive sub-menus that expand when hovering over the **AvP** entry.

Individual placeables, AvP objects, and their settings are described later in the documentation.

**Sub-Menu**

Individual objects are divided into categories:

* **Effects** — Particle emitters and other VFX
* **Gameplay** — Placeables handling level logic — this is where all kinds of triggers are located.
* **Modules** — The main **AvP Object** used for level construction.
* **NPC Generators** — Placeables used for spawning bots.
* **Navigation** — Placeables used for navigation handling.
* **Objects** — Pre-configured modules.
* **Pickups** — As the name suggests — these are placeables serving as all kinds of "findables."
* **Player Start** — Placeables acting as player spawns.
* **Sound** — Placeables serving as level audio.

### Object Tab

**AvP Object** is a component added by the extension to every geometry type. Its settings are available on the "Object" tab under the **AvP Object** roll-out:

![](img/object_menu.png)

**AvP Objects Types**

After installing the extension, every geometry in Blender becomes this type of object. There are **two** types of **AvP Object** — each with dedicated roll-outs for its settings:

* Module Object
	The heart of every level — these are used to build the main geometry.

* Simple Object
	Smaller objects supplementing level design or level art

>Additionally, geometry can be marked as **"No Export"**, which makes it ignored during the RIF file saving stage. Useful for placeholders and helper objects.

Individual types are described later in the documentation.

### Materials Tab

The extension adds an **"AvP Material"** component to every material, controlling special geometry flags that result from the assigned texture.

![](img/avp_material.png)

The functionalities of **"AvP Material"** are described in [VFX](#vfx) and [Textures](#textures).

---

## Geometry

This chapter is devoted to constructing the main geometry for the game using the RIF exporter.
The game divides gameplay areas using modules, separates them with interactive doors, and fills their interiors with static geometry.

### Modules

Modules are the heart of the engine that drives the game. They define the playable space, areas for rendering visuals, and generate collision and navigation for AI. Objects outside their interior don't exist for the engine.

#### Creating Modules

From the perspective of level geometry, modules are "boxes" with inverted surfaces, and that's how they should be created in Blender.

This can be done manually by:
* Adding a basic primitive to the scene via **Object Mode: Add => Mesh**
* Then: in **Edit Mode** — select all faces and perform the surface-flipping operation via: **Mesh => Normals => Flip**
* By default, Blender always orients normals toward the camera (even when flipped), so to visualize the final effect, you also need to add a material with the **Backface Culling: Camera** option active (in the **Material Settings** roll-out of the **Material** tab)

You can also use a predefined module that already has these steps done — simply:
* Expand **Object Mode: Add => AvP => Modules => Room**
* The Room also has the bonus of having materials separated into floors, walls, and ceiling. It's a good mesh to start work with.

On the **Object** tab, the selected room must have **Type: Module**. This is how the exporter recognizes "what is what."

![](img/untextured_corridor.png)

#### Guidelines and Limitations

Modules have a number of requirements that, if violated, will result in incorrect export:

* Modules should generally be simple in shape (which doesn't mean everything must be a box). The game contains many interestingly shaped areas. The key when evaluating is the module's bounding box — if it encompasses a lot of empty space, the created area is better divided into separate parts. Bounding Box display settings in Blender can be found on the **Material** tab under the **Viewport Display** roll-out.
* The pivot point of each module must be at the scene's 0.0.0 point. The exporter automatically generates module bounds regardless of pivot point, but it's not worth making its work harder ;-)
* **Modules cannot be placed inside other modules!** This is super critical, as it's the most common cause of crashes. **Even the smallest module overlaps can prevent the level from loading!**
* Modules can, however, touch each other — this is what makes it possible to create passages between them. I strongly recommend using grid and vertex snapping when creating gameplay areas.
* Passages between modules should be free of faces. It seems obvious, but you should keep in mind that the game generates collision per-polygon.
* **Modules must be textured** — the engine doesn't render surfaces that don't have them. It's best to think of modules as a "shell" whose surfaces define the boundaries of playable areas, and they should be textured accordingly.
* By default, the game only renders the module the player is in. To avoid seeing unrendered emptiness when moving between game areas, modules must have a generated dependency hierarchy. In the extension, this can be achieved in three ways, described later in the text.

>**Note!** For modules, it's recommended to set origin pivots at the scene's 0.0.0 point. The exporter converts Blender scene units (from cm) to game units using rounding, which can produce fractional sizes — and those can cause modules to minimally overlap.
>Rounding from 0.0.0 will always equal 0.0.0, which makes configuring modules this way much safer.

#### Module Linking

The module hierarchy technique setting is located in the export window. It can be changed at any stage of work on the scene. However, you must remember that each one requires slightly different preparation.

**Automatic**

If the scene being created is very simple or only a test export is being made, the entire linking work can be delegated to the automatic mode. It has the nice advantage that no additional steps are needed to export the level. Its disadvantage is that it's quite dumb :)
Automatic mode finds touching bounding boxes and generates a hierarchy based on them. It's easy to imagine a scenario where two rooms separated by a wall (without a passage) will render excessively, or modules won't be connected due to gaps separating them.

**By Outliner**

This method, unlike "Auto," already requires some manual work :)
Generating the hierarchy involves arranging your own module structure in the scene outliner. Blender allows drag & dropping meshes — with shift — and moving them one under another. Modules arranged this way will always see their parent and child.
As you can easily guess, this solution works well as long as the level has a waterfall structure, e.g., A-B-C. Problems arise when A and C also need to see each other, as this technique can't achieve such a layout.

Below is an example of a two-module corridor with a prepared hierarchy:

![](img/module_linking_by_outliner.png)

When choosing this solution, you must remember its limitations and select this linking mode during the final export [Level Settings](#level-settings)

**By List**

This is the classic solution known from "Inteng." Each module must be manually assigned which module it should see. It requires the most work but is also free from the drawbacks of the other two solutions.

This is done on the **Object** tab in the **Links** roll-out. You need to add an entry to the list by clicking + and then drag a module from the outliner that you want to link into the empty slot:

![](img/module_linking_by_list.png)

Of course, with a scene prepared this way, you must remember to select the **by list** linking mode at the export stage.

The extension also offers partial list automation:

* On the Link panel there's an **"Auto"** button that triggers detection and adds touching neighbors of the selected module to the list.
* In the **Add => AvP** menu there's also a global scene module linking function: **Link Modules**. The script performs line tracing from the polygons of each module in the scene, and raycast hits are automatically added to the lists.

Just like in the original Inteng, none of these automatic solutions is perfect, and each will still require manual completion.

### Static Geometry

While modules are the "shell" of the level, its contents are not. You need to ask yourself how to create a level to fill the contents of modules.
Just recall the first room the Marine enters after leaving the starting corridors of Derelict:

![](img/derelict_room.jpg)

In its center is a computer server in the shape of a column, and the upper floor is equipped with suspended platforms with an elevator going down. Question: what is what and how is it made?

The room is divided into two modules: ground floor and upper floor. The upper module contains built-in platforms and the upper part of the server, but at the same time, these elements are not part of the module's geometry and are certainly not separate modules — that would break the rule: no modules inside modules.

They also can't be extruded elements from the walls, as that would complicate the module's shape, which would cause problems with normal directions (because they must be inverted) and would almost certainly result in broken polygon issues (which also crash the game).

The answer is floating geometry:

![](img/floating_geo.jpg)

Below: a simpler example of static geometry added to a module — good versus bad:

![](img/extrude_diff.png)

The column in the red module was extruded from the module's floor, which is <u>incorrect.</u>
In the green module, the column was added as a separate object created from **Add => Mesh => Cube** and then merged using the "**Join**" function (which is the correct workflow):

![](img/join_geo.png)

At first glance, both versions look fine, but you only need to rotate the camera to discover where the problem lies:

![](img/extrude_issue.png)

The missing face in the red module is not just a deleted polygon — **there is actually an indentation there that will generate an invalid module.**

Deleting polygons in valid modules (and floating geometry) is not a problem — the original developers used this solution practically everywhere for optimization purposes.

What this means for the workflow:

* Levels should be created starting with "shells."
* Then they should be supplemented with floating geometry.
* Texture and light them.
* Divide and link modules.
* Fill with decorations.
* Handle: logic, audio, VFX, and other content.

### Stairs

The game engine automatically steps characters up onto steps lower than 45 cm. The movement is accompanied by a horizontal shift "onto the step" of 20 cm. When modeling stairs and their steps, you should stick to these values.

### Ramps

In the game, you can walk up inclined surfaces up to a maximum of **62.76°**. Above this value, the engine no longer treats the surface as a floor, and characters will slide off it. Furthermore, when the slope exceeds **23.72°**, jumping is no longer possible and additional friction is generated that slows movement.

Reasonable ranges for ramps are between 20° and 45°.

### Doors

Doors in the AvP engine are implemented in a very unusual way.
First, doors are still technically modules — but they break the convention forbidding module nesting. Second — their collision is completely static — once generated, it never changes state. Third: doors are not animated objects — instead, they are morphing objects.

Morphing involves transforming vertex positions of the object. The engine does this by comparing the transforming object with a duplicate — the morph target. The duplicate itself has no collision and is unrenderable — the player will never see it in the game.

What this means:

* All doors in the game have their modified-position duplicates.
* Duplicates must match in vertex count.
* Door collision is generated once and is completely static, so to make it possible to pass through them, animated doors should be created by default in the open position. The engine merely changes their collision state from 0–1.
* Doors must span the entire width of the passage while assuming that the passage has a cutout for static collision.

#### Door Modeling

To build such a door:

* I strongly recommend using the **"Mirror"** modifier to model the door halves.
* One half of the door should occupy the "passage" area, and the other — the "slide-in" area in the wall/floor/ceiling (doors can be morphed to any position).
* After modeling and texturing the door, apply the **"Mirror"** modifier, then use the **"Bridge"** operation to cut the resulting polygon. This produces a cutout in the collision for the passage:

![](img/door_mirror.jpg)

![](img/door_bridge.jpg)

#### Door Configuration

To configure the door:

* The object must be set as **Type: Module**.
* It must have the **"Door"** option enabled.
* With **"Start Open"** active.
* **Note: Doors are a module, so they require linking like typical game rooms. Changing their state in the game toggles module rendering.**

#### Door Morphing

To create a morph target:

* Duplicate the door made this way and place it in the outliner under the door model. This step is critical — it's thanks to the hierarchy position that the exporter recognizes the object as a morph target.
* The morph must have the "Door" option disabled. Otherwise, instead of a target, we'll get a duplicated, bugged door.
* The morph must be moved so that the door leaf covers and blocks the passage (I recommend using **Vertex Snapping**).

![](img/door_morph_target.jpg)

If everything was done correctly, the door will open when approached.
Excess door frames are worth hiding under geometry.

### Hudson

Hudson is a pre-configured static geometry that is ignored by default during scene export. It's a box with the reference size of a Marine. It can be added to the scene from the menu: **Add => AvP => Objects => Hudson**.

---

## Textures

AvP, like all other games of that era, was built on a fixed rendering pipeline and has no shader support. However, to work on the game from within Blender, the latter requires them. That's why the extension generates a set of materials for each texture for preview purposes, which can then be assigned to geometry. Material names are paths that are used when exporting the level to a .rif file.
More about configuring content for the exporter can be found in: [Configuration](#configuration) and [Extension Details](#extension-details).

### Texturing

The texturing process itself for level geometry doesn't require special treatment and looks the same as for any other 3D model:

* Create a material slot for the selected object on the **Material** tab.
* In the slot, select an existing material — previously loaded via **Load Game Textures**.
* After this operation, the object will likely receive a color more or less resembling the assigned texture.
* For the object to look good, you still need to generate proper UV mapping.
* UV work is done in the **UV Editing Workspace**. A good starting point is to select all polygons of the edited object and apply: **UV => Box Projection**.
* Then it's just a matter of nicely fitting the UV islands to the textures — I'd even go so far as to say that this part of the work will take 75% of the entire level creation time. It's worth (trying) to like the UV Editor...
* It's worth enriching the UV editor with additional add-ons that can make this part of the work at least a little easier (e.g., UniV or TexTools)

Below — the earlier simple "boxes" in a mapped and textured version:

![](img/UV_basics.png)

In the example, I subdivided the mesh (with regular **subdivide**) so that at a later stage it would better receive lighting.

### RIM Files

While Blender can't natively handle the game's texture format — .rim files (these always require conversion to .png first) — the extension adds scripts enabling import and export for the **Image Editor**. This can be particularly useful for people who want to modify the game's textures or use their own.

![](img/rim_fileformat.png)

Both options are available under the **Image** menu:

* **Open RIM** — imports a native .rim file, converting it to .png format. The file goes into the internal library of the .blend file, where it can then be used e.g. in the **UV/Image Editor**, or in materials on the Shader Workspace.
* **Save as RIM** — exports the selected texture from the .blend file to a chosen location.

### Custom Textures

To add your own texture to a level and export .RIF correctly, you need to:

* Have a material in Blender with a path name assigned to properly mapped geometry. The path must point to a .rim texture located in the ...\graphics\ folder
* Of course — the texture must exist at that path.

Below — a custom texture "Ar_crate.RIM" from the "graphics\envrnmts\Ar" folder. The texture can be in any location under "graphics\" — what matters is that the paths match each other.

![](img/custom_texture.png)

>Note: Blender has a character limit for material names, so don't go overboard with paths for custom textures :)

---

## Lighting

AvP uses Vertex Lighting — lighting is created by coloring the vertices of 3D models. The game engine supports it both in static form (**Prelighting**) — once baked, it remains unchanged — and in dynamic form (**Runtime**) — it colors objects moving through light influence zones. In practice, most levels combine both techniques: **Prelighting+Runtime**.

Since shading quality depends on geometry density, it's worth cutting it appropriately in advance. But don't overdo it either — while originally the balance between quality and polycount was an optimization measure, as a side effect the game gained stylized lighting (shading gradates between triangles) and is very "characteristic" of AvP.
It would be a shame if this effect disappeared when creating new levels.

Below: by paying a moment's attention to shading, you can "see" where the triangles rendered by the game are located (Escape level):

![](img/ingame_escape_lighting.jpg)

### Ambient

Configuring level lighting is best started by choosing the Ambient — it determines the depth and color of shadows. If it remains completely black, then places not covered by any light source will look exactly like that. If it's raised above that threshold with an addition of, say, blue, then unlit places will become visible and tinted with the set color.

The extension uses the same setting for ambient as Blender does for scenes:

* It's available in the data block on the **World** tab: by default, the scene doesn't have one, so you need to add it with the **New** button (Create a new data-block).
* It's worth giving the data-block a custom name — especially if there are multiple scenes in the .blend.
* Strength acts as a multiplier for the color.
* **Note! Ambient is only a static (prelight) type of "light." It doesn't affect dynamic objects — including characters. Given the nature of the game, I recommend keeping ambient close to black.**

Pitch-black vs bright blue ambient:

![](img/black_ambient.png)

![](img/black_ingame_ambient.jpg)

![](img/blue_ambient.png)

![](img/blue_ingame_ambient.jpg)

### Point Lights

A characteristic feature of AvP visuals is its multicolored patches of light. They're achieved through a hand-placed set of point lights. They're of mixed type: they use prelight for static geometry and runtime for dynamic objects.

The exporter uses Blender's standard **Point** light. It's added to the scene from the menu: **Add => Light => Point**. A light placed this way in the scene is controlled from the **Data** tab. The extension respects **Color** and **Power** settings.

![](img/point_lights.png)

Aliens vs Predator, despite having fragments in its source code related to Spotlights, and Inteng mentioning Shadows, ultimately doesn't support them — and the same applies to the exporter.

### Lamps

Since its release, AvP can boast destructible lighting — shooting a bulb breaks it, and the light goes out. Before that, no game had such functionality, and the effect serves its purpose wonderfully in a space horror game.

Lamps are special meshes of type "**Simple Object**" that generate Runtime-type point lights. They can be added to the scene via **Add => AvP => Objects => Lamp** or by setting on the selected model: **Type: Simple Object** and "**Emits Light**" to "**on**".
The predefined lamp will import the "**Bulb**" model if the game directory contains the extracted "**shape_rifs**" archive — otherwise, a default cube ready for modeling will be generated.

Lamps have hardcoded destruction functionality — they despawn, turn off the light, and spawn a spark effect when receiving any damage. For this reason, they ignore destruction settings exposed by the RIF Exporter. You can, however, combine them with fragment spawning (**Break into pieces**) and add coronas — the glow effect.

![](img/lamp_object.jpg)

>**Note! Since lamps generate runtime lighting only in the game, the extension currently doesn't visualize them in Blender.**

**Emits Lights**

The **Emits Lights** toggle flags a **Simple Object** as a lamp. Clicking it expands a list of additional options:

* **Brightness** — brightness of the generated point light
* **Color** — light color
* **Off Color** — color of the switched-off light. Black means off (which is the default), but if someone wanted to change the color from, say, green to red, they can do so here.
* **On at Start** — whether the light should be on from level start. Enabled by default. Changing this setting is useful for triggered lighting.

**Behavior**

Used for setting animated lights and connecting them with triggers.

**Type:**

* **Standard** — uniform glow.
* **Strobe** — constant pulsing according to set times.
* **Flicker** — randomized flickering according to set times

**Switching** — determines the light animation when the lamp is activated by a trigger:

* **Standard** — turns on instantly
* **Fade** — gradually brightens to the set parameters
* **Flicker** — light randomly flickers on activation. **Note! The switch-type Flicker is hardcoded in the game and cannot be defined.**

Selecting a **Type** other than **Standard** expands an additional panel with time settings (in ms):

* **On for** — time the lamp is on in a cycle
* **Off for** — how long the lamp stays off during one cycle
* **Start Delay** — cycle start delay
* **Fade up** — defines full brightening time
* **Fade Down** — defines full dimming time

![](img/lamps_panel.png)

Below is an example in-game screenshot:

![](img/ingame_lamp.jpg)

More about **Simple Objects** can be found in their dedicated chapter: [Simple Objects](#simple-objects)

---

## Players

A player start point is required for the game level to launch. The engine supports two variants — one dedicated to single-player mode — the other to multi-player mode. Both are available from the menu: **Add => AvP => Player Start.** In Blender, both are **AvP Placeable** type objects.

![](img/menu_player_start.png)

### Single Player

An AvP Placeable acting as the player spawn point for single-player levels. The level must have it for proper operation. If it's missing, the engine will try to place the player at 0.0.0, but if that location isn't covered by any module, the level will load as empty.

### Multiplayer

The multiplayer spawn point version differs from the single-player version in that it defines the race that can use this point. Additionally, when there are no living players in the module, this spawn is also used to generate bots for Skirmish and co-op modes. Of course, the map should support at least as many spawn points as it supports players. The game supports a maximum of eight slots.

During a match and player respawning, the engine searches the spawn list for one from which no living player is closer than 20 meters. If none meets this condition, the engine takes the one where the nearest player is "farthest." **It's worth remembering this rule when designing multiplayer maps.**

![](img/menu_placeable_mp_spawn.png)

Skirmish mode doesn't support the alien race for players, which you should remember when placing spawn points.

---

## Generators

Generators are bot spawners. In the Extension, all their types are available from the menu: **Add => AvP => Generators**. If you're not creating a level dedicated to Multiplayer mode, you'll probably need them.

![](img/menu_generators.png)

Generators can be divided into three categories: NPC Generator, Generic Aliens, and Single-Player. All are defined by a special manager: "**Global Generator Data**."

### Global Generator Data

Generator Data defines the spawner behavior globally for the map. If the map is to support bots, it should have one object of this type. In Blender, it's added from the menu: **Add => AvP => Generators => Global Generator Data**. If it's missing from the scene, the game will use hardcoded engine values instead of Data values.

* **Max NPCs** — Defines the maximum number of simultaneously active, spawned npc (0–25).
* **NPCs per Minute** — at what time intervals new bots will be spawned by generators.
* **Acceleration** — Defines the time to raise the NPCs per Minute value until it reaches the Max NPCs value
* **Hive State Change** — Defines the alien swarm simulation. The value sets the time to switch between Attack and Regroup states. In practice, it's responsible for generating "waves" of attacking xenomorphs. The value has a random margin, so it never exactly matches what's entered. Entering a high value will cause the aliens to always attack.
* **Default Enemy** — Defines the default NPC race to spawn via the **NPC Generator** (Aliens / Marines)

![](img/global_generator_data.png)

Although the maximum NPC count can be as high as 25, in practice the player won't see that many in the game. This is because the game has a hardcoded NPC limit of a maximum of 5 active per module and 8 rendered at most.
This means that in a situation with 8 visible aliens, only 5 of them will be attacking the player, while the rest will be circling the entrance to the module the player is in, along with the attacking five.

The game distinguishes NPCs into functional groups FAR and NEAR.
NEAR is the group of 8 bots counted in real time. FAR, on the other hand, is a simplified AI group with inactive behavior, doesn't perform pathfinding, and isn't rendered. Instead, bots from it are pre-positioned in inactive modules until they become active — which also switches the NPC from FAR to NEAR. The game constantly shuffles FAR bots at random time intervals, teleporting them between modules — this is meant to "simulate" wandering.
If you've ever wondered what the "ghosts" on the motion tracker are, now you know ;-)

Bots can only spawn in modules where the player is not currently located and in modules that are not directly connected to it. This should be taken into account when creating levels, so you have locations with modules that have a chance to be outside the active visibility graph. Otherwise, generators won't get a chance to spawn enemies.

### NPC Generator

NPC Generator is the main bot spawner. It spawns NPC characters continuously as long as the conditions configured by **Generator Data** and the rules allowing spawning are met. The generator itself doesn't have a race selection option — this is determined by: [Global Generator Data](#global-generator-data).

![](img/npc_gen.png)

NPC Generator operates based on weights that determine the chance of rolling a given npc.

For example:
If the Global Generator has aliens selected as enemies, and the generator has weights set to: 1 Drone, 1 Predalien, there's a 50% chance that one of these two characters will be spawned and zero chance — for the Praetorian.

NPC Generator can override **Global Generator Data** settings if one of the **"Use own"** options is toggled:

![](img/npc_gen_timing.png)

**Use own** can only override time settings for that generator.

### Generic (Aliens)

The next category contains standard alien characters: Drone, Praetorian, and Predalien. Unlike the generator, these count "individually" and won't respawn. These spawns contain unique options unavailable to the generator:

* **Difficulty** — Specifies on which difficulty levels they'll appear. Only applies to Single-Player mode.
* **Dormant** — The alien spawns in a "dormant" state. Awakening occurs upon contact with player collision or after receiving damage.

![](img/alien_gen.png)

>**Note!**
>Dormant has a serious limitation related to module visibility. When the player comes into collision with a Simple Object, the game engine recalculates the player's collisions, which "as a side effect" causes the player to drop out of the visibility graph for a single frame. If the Dormant alien is not in the module or in a module neighboring the player at the moment of recalculation, the engine will consider it a "Far" alien, and will therefore wake it up and teleport it to another module.
>
>In retail this is sometimes noticeable — e.g., in the alien bonus level Fury, the predator can surprisingly move between floors of the main hall. This "feature" is exactly the same problem, although it's less obvious than with the "Dormant" option.
>
>The original developers worked around this problem in two ways:
>
>* By linking modules with Dormant aliens to modules containing simple/placeable objects.
>* By spawning dormant aliens on a trigger, when the player is already near them.

### Single-Player Bots

The last category contains generators that will only work in single-player game mode. There's no way to add them to Skirmish, co-op, and multiplayer games.

These are:

* Android
* Civilian
* Facehugger
* Marine
* Predator
* Queen
* Sentry Turret
* Xenoborg

Facehugger, Xenoborg, Queen have only generic settings available:

* **Difficulty** — On which difficulty levels they should appear
* **Inactive** — Don't spawn at start. Option dedicated to later activation by trigger.

Sentry Turret, in addition to the above options, has one unique option:

* **Sentry Ammo** — Amount of ammunition to fire. After depletion, the turret "jams" and stops attacking. The range is between 0–30000, where 30000 means infinite.

![](img/sentry_gen.png)

Predator also has its unique options:

* **Primary** — Primary weapon (Pistol, Wristblade, Plasma Caster, Staff)
* **Secondary** — Secondary weapon (as above)
* **Profile** — This is a fairly interesting option exposing hardcoded predator stat sets. Only "Standard" appears in the game, but there are several test ones in the source. The extension allows spawning them as a curiosity.

![](img/predator_gen.png)

The most options are held by "humans" — civilians, marines & android. The group shares main options but differs in set.

* **Weapon** — The weapon the npc uses.
* **Accouterments** — The "skin" of marine soldiers. Randomly selected by default, but you can also spawn a manually chosen one from the list.
* **Behaviour** — Starting behavior of the human NPC:
	* **Default** — Default behavior
	* **Wander** — NPC randomly walks through neighboring modules
	* **Non-Combat** — Wander + flee on contact with enemy (applies to unarmed civilians)
	* **Guard** — Static guard, aims at the last known enemy position.
	* **Local Guard** — Guard with the ability to approach the last known enemy position.
	* **Patrol Route** — NPC follows a designated path. Requires specifying it.

![](img/marine_gen.png)

---

## Navigation

Modern game engines rely on various forms of navmesh and grid navigation. AvP uses hierarchical links that are an integral part of modules. On one hand, this solution handles obstacle avoidance worse, which is why you have to account for it when modeling rooms, but on the other hand — this system is very self-sufficient, and you don't need to manually set up a navigation mesh.
### Navigation Across Modules

Bots navigate the module hierarchy. Points are generated on the edges of rooms that have portals. A portal is a cutout — i.e., a "hole" in the module. This system doesn't see obstacles lying between one module edge and another. The developers worked around this limitation in several ways:

* Most decorations are destructible — the game has a mechanic that destroys simple objects when a bot gets stuck on one. If you've ever seen a xeno blow itself up on an explosive barrel, that's why. Simple objects themselves are not visible to bots.
* More complex locations consist of smaller modules, which creates a denser connection grid. This series can be combined into clusters that improve navigation.
* Levels have navigation aids placed in the form of waypoints and/or SplinePaths. They're used only where bots evidently need them. In levels, these are usually single locations, often with static geometry in the middle of rooms or vertically developed.
### Waypoints

Waypoints are navigation aids for aliens. They don't work for other bot types. They're used to generate climbing paths, e.g., for the cliff in Stranded or vertical rooms in Invasion. Waypoints don't work across modules — they should only be used in one larger location. When working on a level, you need to plan right away whether it's better to build a room from several modules or make one module + waypoints.

In Blender, waypoints are added from the menu: **Add => AvP => Navigation => Alien Waypoint**. This adds box-shaped Placeable objects to the scene. They should be placed so that their center is in the wall/floor and they intersect with the next waypoint — without this, navigation won't see the next point and the surface on which the path is to be generated.

![](img/menu_nav.png)
### Patrol Path

Patrol Path isn't really a typical navigation aid — it's used to designate patrol paths for marines.
The tool doesn't designate a path in the "go by points" style but "go through these modules," so the final curve shape doesn't matter much. There are only a few NPCs in the entire game that use it — e.g., the smartgunner in the dark room in the bonus Derelict level.

Below: a curve drawn through a corridor:

![](img/patrol_path.png)

The path is added to the scene from the menu: **Add => AvP => Navigation => Patrol Path** and is drawn like a typical Blender curve. After doing this, it must be assigned to the selected Marine. You need to set his **Behaviour** to **Patrol Route** and point to the created object.
**Note! An empty "Patrol Route" is not tolerated by the game, and an improperly set one will cause a crash.**

![](img/tab_patrol_path.png)
### Stairs

Modules have a special "stairs" function. Enabling it instructs NPCs to ignore navigation and rigidly walk up the stairs. This setting is meant to reduce AI navigation problems in modules that are stairs — and it's in them that this function should be activated.

![](img/tab_stairs_duct.png)

### Air Duct

A module option — when a bot finds itself within it, it instructs it to crouch so it can fit through the passage. Applies only to aliens.
### AI Clusters

If the level has a larger multi-module location, you can generate a navigation cluster for it. A cluster marks the location's modules as one "room" for NPC navigation.

This is done in the **AI Navigation** panel.

It's done by entering a module name in the **Cluster Head** field — typically this will be the module lying in the center of the location. All modules of the "room" should point to the same **Head**.
The Head itself, however, cannot have a cluster assigned.

---

## Simple Objects

A Simple Object in the game engine is an additional 3D object that is not part of modules or their static fill. Most often they serve decorative functions (e.g., cabinets, tables, crates, barrels, etc.) or serve a gameplay function (platforms, buttons). They often offer some form of interaction, and for this reason they can be divided into several types.

In Blender, any geometry can be converted to a Simple Object. This is done on the Object tab — simply change the object type from the default Module in the drop-down list:

![](img/tab_simple_object.png)

**The simplest** object of this type is exactly that — set with this type and without additional options — it will serve as static geometry — with the drawback that it won't be visible to bots. Navigation doesn't account for the existence of this type of content in the game world. Additional properties don't change this limitation either.
### Lights

**Lamps** are destructible **"Simple Objects"** with their own dynamic point light. Their description is already in the chapter: [Lamps](#lamps)
### Destroyable Objects

The game contains a whole range of destructible things: from ordinary furniture to explosive barrels. These are **Simple Objects** configured for destruction.

In Blender, this is done by activating the **Destructible** option in the object panel:

![](img/simple_destructible.png)

**Integrity** defines the amount of damage the object can take before disappearing. These values are nothing more than its hit points.

If the object being created is to serve as an explosive barrel, you can set **Explosion** for it:

* **None** — default value. This is the one to change for the prop to explode
* **Small** — Small, standard explosion.
* **Big** — Large explosion, resembling a SADAR missile explosion.
* **Molotow** — Blast with flame ejection. Sets fire to all characters within its range.

![](img/dropdown_explosion.png)

For the destroyed object to actually break apart instead of just disappearing, it must have the **fragmentation** option active.

This is done in the **Fragments** section.

Fragments in the outliner must be children of the object to be broken. Properly attached ones will be visible on the panel. The fragment settings themselves don't matter — the exporter will overwrite them automatically and mark the content as type FRAGS.

Fragment models should be modeled yourself or copied from the shape gallery.

Below — a cabinet breaking into three fragments, two pieces each:

![](img/simple_objects_frags.png)
### Switch

Switches are **Simple Objects** acting as buttons, levers, and knobs on game levels. Most often they're used to open all kinds of doors — e.g., the infamous lever behind the breakable glass at the beginning of Derelict. :)
They have the ability to send signals and trigger objects.

The most important settings are at the top of the panel:

* **Target** — Target for the button. It can be any object that has "Message" or "Inactive" options.
* **Action State** — Determines from which state the button's target should be toggled. In most cases, it will need to be "active."
* **Extra Info** — Additional, hardcoded codes that can be sent as a "message" from the switch:
	* 0 — Default value.
	* 1 — "Arm the target" without displaying a "message."
	* 2 — Play and display "message."

Extra Info is typically used to simultaneously display text and handle an action in the retail campaign levels.

![](img/simple_switch.jpg)

**Behavior** — defines the button behavior on activation:

* **Wait** — Default behavior. The button "waits" to be pressed and stops working after use.
* **Timer** — The button starts the target and turns it off after the time defined in the **Time** field. This is the behavior of the secret doors in Invasion.
* **Toggle** — reusable button. Each subsequent press does the opposite of the previous state — typical on/off. Setting the default State is key for this behavior.
* **Time Delay** — the button activates the target with a delay set in Time.

>Note: Times are defined in seconds.

**Flags** — special functions for campaign levels. They're typically used to handle a door or platform only once (e.g., the beginning of the predator bonus level **Tyrago**):

* **StartOn** — the switch starts "pressed"
* **Second activation sends the same** — a toggle that, instead of doing "**on/off**," does "on/on"
* **Second activation sends nothing** — the second button activation doesn't send a signal.

>Only one special flag can be active at a time.
### Fans

In the game, fans protect ventilation duct inlets and serve as an additional threat to players. The engine combines wind zone handling and object animation.

Object rotation is calculated from the object's pivot, and it should always be centered. The wind zone, however, is generated procedurally based on mesh bounds. Its range is hardcoded to a distance of 16 m in both directions from the object's center. The blast strength decreases with distance.

Touching the polygons of active blades kills characters — fans have a hardcoded death function for them. Since this function is not a "zone," there's a non-zero chance in the game of getting lucky and flying through the rotor in one piece ;-)

In Blender, the fan is an object of type **"Simple Object"** with the **"Fan"** function active:

![](img/simple_fan.png)

* **Strength** — Suction strength (positive values) or repulsion (negative values).
* **Spin Up** — for fans that can be activated — defines the time in which the blades reach full rotational speed.
* **Spin Down** — for fans that can be deactivated — the time after which the blades come to a complete stop.

Fans require an active animation from the **"Movement"** panel. They don't require a path but use the following settings:

* **Seconds** — typically the time in which the animation plays — for fans, it defines rotational speed. The lower the value, the faster they rotate.
* **Advanced** — animation details:
	* **Sections** — animation steps to convert to animation in the range 1–12.
	* **Turn** — Degrees per animation section (for fans: 3xSection x 120* Turn gives standard rotation)

**Behavior** — animation behavior:

* **Loop** — determines animation looping. For fans, it must be enabled
* Moving at Start — Should the fan be active from level start?
* **Loop Back and Forth** — whether the animation should be Ping-Pong style. For fans, it should remain <u>disabled</u>.
* **Smooth** — sets animation interpolation smoothing. Useful for situations where it seems to stutter. In practice, with fans, it's only needed with a large number of sections (3+).

>**Note: Blender uses the X+ axis as the fan "front" by default. You must remember this when creating the fan model — otherwise, it won't rotate on the correct axis.**

### Lifts

Lifts are a feature dedicated to single-player mode. They have hardcoded mechanics that track the player's position and automatically move the platform to their height. By default, the movement of an (active) lift is performed upon detecting collision with the player.

In Blender, a lift is an object of type **"Simple Object"** with the options **Platform Lift** + **Movement** enabled, with an assigned path. You can also add it to the scene using a predefined configuration from the menu: **Add => AvP => Objects => Platform Lift**.

![](img/simple_lift.jpg)

The lift offers the following options (disabled by default):

* **Starts Disabled** — when enabled, the lift starts in inactive mode and requires a trigger to toggle its state.
* **One Use** — a unique option that allows the lift to make only one trip (like e.g. the first platform in the predator's **Invasion**.)

The lift also requires a specified path from the movement tab:

* **End Point** — indicates the place to which the platform will move. In Blender, any object or the dedicated placeable **"End Point"** (**Add => AvP => Gameplay => End Point**) can serve as it. In both cases, the pivot of the indicated object is what counts.

### Moving Objects (Tracks)

**Simple Objects** can be driven by simple animations using tracks (similarly as with lifts). There are a few such moving decorations in the game — e.g., the crane on the alien's fourth level — **Gateway**.

The general recipe for such an object is similar to [Lifts](#lifts). You need to give the geometry **Type: Simple Object**, enable **"Movement"** by checking **"Has a Track"**, and point to the movement target in the **End Point** field.

![](img/simple_tracks.jpg)

**Behavior** — is shared with other objects that use tracks (see: [Fans](#fans)) — for decorative objects, the recommended settings are:

* **Moving at Start**: On
* **Loop Back and Forth**: On
* **Smooth**: On

If the animation is supposed to start after a trigger, additionally turn off **Moving at Start**.

>Note: Objects using tracks don't support destruction with explosion — they can only break into pieces.

---

## Pickups

Pickups — as the name suggests — are everything the player can find, pick up, and add to their inventory.

In Blender, pickups can be added to the scene in two ways: as a placeable from: **Add => AvP => Pickups** or by marking geometry as: **Simple Object** with the **"Is Pickup"** option (Simple Pickup).
### Types

**Placeable Object** differs in functionality on the Blender side — the extension will import the pickup model from the "**shape_rifs**" folder, so the pickup is essentially "ready."

>**Note! If "shape_rifs" is missing, the extension generates a default cube instead of performing an import.**

**Simple Pickup** offers customization for those who'd like to create their own asset to pick up, e.g., a card or key.

![](img/menu_pickups.png)

Among the ready-made pickups are, among others:

* Security Pass — the key known from the Colony level.
* Energy Orb — predator's "Field Charge" energy regenerator.
* Ammunition:
	* 10mm
	* Flamethrower Fuel
	* Grenades
	* Minigun Ammo
	* Pulse Grenades
	* SADAR Rockets
	* Smartgun Ammo
* Weapons:
	* Flamethrower
	* Frisbee Launcher — called SKATER in the game
	* Grenade Launcher
	* Marine Pistol
	* Minigun
	* Pulse Rifle
	* SADAR
	* Smartgun
* Marine Pickups:
	* Armour
	* Medkit
### Alternate Locations

The AvP game engine offers the ability to randomize Pickup positions — on each level start, their spawn points will be drawn from assigned alternate locations.

In Blender, **Alternate Locations** is available from the menu **Add => AvP => Gameplay**. After adding it to the scene, place it in the outliner hierarchy under the object that is to use it. A correctly performed operation will display this point on the **Alt. Location** panel:

![](img/alt_locations.jpg)

Of course, the markers should be placed in the locations you want to be taken into account.

In addition, the **Alt. Location** panel offers the **Group** setting — as the name suggests, it allows grouping of randomization points. If you'd like sets of objects to be moved together instead of individually, e.g., 3 medkits, a pistol, and armor using either points A, B, and C or D, E, and F, just assign them a number other than 0. The zero value always means individual randomization.

> **Alternate Locations** supports, besides **Pickups**, also **NPC Generators** and **Simple Objects**. Their configuration looks the same as for **Pickups**.

---

## Triggers

The system driving level logic in AvP is unfortunately largely spaghetti :) It's clearly visible that the logic was made by the developers to support the campaign, not as a coherent game-wide system.

In AvP, logic toggling happens via transmitted key-codes and "messages" between sending objects and receiving objects. Triggers can be: a **Simple Object** with destructibility active, a **Simple Object** marked as **Switch**, and an invisible "Area Switch" zone. The whole thing is wired together using **"Linked Switches"** and **"Multi-Switches"**.

In Blender, logic objects and their pre-configured setups are available under the menu: **Add => AvP => Gameplay.**

### Area Switch

Area Switch is the most ordinary **Trigger Volume** known from popular game engines. It's an invisible "box"-shaped collision — upon contact with it, a signal is sent to modify the zone's target.

This trigger can be used to do things like: turning a light on/off on entering a room, waking up an alien when approached, or spawning additional enemies after crossing a door threshold. The zone is configured with: Target and Behavior.

**Target** — Defines the zone's target:

* **Add/Remove** — Buttons adding or removing targets from the list.
* **Message** — Type of signal to pass to the target — usually it's **on/off**, but there are also a few special signals that, in addition to handling the signal, also trigger FMVs or story texts. These are hardcoded codes:
	* **on, code 1** — Mission Objective: visible and completed; **Message**: armed without showing; **Track**: start forward.
	* **on, code 2** — Mission Objective: possible and completed; **Message**: armed + show text/FMV; **Track**: start backward
	* **off, code 1** — Mission Objective: none; **Message**: disarmed
	* **off, code 2** — Mission Objective: none; **Message**: disarmed (code 2)
	* **on, code 6** — Mission Objective: MakePossible + DontComplete — becomes possible but not completed (then you need to send a regular "on"); lamp: Strobe.
	* **off, code 6** — Mission Objective and lamp: ignore; other targets like "off".
	* **on, code 8** — Lamp: Flicker mode; switches, kill-zone, and self-destruct ignore the code, **Track** doesn't start.
	* **off, code 8** — Lamp: ignores (the code only changes the type and is read on "on"); other targets like "off".

**Behavior** — It's shared between **Switch** and **Area Switch** — defines the zone's behavior on activation:

* **Wait** — Default behavior. The zone "waits" for the user and stops working after use.
* **Timer** — The zone starts the target and turns it off after the time defined in the **Time** field.
* **Toggle** — reusable zone. Each subsequent entry does the opposite of the previous state — typical on/off. Setting the default **State** is key for this behavior.
* **Time Delay** — the zone activates the target with a delay set in Time.

![](img/area_switch.jpg)

### Kill Zone

**Kill Zone** is a special variant of **Trigger Volume** used to deal damage to characters. In the game it's usually used to prevent the player from getting into an area where they could get stuck (e.g., behind closing gates on Temple) or to implement an **Environment Hazard** (e.g., fire streams — also on Temple). It also serves as a safeguard for pits where the player could otherwise survive (e.g., the bottom of Waterfall or the bottom of the Area52 shaft).
Kill Zone doesn't distinguish players from NPCs.

In Blender, Kill Zone is added from the menu **Add => AvP => Gameplay => Kill Zone**. It's a placeable with a box geometry that serves as collision. It should be placed and scaled to the location that is to deal damage and/or kill characters.

Kill Zone is fairly self-contained and doesn't have many settings:

* **Damage** — Defines the damage dealt per second. 0 means instant death, which is the default value.
* **On at Start** — Whether the zone should be active on level load. The property can be modified with triggers (e.g., Temple does this for fire streams)
* **Only Colliding Targets** — This is an unusual option that seems to be a hack for some places in the campaign. When enabled, the zone ignores objects that don't have collision. It serves as an additional condition for death pits.

![](img/kill_volume.png)

### Multi-Switch

**Multi-Switch** is a "virtual" helper object for level logic. It has no geometry of its own and is not a zone. The object is a logic gate that can be triggered — everything that the switch has listed on its panel will be executed. It's the tool for performing more complex operations — below is an example where, on activation, the following happens: fan off, sound off, light toggle, and particle emitters start:

![](img/multi_switch.png)

Behaviors are shared with **Switch** and **Area Switch** with one exception:
* **Time Delay (Autoexec)** — Executes the list of behaviors automatically at level start after the set time elapses.
### Link-Switch

Link-Switch is another virtual logic object. It sends a signal after all objects pointing to it also send a signal (in the engine, Link-Switch acts as the equivalent of an "AND" gate).
It's best to think of it as a bridge observing conditions, e.g. When X is destroyed, button A is pressed, and the player enters zone X — perform the things from the list. This is how, for example, the opening of the cells and doors on the **Vaults** level is done after all terminals are destroyed — using a **Linked Switch**.

![](img/linked-switch.png)

The object panel in the **Linked Switches** field displays objects that point to it as a target. When **all** of them send a signal, this one will also do so to the targets defined in the **"Targets"** list.

A typical path for such gates will look like this:

(Area)Switches => Linked Switch => Multi-Switch
### Mission Objective

This is another "virtual" object with a special purpose. It defines the behavior that ends the Single-Player level. This object must be the target of a selected **Area/Multi Switch**.

![](img/mission_objective.png)

The **Possible** setting determines whether the objective can be completed right away, or whether it must first be "armed" by another trigger. In most cases "on" will be the correct value.

>**Note! There can be only one Mission Objective per level!**
### Messages

Message is a virtual object that handles story texts and FMV screens on Single-Player levels. It can be triggered by a signal from any object that can send one — usually from **Switches.**

The object indicates which text or movie should be displayed (or both). This is done by selecting the text ID number. The texts themselves are hardcoded inside the source code — in the languages.txt file — fortunately, the extension offers the ability to decode this file and displays a preview of the content for the selected id on the panel:

![](img/message.png)

**Film Number** specifies the id for the fmv. The spoken text corresponds to the same number, so I recommend that when playing a movie, you always use the same **Text Number**.

---

## VFX

### Corona

A corona is a special polygon that the game engine treats as a classic sprite — semi-transparent and rotating toward the player. The game uses it to simulate a glow effect around light sources. The polygon in the game is multiplied by the point light's color.

In Blender, you need to model it manually in the lamp object. This is done by placing a plane between the lamp and the generated point light (which is always spawned at local position 0.0.0 of the object).

Then you need to assign it a material (the engine uses lights.rim) and map it so the texture properly fills the polygon.

Finally, enable the **"Corona"** option for the selected material on the tab: **Material => AvP Material.**
### Emitters

The game doesn't have an exceptionally large number of environmental particle effects — on the game's levels they are various types of sparks, steam, and smoke. In a few places you can also encounter fire. The largest one is... the waterfall on the predator's first level, which is made up of cleverly arranged steam effects.

In Blender, the particle system from the game can be added to the level from the menu: **Add => AvP => Effects => Particle Emitter**. In addition, in the same menu you'll find pre-configured effect presets for the previously mentioned emitters.

![](img/menu_effects.png)

The most important setting of the Generator is "Type" — it determines what effect will spawn in the game and decides which parameters appear on the panel:

* **Flame** — blasts of fire — you can observe them e.g. in the predator's **Temple**, which restrict access to the shrine.
* **Sparks** — sparking — usually accompanying damaged equipment
* **Steam** — steam, usually used near various kinds of pipes, simulating "leaks"
* **Black Smoke** — also steam, but with a darker texture.

![](img/vfx.png)

Effects can be configured with:

* **Rate** — Specifies the number of particles emitted per second from the emitter.
* **Speed** — Speed of particle movement in m/s.
* Additionally, the **"Sparks"** emitter type has its own unique settings:
	* **Probability** — Chance of emitting a burst of particles.
	* **Frequency** — Specifies time intervals (in seconds) between particle bursts.
* **Active** — Defines whether the emitter is enabled from level start. It can be turned off for situations where effects are supposed to appear e.g. only after something is damaged or destroyed.

Sounds can also be assigned to effects: [Sound Effects](#sound-effects)

### Sky

In AvP, unlike traditional games using Cubemap/Skyboxes, the sky is rendered procedurally using a dedicated function.

The engine offers:

* **Clouds** — overcast sky generated using Perlin noise.
* **Night Sky** — starry sky generated using a particle emitter with star sprites (`Common\partclfx.RIM`).

The scene can contain only one sky type. In Blender, it's selected on the tab **World => World Data Block => AvP Level Settings**.

![](img/level_settings.png)

However, defining where the sky should be visible depends on the modules. Selected modules must have cutouts for the sky and have the **"Sky"** option active.

Clouds can additionally have their color set — however, it's not respected for the night version, and that version has a black color imposed from above.

The game also has "space" type backgrounds, but these aren't generated procedurally. Space backgrounds are built using large textured models visible from the level's windows.

![](img/sky.jpg)
### Glass

In the AvP engine, transparency is a polygon property. In Blender, it can be assigned via a material with the **Transparent** option available on the **"Material"** tab and the **"AvP Material"** roll-out. The game treats all semi-transparent objects as glass with 50% transparency. This is a hardcoded value and cannot be modified.

If the model can be walked around, it's worth also giving it the "Two-Sided" flag so it renders from both sides.

![](img/glass.jpg)

Of course — if the object is to break, it must be of Type: "**Simple Object"** with the **"Destructible"** option active and fragments attached: [Destroyable Objects](#destroyable-objects).

For quickly creating breakable objects, I recommend the official extension: **Cell Fracture**.

### Texture Animation

Since the game engine has no materials and also no ability to swap textures at runtime, animated surfaces are done by modifying the model's UV map.

In Blender this is a fairly complex issue, as the process requires additional UV channels. Animation setup is done on the **AvP Texture Animation** panel, which is available for every geometry type, on the **Object** tab:

![](img/tab_texanim.png)

Before starting work on the animation, you must have a finally mapped and textured model that will use it. I recommend taking this to heart, because if you don't — or it doesn't have the final base UV — you'll have to repeat the next steps a few times.

After clicking the **"Add Texture Animation"** button, the panel will expand with options:

* **Material** — indicates which texture will be used in the animation
* **Base UV** — Blender allows naming UV channels — make sure the animation's base UV matches the channel containing the object's mapping. The same channel is also used as the first (zeroth) animation frame. You can check this in the **UV Editor** or on the **Data => UV Maps** tab.
* **Speed** — in frames per second — configures the animation playback speed.
* **UV Interpolation** — Defines whether the channels are merely switched in-game, or whether UV vertices are smoothly morphed between "frames".
* **Loop** — Controls animation repetition. When the option is off, the animation plays once and won't repeat. It should usually be **"on"**.
* **Preview Frame** — after making the animation, you can use this slider to preview the animation in Blender. Of course, the preview doesn't support interpolation.
* **Animation List** — this is the heart of the system — it displays the list of UV channels taking part in texture animation. The **Add Frame** and **Remove Frame** buttons respectively add or remove "frames".
* **Remove Texture Animation** — removes the animation block along with the UV channels serving as frames.

The most important animation work, however, is done in the UV editor. That's where you need to manually map each animation frame. Channels are selected from the list in the top-right corner of the **UV Editor**:

![](img/textanim_uv_editor.png)
![](img/textanim_frame.png)

A properly mapped object won't "float" while using the preview:

![](img/textanim_preview.gif)

### Water

In AvP, water surfaces are unfortunately hardcoded, and it's not possible to add them to levels "out of the box." You can "hook into" them — the engine generates them procedurally from code based on the level name and module name.

If the level being created is for single-player mode and will overwrite an existing campaign level, you can "substitute" the module in which water will be generated at the location and size where it originally occurred.

Modules must match by name and location:

| Level                | Module Name                         | X Position         | Y Position          | Z Position                        | Size (m)       | Texture           |
| -------------------- | ----------------------------------- | ------------------ | ------------------- | --------------------------------- | -------------- | ----------------- |
| `fall`               | `stream02`, `stream03`, `watergate` | 68.581 → 87.869    | 93.696 → 105.385    | −12.925                           | 19.29 × 11.69  | `water2.RIM`      |
| `fall`               | `fall01`, `well01`…`well08`, `well` | waterfall: 175.545 | waterfall: 51.026   | +3.039                            | 112.95 × 15.54 | procedural        |
| `fall_m`             | `stream02`, `stream03`, `watergate` | 68.581 → 87.869    | 93.696 → 105.385    | −12.925                           | 19.29 × 11.69  | `water2.RIM`      |
| `fall_m`             | `fall01`, `well01`…`well08`, `well` | waterfall: 175.545 | waterfall: 51.026   | +3.039                            | 112.95 × 15.54 | procedural        |
| `invasion_a`         | `hivepool`, `hivepool04`            | 20.767 → 36.353    | 30.238 → 41.927     | +35.800                           | 15.59 × 11.69  | `water2.RIM`      |
| `invasion_a`         | `shaftbot`, `shaft01`…`shaft06`     | −15.471 → −1.800   | −55.875 → −36.392   | +12.220                           | 13.67 × 19.48  | `water-shaft.RIM` |
| `derelict`           | `WATER-01`                          | −102.799 → −87.216 | −200.964 → −180.986 | −32.000                           | 15.58 × 19.98  | `water2.RIM`      |
| `genshd1`            | `05`                                | from module bounds | from module bounds  | `−(m_maxy + world.vy − 500)/1000` | 15.59 × 15.59  | `water-shaft.RIM` |
| `e3demo`, `e3demosp` | `water1`                            | —                  | —                   | —                                 | —              | —                 |

Below: water from **Derelict** on a custom level:

![](img/water_derelict.jpg)

### Mirror

The mirror appears only once in the game — at the very beginning of the **Derelict** level. Its generation function is also hardcoded, and there's no way to manually use a mirror in custom levels.
You can only overwrite Derelict with your own level and meet the function's conditions.

Conditions:

* Level name: `Derelict.RIF`
* Internal `RIFFNAME = derelict`
* Module named: `start-en01`

**How it's done:**

The mirror flips objects in the module, the X position relative to the plane, and negates the first row of the rotation matrix:

Mirror plane: `Axis - vx`, so X = −5 596 mm = −5.596 m.***

### Rain

The rain effect is another hardcoded effect. As with the previous cases of this type, the only way to obtain it is to overwrite the level in which it occurs and meet the function's conditions.

Rain is handled by levels: **Derelict**, **Colony**, **Invasion** (only in the alien bonus version) and rendered in **modules with specific names**. Module positions are treated differently by individual levels — details in the table below:

| Level        | Module Names                                                                                                            | Module Position                                                                                                                                                                       |
| ------------ | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `genshd1`    | `largespace`, `proc13`, `trench01`, `trench02`, `trench03`, `trench04`, `trench05`, `trench06`, `trench07`, `trench09` | **irrelevant** — drop starts at **Z = +10.0 m** in rectangle **X −77.0…134.0 m, Y −145.0…48.7 m** and dies at **Z = −3.0 m** (`HandleRain(999)`)                                     |
| `genshd1`    | `05`                                                                                                                    | **relevant** — X/Y rectangle from module bounds, drop starts at **Z = +21.0 m** and dies at **Z = −(m_maxy + world.vy − 500)/1000 ≈ module top − 0.5 m** (`HandleRainShaft`)        |
| `invasion_a` | `shaftbot`, `shaft01`, `shaft02`, `shaft03`, `shaft04`, `shaft05`, `shaft06`                                            | **relevant** — X/Y rectangle from module bounds, drop starts at **Z = +107.08 m** and dies at **Z = +11.73 m** (`HandleRainShaft`)                                                    |
| `derelict`   | `water-01`                                                                                                              | **relevant** — X/Y rectangle from module bounds, drop starts at **Z = 0.0 m** and dies at **Z = −32.0 m** (`HandleRainShaft`)                                                         |

---

## Audio

Aliens vs Predator was created in times when computer memory was still counted in MB and practically everything had to be compressed and optimized. The engine builds the audio list for each level separately, instead of streaming it on demand (as in modern solutions).

What this means:

* Sound archives are divided by scenes.
* These archives are indexed by lists.
* A level can only use one archive and one list.
* Sounds repeat between folders and lists.
* Lists are hardcoded (*and for now I don't see a way around this*).

When creating a custom game level, you're limited to choosing one audio file list. It's selected in: **World => Data Block => Level Settings.**

### Sound Directory

Specifies the archive from which the level will draw sound files for **Sound** objects.

When creating a level, you can only specify which list it should use, which limits the audio set to the list's files. The path in this field determines which audio files can be selected in **"AvP Placeable"**.

>**If you want to place sounds on your level, this path must be set!**

### Ambient Sound

In Blender, ambient sound objects are added to the scene from the menu: **Add => AvP => Sounds => Sound**.

Sound is a **Placeable** object with an auto-generated sphere model and transparent material. The sphere is used to visualize the range, which is defined simply by scaling the object. Only uniform scale is respected:

![](img/placeable_sound.jpg)

In the **Sound** object panel, you set:

* **Source** — Specifies the .wav being played
* **Inner** — "Inner" sound range in which the .wav is played at maximum volume. Values range from 0.0–1.0, where 0.5 is half of the rendered range sphere.
* **Volume** — Volume of the played .wav file
* **Pitch** — Tonal modification of the sound. You can use this option to differentiate the same sounds from each other.
* **Autoplay** — Defines whether the sound will play from level start. Enabled by default.
* **Loop** — Defines whether the sound should be played as looped.
* **Play** — "Preview" of the selected sound. Playback is done directly in Blender from the .FFL file.

![](img/tab_sound.png)

### Sound Effects

Besides ambient sounds, the game allows you to assign sounds related to effects: emitters, destructibility, moving objects — Fans, Lifts, Tracks.

> Doors have a hardcoded sound whose pitch is calculated relative to the object's size.

#### Emitters

Each [Emitters](#emitters) can have its own configurable sound — its settings are similar to a typical Sound object:

![](img/emitter_sfx.png)

* **Outer** — Defines the sound range in the scene.
* **Inner** — The full-volume range of the effect relative to the above.
* **Volume** — Overall volume of the .wav file
* **Pitch** — Tonal modification of the played sound.
* **Loop** — Sets whether the sound playback loops. Effects will typically have this option enabled. Sound activation happens together with effect activation.
* **Play** — Starts the sound preview.

#### Destructible

**Simple Objects** with the **"Destructible"** option active can have an assigned sound played when they're destroyed. It plays once and goes silent. If it's missing, a hardcoded sfx will be used.

![](img/simple_destructible.png)

#### Tracks Objects

Moving objects — whether decorations or, e.g., lifts with an assigned path — have as many as three sounds:

* **Start Sound** — The defined sound plays once — when movement begins.
* **Loop Sound** — The looped sound plays for as long as the object is moving.
* **End Sound** — This is the sound that ends the object's movement.

Tracks share settings with **Sound Objects** and **Emitters: Outer, Inner, Volume, Loop**. Since preview only works for a single .wav, it isn't available here.

![](img/tracks_sfx.png)

>Note! Sound support from **Tracks** by **Fans** is only partially handled — it uses only **Loop Sound** and 2x **Start Sound**. Most retail levels give the blades their own separate sounds or use only **Loop**.

---

## Export

The export window opens via: **File => Export => Aliens vs Predator .RIF**. It's used to finally save the completed scene to a format understood by the game: .rif

![](img/export_window.png)

### Level Settings

This is where the final settings for export are located:

**Export Mode** — Defines what exactly the exported content is:

* **Level Skeleton** — Export is treated as a game level
* **Single Shape** — If, for some reason, someone wanted to save content as a regular model in the ancient, exotic .rif format, they can do so with this option :)
* **Multi-Object** — as above, but for a model containing sub-meshes

**Export Selected** — Specifies whether the exporter should look at the entire open scene or only at what's selected in it. Fairly obvious :)

**Link Mode** — Specifies the module linking method (more on this in the module-dedicated section). Available options are:

* **Auto** — automatic detection based on module bounding box adjacency. Generally, this option is for quick tests and shouldn't be used in full production. This is because automatic mode doesn't see cutouts in geometry for passages, so it will collect redundant links or only connect single pairs.
* **By Outliner** — A very convenient solution based on the hierarchy of objects placed in the Blender scene outliner. It's okay for simple levels but won't work for more complex ones. Links generated this way only see their parent and child.
* **By List** — the traditional linking method known from Inteng. It's the most labor-intensive but also the most effective way to generate links, giving the developer full control. The export pulls the lists from AvP Objects components and generates links 1:1 accordingly.

### Custom Name

Some game functionalities are hardcoded. They're recognized by the internal name **RIFFNAME**. Normally it's not visible anywhere to the player, but it can be important for developers.

Among these functionalities are, among others:

* Mirrors in Derelict
* Queen behavior
* Ducks Easter Egg (it's bugged and doesn't work, but the functionality exists)
* Dropship and predator ship animations

By default, the **Custom Name** option is disabled, and the internal **RIFFNAME** is set by the exporter to the file name.

### Export RIF

Used to perform the final save.

A few notes:

* By default, the game doesn't support custom single-player maps. If you want to build one, you must overwrite one of the original maps in the **Aliens versus Predator Classic\avp_rifs** folder
* If you're creating a custom map for Skirmish or multiplayer mode, it must be saved to: **Aliens versus Predator Classic\avp_rifs\Custom**
* If the level is to be used for co-op mode, it must be in: **Aliens versus Predator Classic\avp_rifs\Custom** and have the suffix **(c)**, e.g. **example(c).rif**
* Don't name your maps with more than 8 characters — AvP contains a bug that misaligns text in the main menu. It's not critical, but it will look ugly :)

### Advanced

Some retail levels have a modified global scale via a global float. The **Global Scale** setting serves this purpose.
In addition to scale, this tab contains debug settings. Useful for extension developers — less so for users.

---

## Examples

The Extension includes examples:

* **avp_examples.blend** — sample maps with references to individual exporter functionalities
* **avp_levels.blend** — a fully functional single-player map "Bugout" entirely made in Blender. It's from this map that the screenshots used in the manual come :)

The archive with the example .blend files can be downloaded from:

* ModDB / IndieDB: *Coming Soon*

---

## FAQ

**Is it possible to import and edit .rif?**

For now — no. The exporter only supports shape import — decorative 3D models. Importing full levels is on the roadmap, but it first requires achieving stability and full export support.

**What about XYZ?**

Planned features and bugfixes can be tracked on the project's GitHub under the **Issues** and **Project** tabs. All kinds of questions, requests, and problems can be posted in the **Discussions**.

**Can I open the exported map in the classic Inteng editor?**

Yes. If the game reads the level, then Inteng, which is powered by the same engine, will open it as well. There's nothing stopping you from creating geometry in Blender and then setting up the logic in the official modding tool, if that's what you need.

**My level crashes when I try to load it in the game!**

Verify that modules don't overlap. To be sure, reset their origins to 0.0.0 of the scene and try again.

**After loading the level, my player is in total emptiness!**

You're missing a valid spawn point. To prevent a crash, the exporter automatically supplements it and adds it at world point 0.0.0 — if there is no module at that location, the player will appear in a non-playable area where the game has nothing to render. Normally the engine tries to fix such issues by teleporting to the nearest module, but this safeguard works with varying success.
Add a spawn to the level according to [Players](#players)

**Nothing is visible in my level — even after adding a light to it. Flares don't brighten anything either.**

You're in a module that is missing textures. The game doesn't render polygons without textures, so there's nothing to illuminate. Assign materials to surfaces according to [Textures](#textures)

**Why does black appear in passages, and it disappears when I get closer?**

The module visibility graph isn't rendering correctly due to gaps in the module links. Fix the links according to the chosen method: [Module Linking](#module-linking)

---

## Trivia

A few interesting finds from the game's source code:

**Lifts and Floors**

The game contains code for an unfinished lift system supporting a multi-stop floor layout and buttons for it. Could it be that in the **Earthbound** shafts you could travel by cabin?

**Deployable Sentry Turret**

The source code contains an empty fragment regarding deploying automatic sentries. Additionally, in shapes_rifs there's a pickup model for such a turret. The feature was evidently planned but never implemented.

**Roguelike Campaign**

The game's source code contains an early flow for marine and predator. According to it, levels 1-3 were connected and had a more open character. The Marine had to collect and upgrade a clearance disk to unlock access to individual sections of the colony, and the predator — to destroy Area52 base terminals. The Marine probably started somewhere in Colony, not Derelict.
The Alien levels were created after this idea was abandoned.

**Xenoborgs**

One of the xenoborgs on Odebenus was named "Xenoshit" by a developer :) Evidently even within the team, opinions on this idea were divided ;-)

**Ducks**

In the alien bonus level "Invasion," there's a bugged easter egg. Models of ducks were supposed to float on the water near the spawn. These assets contained a full physics simulation, including buoyancy and floating on waves. During development, the ducks were replaced with a model of cigarette packs, but their name was also changed. As a result, the engine can't find them and never spawns them.

**Mirrors**

Ultimately, there's only one mirror in the game on the Derelict level, but the source code reveals it was also planned (or was used) in other places:

```c
#if 0
if ((!stricmp(LevelName,"e3demo")) || (!stricmp(LevelName,"e3demosp"))) {
    if (modulePtr->name == "marine01b" && ModuleCurrVisArray[m_index] == 2)
        { MirroringActive = 1; MirroringAxis = -149*2; }
    if (playerPherModule->name == "predator"/"predator01"/"predator02"/"predator03")
        { MirroringActive = 1; MirroringAxis = -7164*2; }
}
#endif
```

**Paintball Mode**

The game's developer build has a test game mode for... decals. In this mode, you paint selected decals onto the level's geometry. It has its own selection list, key bindings, and preview generation.
Unfortunately — the mode can't be launched with the '-debug' command alone.