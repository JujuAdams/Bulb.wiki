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

### `BulbLight(renderer, sprite, image, x, y)` ***constructor***

**Constructor returns:** `BulbLight` struct

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |
|`sprite`  |[sprite index]()                                                           |Rendering mode to use, from the `BULB_MODE` enum (see below)                         |
|`image`   |real                                                                       |Whether to render lights with texture filtering on, smoothing out the resulting image|
|`x`       |real                                                                       |Whether to render lights with texture filtering on, smoothing out the resulting image|
|`y`       |real                                                                       |Whether to render lights with texture filtering on, smoothing out the resulting image|

The created struct has the following methods (click to expand):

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

&nbsp;

### `BulbStaticOccluder(renderer)` ***constructor***

**Constructor returns:** `BulbStaticOccluder` struct

|Name      |Datatype                                                                   |Purpose                                                                              |
|----------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
|`renderer`|[renderer](GML-Functions#bulbrendererambientcolour-mode-smooth-constructor)|Colour to use for fully shadowed (unlit) areas                                       |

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