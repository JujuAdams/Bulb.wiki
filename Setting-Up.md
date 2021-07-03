## How do I import Bulb into my game?

GameMaker Studio 2 allows you to import assets, including scripts and shaders, directly into your project via the "Local Package" system. From the [Releases](https://github.com/JujuAdams/bulb/releases) tab for this repo, download the .yymp file for the latest version. In the GMS2 IDE, load up your project and click on "Tools" on the main window toolbar. Select "Import Local Package" from the drop-down menu then import all scripts and shaders from the Bulb package.

&nbsp;

## How does Bulb work?

Bulb is comprised of three main components:

1. [Renderers](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)
2. [Lights](GML-Functions#bulblightrenderer-sprite-image-x-y-constructor)
3. Occluders ([dynamic](GML-Functions#bulbdynamicoccluderrenderer-constructor) and [static](GML-Functions#bulbstaticoccluderrenderer-constructor))

Renderers act as the main "controllers" for Bulb's lighting system. Lights and occluders work together to create areas of light and shadow, and both lights and occluders must be added to the same renderer to affect each other. Renderers contain a [surface](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Surfaces/Surfaces.htm) that is used to hold lighting data, and they also contain a handful of [vertex buffers](https://manual.yoyogames.com/Additional_Information/Guide_To_Primitives_And_Vertex_Building.htm) that are used to hold occluder geometry in a format that's fast for a GPU to render.

Renderers must be updated regularly (typically once a frame) in order for the lighting information on their surface to be up-to-date with the current game state. Renderers must also be manually instructed to draw their surface for that surface to be visible. We'll cover how to do this below. Finally, renderers **must have their memory freed manually** by calling their `.Free()` method when you don't need the renderer any more. Not calling `.Free()` will result in a memory leak that may end up crashing your game.

Lights are sprite-based point sources. They can be rotated, scaled, translated, coloured etc. as you see fit by adjusting their [member variables](GML-Functions#bulblightrenderer-sprite-image-x-y-constructor). As mentioned above, lights must be added to a renderer to be visible. Lighting sprites respect the origin of a sprite so directional lights, whilst internally considered point sources within Bulb, are supported by moving the sprite's origin.

Occluders are defined as a series of shadow-casting edges ("lines") that are typically arranged into polygons. Occluders can be scaled and rotated by adjusting their [member variables](GML-Functions#bulbdynamicoccluderrenderer-constructor). There are two subtypes of occluder - "static" and "dynamic". Dynamic occluders can be added and removed to/from a renderer, and can be moved or otherwise transformed, every frame without any extra work. Static occluders are not as flexible but are much faster. You can read more about [how static occluders work](GML-Functions#bulbstaticoccluderrenderer-constructor) in the technical documentation.

&nbsp;

## How do I get a basic scene up and running?

The following is a basic setup guide using a renderer without [groups](GML-Functions#bulbrendererwithgroupsambientcolour-mode-smooth-maxgroups-constructor) and using [dynamic](GML-Functions#bulbdynamicoccluderrenderer-constructor) rather than [static](GML-Functions#bulbstaticoccluderrenderer-constructor) occluders.

&nbsp;

1. Create a [renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)

In the Create event of a controller instance, call [`BulbRenderer()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor). We'll choose 

&nbsp;

2. Call an update and draw method

&nbsp;

3. Call the `.Free()` method



&nbsp;

4. Add lights

Create a new object called `objLight`.

&nbsp;

5. Add an occluder

&nbsp;

&nbsp;



```GML
///Create Event for objController

renderer = new BulbRenderer(c_dkgray, BULB_MODE.HARD_BM_MAX, false);
```

```GML
///Draw Event for objController

renderer.Update(0, 0, room_width, room_height);
renderer.Draw(0, 0);
```

```GML
///Clean Up Event for objController

renderer.Free();
```

```GML
///Room Start Event for objLight

light = new BulbLight(objController.renderer, sprLight, 0, x, y);
```

```GML
///Room Start Event for objPlayer

//Create a new occluder that the player will use to block light
occluder = new BulbDynamicOccluder(objController.renderer);

//Move the occluder on top of the player
occluder.x = x;
occluder.y = y;

//Define a very simple occluder that fits the bounding box of the player's sprite
//Note that edge coordinates are relative to the occluder's x/y position
occluder.AddEdge(bbox_left  - x, bbox_top    - y);
occluder.AddEdge(bbox_right - x, bbox_top    - y);
occluder.AddEdge(bbox_right - x, bbox_bottom - y);
occluder.AddEdge(bbox_left  - x, bbox_bottom - y);
```

```GML
///Step Event for objPlayer

//Add movement code here
occluder.x = x;
occluder.y = y;
```