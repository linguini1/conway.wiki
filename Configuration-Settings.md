# Description
The configuration settings are provided through a [`config.json`](https://github.com/linguini1/conway/blob/main/config.json) file. The values currently must be changed by directly editing the config file. Users may provide a path to their own config file of the same format when creating a `Config` object.

# Parameters
- `epochs` (int): The number of generations or epochs that a simulation will run for.
- `dimensions` (object) : Contains the dimensions of the simulation grid
  - `rows` (int): The number of rows (height in the Y axis) that the simulation will have.
  - `columns` (int): The number of columns (width in the X axis) that the simulation will have.
- `animation` (object): Contains parameters specific to the animations/visual exports of the simulation.
  - `colours` (object): Contains the colour palette to be used in the visual exports.
    - `dead` (hex colour string): The colour that will be used to represent dead cells in the visual export.
    - `alive` (hex colour string): The colour that will be used to represent dead cells in the visual export.
  - `frame_duration` (int): The duration that each frame of the GIF visual export will have. This only applies to GIF exports.
  - `scale` (int): The scale that the visual export will be scaled up to (rows and columns are multiplied by this to give the resulting export a higher resolution with more pixels).

# Implementation
The configuration settings can be loaded as a `Config` object to pass parameters to the rest of the program.

## Config Object
The `Config` object is a Python dataclass containing configuration settings for the simulation.

### Properties
- `dimensions` (tuple[int, int]): Contains the number of rows and columns for the simulation space/grid.
- `epochs` (int): The number of epochs/generations that the simulation will run for
- `animation` (`Animation` object): The dataclass containing animation parameters

### Methods

`from_json_file`
Returns config file data as a `Config` object.

**Parameters**
- `filepath` (str): A file path to the config file.

## Animation Object
The `Animation` object is a Python dataclass containing configuration settings for the visual exports of the simulation.

### Properties
- `frame_duration` (int): The duration of each frame in the GIF export produced.
- `scale` (int): The amount that the simulation dimensions will be multiplied by to give the visual export a higher resolution.
- `colours` (tuple[str, str]): A tuple of the two hex colour strings that will be used to colour the alive and dead cells.