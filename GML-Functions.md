### `BulbRenderer(ambientColour, mode, smooth)` ***constructor***

**Constructor returns:** `BulbRenderer` struct

|Name           |Datatype|Purpose                                                                              |
|---------------|--------|-------------------------------------------------------------------------------------|
|`ambientColour`|integer |Colour to use for fully shadowed (unlit) areas                                       |
|`mode`         |integer |Rendering mode to use, from the `BULB_MODE` enum (see below)                         |
|`smooth`       |boolean |Whether to render lights with texture filtering on, smoothing out the resulting image|

A renderer struct will allocate three vertex buffers and a surface for its use.

**Remember to call the `.Free()` method when discarding a renderer struct otherwise you will create a memory leak.**

**You must free and recreate your renderer when changing rooms.**

The `BULB_MODE` enum contains the following elements:

|Name                       |Functionality                                                                       |
|---------------------------|------------------------------------------------------------------------------------|
|`.HARD_BM_ADD`             |Basic hard shadows with z-buffer stenciling, using the typical `bm_add` blend mode  |
|`.HARD_BM_ADD_SELFLIGHTING`|As above, but allowing occluding objects to be internally lit but still cast shadows|
|`.HARD_BM_MAX`             |As above, but using `bm_max` to reduce bloom                                        |
|`.HARD_BM_MAX_SELFLIGHTING`|As above, but using `bm_max` to reduce bloom                                        |
|`.SOFT_BM_ADD`             |Soft shadows using `bm_add`                                                         |

The created struct has the following public member variables:

|Variable       |Datatype|Purpose                                                                                                                                                                   |
|---------------|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`ambientColor` |integer |Colour to use for fully shadowed (unlit) areas                                                                                                                            |
|`mode`         |integer |Rendering mode to use, from the `BULB_MODE` enum (see below)                                                                                                              |
|`smooth`       |boolean |Whether to render lights with texture filtering on, smoothing out the resulting image                                                                                     |
|`surfaceWidth` |real    |Width of the output surface. If set to a negative number, this value will automatically be replaced with the size of the rendering area when the renderer is next updated |
|`surfaceHeight`|real    |Height of the output surface. If set to a negative number, this value will automatically be replaced with the size of the rendering area when the renderer is next updated|

The created struct has the following methods (click to expand):

<details><summary><code>.SetAmbientColor(color)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name |Datatype|Purpose                                       |
|-----|--------|----------------------------------------------|
|color|integer |Colour to use for fully shadowed (unlit) areas|

Sets the ambient light colour.

&nbsp;
</details>

<details><summary><code>.GetAmbientColor()</code></summary>
&nbsp;

**Returns:** Integer, the ambient light colour

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

&nbsp;
</details>

<details><summary><code>.Update(viewLeft, viewTop, viewWidth, viewHeight)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype|Purpose                                                  |
|----------|--------|---------------------------------------------------------|
|viewLeft  |real    |x-coordinate of the top-left corner of the rendering area|
|viewTop   |real    |y-coordinate of the top-left corner of the rendering area|
|viewWidth |real    |Width of the rendering area                              |
|viewHeight|real    |Height of the rendering area                             |

Updates the internal lighting/shadow surface for the renderer struct.

&nbsp;
</details>

<details><summary><code>.UpdateFromCamera(camera)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|camera|[camera index](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/cameras%20and%20display/cameras/index.html)|Camera to use to define the light rendering area|

Updates the internal lighting/shadow surface for the renderer struct using the position and dimensions of the provided camera's viewport. Intended to be used alongside `.DrawOnCamera()`.

&nbsp;
</details>

<details><summary><code>.Draw(x, y, [width], [height], [alpha])</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype|Purpose                                                                                                      |
|----------|--------|-------------------------------------------------------------------------------------------------------------|
|`x`       |real    |x-coordinate to draw at                                                                                      |
|`y`       |real    |y-coordinate to draw at                                                                                      |
|`[width]` |real    |Stretched width of the drawn lighting surface. Defaults to no stretching, using the surface's natural width  |
|`[height]`|real    |Stretched height of the drawn lighting surface. Defaults to no stretching, using the surface's natural height|
|`[alpha]` |real    |Alpha blend value to use, with `0.0` being completely invisible. Defaults to `1.0`                           |

Draws the lighting/shadow surface at the given coordinates, and stretched if desired.

&nbsp;
</details>

</details>

<details><summary><code>.DrawOnCamera(camera, [alpha])</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name     |Datatype|Purpose                                                                           |
|---------|--------|----------------------------------------------------------------------------------|
|camera   |[camera index](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/cameras%20and%20display/cameras/index.html)|Camera to use as coordinates to draw the light surface|
|`[alpha]`|real    |Alpha blend value to use, with `0.0` being completely invisible. Defaults to `1.0`|

Draws the lighting/shadow surface on the given camera. Intended to be used alongside `.UpdateFromCamera()`.

&nbsp;
</details>

<details><summary><code>.GetSurface()</code></summary>
&nbsp;

**Returns:** Surface, the lighting surface currently being used by this renderer

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

This function may return `undefined` if no surface exists for the renderer.

&nbsp;
</details>

<details><summary><code>.RefreshStaticOccluders()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Refreshes this renderer's [static occluders](GML-Functions#bulbstaticoccluderrenderer-constructor), causing the renderer's output to reflect any changes made to its static occluders.

&nbsp;
</details>

<details><summary><code>.Free()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Frees memory associated with the renderer struct (vertex buffers and a surface).

&nbsp;
</details>

&nbsp;

&nbsp;

### `BulbRendererWithGroups(ambientColour, mode, smooth, maxGroups)` ***constructor***

**Constructor returns:** `BulbRendererWithGroups` struct

|Name           |Datatype|Purpose                                                                              |
|---------------|--------|-------------------------------------------------------------------------------------|
|`ambientColour`|integer |Colour to use for fully shadowed (unlit) areas                                       |
|`mode`         |integer |Rendering mode to use, from the `BULB_MODE` enum (see below)                         |
|`smooth`       |boolean |Whether to render lights with texture filtering on, smoothing out the resulting image|
|`maxGroups`    |integer |The maximum number of groups to consider, between 1 and 64 (inclusive)               |

This function constructs a renderer very similar to [above](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor), and its available methods and variables are the same and behave in the same way.

However, `BulbRendererWithGroups()` controls rendering using groups of occluders instead of treating all lights as being blocked by all occluders. What group each light and occluder is in is controlled by setting their `bitmask` member variable (see below).

**Please note** that there is a moderate performance penalty for rendering using groups. While the maximum possible number of groups is 64, try to use as few groups as possible. If you don't need groups at all or need the best possible performance, please use [`BulbRenderer()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor) instead.

Lights and occluders can be in multiple groups at the same time. By default, all lights render occluders from all groups. Additionally, by default, occluders are added in all groups. Please edit `BULB_DEFAULT_LIGHT_BITMASK`, `BULB_DEFAULT_STATIC_BITMASK`, and `BULB_DEFAULT_DYNAMIC_BITMASK` to adjust default group behaviour (found in `__BulbConfig()`).

**Please note** that Bulb will **not** throw an error if a light or occluder is in a group whose index exceeds the maximum number of groups (`maxGroups`), and there is a hard global limit of 64 groups beyond that. Be careful with your group assignments!

&nbsp;

&nbsp;

### `BulbLight(renderer, sprite, image, x, y)` ***constructor***

**Constructor returns:** `BulbLight` struct

|Name      |Datatype                                                                   |Purpose                                                                       |
|----------|---------------------------------------------------------------------------|------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to add this occluder to                                              |
|`sprite`  |sprite index                                                               |Sprite to draw for the light                                                  |
|`image`   |real                                                                       |Image index of the given sprite to draw. Negative values are **not** supported|
|`x`       |real                                                                       |x-position of the light                                                       |
|`y`       |real                                                                       |y-position of the light                                                       |

When created, a `BulbLight` will be added to the given renderer. A light can be added (and removed) from multiple renderers as you see fit.

**Please note** that you must maintain a reference to a created `BulbLight` yourself. Bulb tracks lights using a **weak reference** such that when you discard the reference to the light, the light is also automatically removed from the renderer. This makes memory management a lot safer, but does require that you keep your own strong reference to keep a light alive.

The created struct has the following public member variables:

|Variable      |Datatype      |Purpose                                                                                                                                                     |
|--------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`sprite`      |sprite index  |Sprite to draw for the light                                                                                                                                |
|`image`       |real          |Image index of the given sprite to draw. Negative values are **not** supported                                                                              |
|`x`           |real          |x-position of the light                                                                                                                                     |
|`y`           |real          |y-position of the light                                                                                                                                     |
|`xscale`      |real          |Horizontal scaling of the light                                                                                                                             |
|`yscale`      |real          |Vertical scaling of the light                                                                                                                               |
|`angle`       |real          |Rotation of the light                                                                                                                                       |
|`blend`       |integer       |Blend colour to use for the light                                                                                                                           |
|`alpha`       |real          |Transparency value for the light, from `0.0` (invisible) to `1.0` (fully visible)                                                                           |
|`visible`     |boolean       |Whether to draw the light at all                                                                                                                            |
|`castShadows` |boolean       |Whether the light casts shadow. Not casting shadows is much faster!                                                                                         |
|`penumbraSize`|real          |Size of the penumbra when in using the `BULB_MODE.SOFT_BM_ADD` rendering mode                                                                               |
|`bitmask`     |64-bit integer|Which groups of occluders to render for this light. [BulbMakeBitmask()](GML-Functions#bulbmakebitmaskgroup1-group2-group3-) can be used to generate bitmasks|

The created struct has the following methods (click to expand):

<details><summary><code>.AddToRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                      |
|----------|---------------------------------------------------------------------------|-----------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to add this light to|

&nbsp;
</details>

<details><summary><code>.RemoveFromRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                            |
|----------|---------------------------------------------------------------------------|-----------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to removed this light from|

&nbsp;
</details>

<details><summary><code>.RemoveFromRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                            |
|----------|---------------------------------------------------------------------------|-----------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to removed this light from|

&nbsp;
</details>

<details><summary><code>.Destroy()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Instantly destroys the light and prevents it from being drawn.

&nbsp;
</details>

&nbsp;

&nbsp;

### `BulbDynamicOccluder(renderer)` ***constructor***

**Constructor returns:** `BulbDynamicOccluder` struct

|Name      |Datatype                                                                   |Purpose                         |
|----------|---------------------------------------------------------------------------|--------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to add this occluder to|

When created, a `BulbDynamicOccluder` will be added to the given renderer. An occluder can be added (and removed) from multiple renderers as you see fit.

When dynamic occluders are drawn is controlled, in part, by `BULB_DYNAMIC_OCCLUDER_RANGE` found in `__BulbConfig()`. If you have large dynamic occluders and you're experiencing pop-in, increase this value.

**Please note** that you must maintain a reference to a created `BulbDynamicOccluder` yourself. Bulb tracks occluders using a **weak reference** such that when you discard the reference to the occluder, the occluder is also automatically removed from the renderer. This makes memory management a lot safer, but does require that you keep your own strong reference to keep an occluder alive.

The created struct has the following public member variables:

|Variable     |Datatype      |Purpose                                                                                                                                           |
|-------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
|`visible`    |boolean       |Whether to draw the occluder at all                                                                                                               |
|`x`          |real          |x-position of the occluder                                                                                                                        |
|`y`          |real          |x-position of the occluder                                                                                                                        |
|`xscale`     |real          |Horizontal scaling of the occluder's edges, relative to its position                                                                              |
|`yscale`     |real          |Vertical scaling of the occluder's edges, relative to its position                                                                                |
|`angle`      |real          |Rotation of the occluder's edges, relative to its position                                                                                        |
|`vertexArray`|array         |Array of edges, arranged as sequential sets of 4 coordinates (`x1, y1, x2, y2`)                                                                   |
|`bitmask`    |64-bit integer|Which groups to include this occluder in. [BulbMakeBitmask()](GML-Functions#bulbmakebitmaskgroup1-group2-group3-) can be used to generate bitmasks|

The created struct has the following methods (click to expand):

<details><summary><code>.AddEdge(x1, y1, x2, y2)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype      |Purpose                                      |
|----|--------------|---------------------------------------------|
|`x1`|real          |x-coordinate of the first vertex of the edge |
|`y1`|real          |y-coordinate of the first vertex of the edge |
|`x2`|real          |x-coordinate of the second vertex of the edge|
|`y2`|real          |y-coordinate of the second vertex of the edge|

Adds an occlusion edge (a shadow-casting line) to the occluder. For use with [self-lighting](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor), edges should be defined in a **clockwise** order.

&nbsp;
</details>

<details><summary><code>.ClearEdges()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Removes all edges from the occluder and prepares it for redefinition.

&nbsp;
</details>

<details><summary><code>.AddToRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                         |
|----------|---------------------------------------------------------------------------|--------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to add this occluder to|

&nbsp;
</details>

<details><summary><code>.RemoveFromRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                              |
|----------|---------------------------------------------------------------------------|-------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to remove this occluder from|

Manually removing an occluder from a renderer is a relatively slow process and should be avoided where possible.

&nbsp;
</details>

<details><summary><code>.Destroy()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Instantly destroys the occluder and prevents it from casting shadows.

&nbsp;
</details>

&nbsp;

&nbsp;

### `BulbStaticOccluder(renderer)` ***constructor***

**Constructor returns:** `BulbStaticOccluder` struct

|Name      |Datatype                                                                   |Purpose                         |
|----------|---------------------------------------------------------------------------|--------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to add this occluder to|

When created, a `BulbStaticOccluder` will be added to the given renderer. An occluder can be added (and removed) from multiple renderers as you see fit.

Static occluders differ from [dynamic occluders]() insofar that their edges, position, rotation, scaling, and group are only updated when either:

1. The renderer performs its very first update
2. [`.RefreshStaticOccluders()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor) is called for the renderer.

Static occluders are therefore much more performant than dynamic occluders, but are better suited to use for unmoving objects such as walls and obstacles.

**Please note** that you must maintain a reference to a created `BulbStaticOccluder` yourself. Bulb tracks occluders using a **weak reference** such that when you discard the reference to the occluder, the occluder is also automatically removed from the renderer. This makes memory management a lot safer, but does require that you keep your own strong reference to keep an occluder alive.

The created struct has the following public member variables:

|Variable     |Datatype      |Purpose                                                                                                                                                                                                                                                                                                                                              |
|-------------|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`x`          |real          |x-position of the occluder                                                                                                                                                                                                                                                                                                                           |
|`y`          |real          |x-position of the occluder                                                                                                                                                                                                                                                                                                                           |
|`xscale`     |real          |Horizontal scaling of the occluder's edges, relative to its position                                                                                                                                                                                                                                                                                 |
|`yscale`     |real          |Vertical scaling of the occluder's edges, relative to its position                                                                                                                                                                                                                                                                                   |
|`angle`      |real          |Rotation of the occluder's edges, relative to its position                                                                                                                                                                                                                                                                                           |
|`vertexArray`|array         |Array of edges, arranged as sequential sets of 4 coordinates (`x1, y1, x2, y2`)                                                                                                                                                                                                                                                                      |
|`bitmask`    |64-bit integer|Which groups to include this occluder in. [BulbMakeBitmask()](GML-Functions#bulbmakebitmaskgroup1-group2-group3-) can be used to generate bitmasks. **N.B.** If you'd like to change what group a static occluder is in, you must call [`.RefreshStaticOccluders()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor) on the renderer|

The created struct has the following methods (click to expand):

<details><summary><code>.AddEdge(x1, y1, x2, y2)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype      |Purpose                                      |
|----|--------------|---------------------------------------------|
|`x1`|real          |x-coordinate of the first vertex of the edge |
|`y1`|real          |y-coordinate of the first vertex of the edge |
|`x2`|real          |x-coordinate of the second vertex of the edge|
|`y2`|real          |y-coordinate of the second vertex of the edge|

Adds an occlusion edge (a shadow-casting line) to the occluder. For use with [self-lighting](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor), edges should be defined in a **clockwise** order.

&nbsp;
</details>

<details><summary><code>.ClearEdges()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Removes all edges from the occluder and prepares it for redefinition.

&nbsp;
</details>

<details><summary><code>.AddToRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                         |
|----------|---------------------------------------------------------------------------|--------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to add this occluder to|

**Please note** that adding a static occluder will not affect a renderer's output until [`.RefreshStaticOccluders()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor) is called for that renderer.

&nbsp;
</details>

<details><summary><code>.RemoveFromRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                              |
|----------|---------------------------------------------------------------------------|-------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Renderer to remove this occluder from|

Manually removing an occluder from a renderer is a relatively slow process and should be avoided where possible.

**Please note** that removing a static occluder will not affect a renderer's output until [`.RefreshStaticOccluders()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor) is called for that renderer.

&nbsp;
</details>

<details><summary><code>.Destroy()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Destroys the occluder. The occluder will be removed from a renderer the next time you call [`.RefreshStaticOccluders()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor) for that renderer.

&nbsp;
</details>

&nbsp;

&nbsp;

### `BulbMakeBitmask([group1], [group2], [group3], ...)`

**Returns:** 64-bit integer, the bitmask for the given series of boolean flags

|Name      |Datatype|Purpose                                  |
|----------|--------|-----------------------------------------|
|`[group1]`|boolean |Whether to include group 1 in the bitmask|
|`[group2]`|boolean |Whether to include group 2 in the bitmask|
|`[group3]`|boolean |Whether to include group 3 in the bitmask|
|`...`     |boolean |*etc.*                                   |

**Please note** that you may only have up to 64 groups when rendering via [`BulbRendererWithGroups()`](GML-Functions#bulbrendererwithgroupsambientcolour-mode-smooth-maxgroups-constructor) (and [`BulbRenderer()`](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor) doesn't support groups at all).