### `BulbRenderer(ambientColour, mode, smooth)` ***constructor***

**Constructor returns:** `BulbRenderer` struct

|Name           |Datatype|Purpose                                                                              |
|---------------|--------|-------------------------------------------------------------------------------------|
|`ambientColour`|integer |Colour to use for fully shadowed (unlit) areas                                       |
|`mode`         |integer |Rendering mode to use, from the `BULB_MODE` enum (see below)                         |
|`smooth`       |boolean |Whether to render lights with texture filtering on, smoothing out the resulting image|

A renderer struct will allocate two vertex buffers and a surface for its use.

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

<details><summary><code>.UpdateFromCamera(camera)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Updates the internal lighting/shadow surface for the renderer struct.

&nbsp;
</details>

<details><summary><code>.Update(viewLeft, viewTop, viewWidth, viewHeight)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Updates the internal lighting/shadow surface for the renderer struct.

&nbsp;
</details>

<details><summary><code>.Draw(x, y)</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose                           |
|----|--------|----------------------------------|
|`x` |real    |Worldspace x-coordinate to draw at|
|`y` |real    |Worldspace y-coordinate to draw at|

Draws the lighting/shadow surface at the given coordinates.

&nbsp;
</details>

<details><summary><code>.GetSurface()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Draws the lighting/shadow surface to the camera's coordinates (in worldspace).

&nbsp;
</details>

<details><summary><code>.ClearStaticOccluders()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Frees memory associated with the renderer struct (static + dynamic occluder vertex buffer, lighting/shadow surface).

&nbsp;
</details>

<details><summary><code>.Free()</code></summary>
&nbsp;

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Frees memory associated with the renderer struct (static + dynamic occluder vertex buffer, lighting/shadow surface).

&nbsp;
</details>

&nbsp;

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