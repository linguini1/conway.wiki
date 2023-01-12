# add_vector
Returns the result of adding two points.

**Parameters**
- `point1` (`Coordinates`): The coordinates of the first point
- `point2` (`Coordinates`): The coordinates of the second point

**Returns:** The sum of the two points as `Coordinates`.

# export_seed
Exports the passed seed in JSON format.

**Parameters**
- `seed` (`list[Coordinates]`): The seed to be exported.

**Returns:** `None`

# previous_seed
Returns the previously used seed from the storage file.

**Returns:** The previous seed - `list[Coordinates]`

# map_center
Returns the approximate center of the map from its dimensions as x, y coordinates.

**Parameters**
- `dimensions` (`tuple[int, int]`): The x, y dimensions of the simulation space/grid.

**Returns:** The map's approximate center as `Coordinates`

# percentage_of_map
Returns the number of cells required to cover the passed percentage of the map dimensions.

**Parameters**
- `percentage` (`float`): The percentage (out of 100) of the map to be covered.
- `dimensions` (`tuple[int, int]`): The x, y dimensions of the simulation space/grid.

**Returns:** The number of cells required to cover the specified percentage of the map as an `int`