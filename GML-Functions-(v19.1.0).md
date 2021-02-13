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

|Name                       |Functionality                                                                     |
|---------------------------|----------------------------------------------------------------------------------|
|`.HARD_BM_ADD`             |Basic hard shadows with z-buffer stenciling, using the typical `bm_add` blend mode|
|`.HARD_BM_ADD_SELFLIGHTING`|As above, but allowing occluding objects get lit up but still cast shadows        |
|`.HARD_BM_MAX`             |As above, but using `bm_max` to reduce bloom                                      |
|`.HARD_BM_MAX_SELFLIGHTING`|As above, but using `bm_max` to reduce bloom                                      |
|`.SOFT_BM_ADD`             |Soft shadows using `bm_add`                                                       |

The created struct has the following methods (click to expand):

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

Updates the internal lighting/shadow surface for the renderer struct using the position and dimensions of the provided camera's viewport.

&nbsp;
</details>

<details><summary><code>.Draw(x, y, [width], [height])</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype|Purpose                                                                                                      |
|----------|--------|-------------------------------------------------------------------------------------------------------------|
|`x`       |real    |x-coordinate to draw at                                                                                      |
|`y`       |real    |y-coordinate to draw at                                                                                      |
|`[width]` |real    |Stretched width of the drawn lighting surface. Defaults to no stretching, using the surface's natural width  |
|`[height]`|real    |Stretched height of the drawn lighting surface. Defaults to no stretching, using the surface's natural height|

Draws the lighting/shadow surface at the given coordinates, and stretched if desired.

&nbsp;
</details>

<details><summary><code>.GetSurface()</code></summary>
&nbsp;

**Returns:** Surface, the lighting surface currently being used by this renderer

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

&nbsp;
</details>

<details><summary><code>.ClearStaticOccluders()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Removes all static occluders from this renderer. This will trigger a rebuilding of all static occluders the next time the renderer is updated.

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

### `BulbLight(renderer, sprite, image, x, y)` ***constructor***

**Constructor returns:** `BulbLight` struct

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |
|`sprite`  |[sprite index]()                                                           |Rendering mode to use, from the `BULB_MODE` enum (see below)                         |
|`image`   |real                                                                       |Whether to render lights with texture filtering on, smoothing out the resulting image|
|`x`       |real                                                                       |Whether to render lights with texture filtering on, smoothing out the resulting image|
|`y`       |real                                                                       |Whether to render lights with texture filtering on, smoothing out the resulting image|

When created, a `BulbLight` will be added to the given renderer. A light can be added (and removed) from multiple renderers as you see fit.

**Please note** that you must maintain a reference to a created `BulbLight` yourself. Bulb tracks lights using a **weak reference** such that when you discard the reference to the light, the light is also automatically removed from the renderer. This makes memory management a lot safer, but does require that you keep your own strong reference to keep a light alive.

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

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |

&nbsp;
</details>

&nbsp;

### `BulbStaticOccluder(renderer)` ***constructor***

**Constructor returns:** `BulbStaticOccluder` struct

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |

When created, a `BulbStaticOccluder` will be added to the given renderer. An occluder can be added (and removed) from multiple renderers as you see fit.

**Please note** that you must maintain a reference to a created `BulbStaticOccluder` yourself. Bulb tracks occluders using a **weak reference** such that when you discard the reference to the occluder, the occluder is also automatically removed from the renderer. This makes memory management a lot safer, but does require that you keep your own strong reference to keep an occluder alive.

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

Adds an occlusion edge (a shadow-casting line) to an occluder. Must be called in the scope of an occluder ([see `bulb_set_as_occluder()`](GML-Functions#bulb_set_as_occluder)).

&nbsp;
</details>

<details><summary><code>.AddToRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |

&nbsp;
</details>

&nbsp;

### `BulbDynamicOccluder(renderer)` ***constructor***

**Constructor returns:** `BulbDynamicOccluder` struct

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |

When created, a `BulbDynamicOccluder` will be added to the given renderer. An occluder can be added (and removed) from multiple renderers as you see fit.

**Please note** that you must maintain a reference to a created `BulbDynamicOccluder` yourself. Bulb tracks occluders using a **weak reference** such that when you discard the reference to the occluder, the occluder is also automatically removed from the renderer. This makes memory management a lot safer, but does require that you keep your own strong reference to keep an occluder alive.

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

Adds an occlusion edge (a shadow-casting line) to an occluder. Must be called in the scope of an occluder ([see `bulb_set_as_occluder()`](GML-Functions#bulb_set_as_occluder)).

&nbsp;
</details>

<details><summary><code>.ClearEdges()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

&nbsp;
</details>

<details><summary><code>.AddToRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |

&nbsp;
</details>

<details><summary><code>.RemoveFromRenderer(renderer)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |

&nbsp;
</details>


































### `bulb_set_as_light([penumbraSize])`

**Returns:** N/A (`undefined`)

|Name            |Datatype      |Purpose                                                                                |
|----------------|--------------|---------------------------------------------------------------------------------------|
|`[penumbraSize]`|real          |Penumbra size for the light. Defaults to `0`, no penumbra, creating a hard light source|

Must be called in all light emitters (i.e. children of `BULB_LIGHT_PARENT`) in their Create event.

Penumbra size should be smaller than the smallest occluding instance. Penumbras will only be drawn in the [`BULB_MODE.SOFT_BM_ADD`](GML-Functions#bulb_renderercamera-ambientcolour-selflighting-mode-constructor) mode, otherwise shadows will always be hard.

&nbsp;

### `bulb_set_as_occluder()`

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Must be called in all light occluders in their Create event. Please remember that all occluders must be a child object of either `BULB_STATIC_OCCLUDER_PARENT` or `BULB_DYNAMIC_OCCLUDER_PARENT` to be appropriately handled by Bulb.

&nbsp;

### `bulb_occluder_add_edge(x1, y1, x2, y2)`

**Returns:** N/A (`undefined`)

|Name|Datatype      |Purpose                                      |
|----|--------------|---------------------------------------------|
|`x1`|real          |x-coordinate of the first vertex of the edge |
|`y1`|real          |y-coordinate of the first vertex of the edge |
|`x2`|real          |x-coordinate of the second vertex of the edge|
|`y2`|real          |y-coordinate of the second vertex of the edge|

Adds an occlusion edge (a shadow-casting line) to an occluder. Must be called in the scope of an occluder ([see `bulb_set_as_occluder()`](GML-Functions#bulb_set_as_occluder)).