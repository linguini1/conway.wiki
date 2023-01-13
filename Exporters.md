# Exporter Protocol
Represents the basic interface of all exporters, which will include an export method.

## Export Method
### Parameters
- `filepath` (str): The desired filepath of where the image should be exported.
- `colours` (tuple[str, str]): The colour palette to be used for the export. The One Bit Monitor Glow palette is used by default if no palette is provided.
**Returns:** None.

# ImageExporter
Exports the simulation in an image format.

## Properties
- `grid` (`Grid` object): The simulation grid/space to be exported.
- `scale` (int): The scalar that the grid dimensions will be multiplied by to create a higher-resolution image.
- `step_size` (int): How many generations should pass before exporting the next generation snapshot as an image.
- `extension` (str): Must be set after object is initialized. Sets the image export filetype. Only PNG and JPG are supported. PNG is the default format.

## Export behaviour
The object will iterate through all generations of the grid and export a generation every multiple of the `step_size`.
E.g. if `step_size` is 5, every fifth generation will result in an image export.

# GIFExporter
Exports the simulation in a GIF format.

## Properties
- `grid` (`Grid` object): The simulation grid/space to be exported.
- `scale` (int): The scalar that the grid dimensions will be multiplied by to create a higher-resolution export.
- `frame_duration` (int): How long each frame of the GIF animation will be displayed for.

## Export behaviour
The export method will iterate through all generations of the simulation and save each generation as an image frame. Once this is complete, all the frames will be stitched together to create one large GIF animation of the entire simulation.