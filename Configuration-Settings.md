# Description
The configuration settings are provided through a [`config.json`](https://github.com/linguini1/conway/blob/main/config.json) file. The values currently must be changed by directly editing this file.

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