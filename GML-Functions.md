### `bulb_renderer(camera, ambientColour, selfLighting, mode)` **constructor**

**Returns:** `bulb_renderer` struct

|Name           |Datatype      |Purpose               |
|---------------|--------------|----------------------|
|`camera`       |[camera index](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/cameras%20and%20display/cameras/index.html)|Camera perspective to use for light rendering|
|`ambientColour`|integer       |Background "black" colour                                                                  |
|`selfLighting` |boolean       |Whether to use self-lighting. This lets occluding objects get lit up but still cast shadows|
|`mode`         |integer       |Rendering mode to use, from the `BULB_MODE` enum (see below)                               |

A `bulb_renderer` struct has the following methods:

- `update()`
- `draw()`
- `draw_at(x, y)`
- `free()`

&nbsp;

### `bulb_set_as_light([penumbraSize])`

**Returns:** N/A (`undefined`)

|Name            |Datatype      |Purpose                                                                                                 |
|----------------|--------------|--------------------------------------------------------------------------------------------------------|
|`[penumbraSize]`|real          |Penumbra size for the light. Defaults to `0`, no penumbra, creating a hard light source with no penumbra|

Penumbra size should be smaller than the smallest occluding instance. Penumbras will only be drawn in the [`BULB_MODE.SOFT_BM_ADD`]() mode, otherwise shadows will always be hard.

&nbsp;

### `bulb_set_as_occluder()`

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Sets the current instance as an occluder. Please remember that 

&nbsp;

### `bulb_occluder_add_edge(x1, y1, x2, y2)`

**Returns:** N/A (`undefined`)

|Name|Datatype      |Purpose                                      |
|----|--------------|---------------------------------------------|
|`x1`|real          |x-coordinate of the first vertex of the edge|
|`y1`|real          |y-coordinate of the first vertex of the edge|
|`x2`|real          |x-coordinate of the second vertex of the edge|
|`y2`|real          |y-coordinate of the second vertex of the edge|