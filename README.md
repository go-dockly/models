# models

Models for [commandos](https://github.com/go-dockly/commandos) and [sandtable](https://github.com/go-dockly/sandtable). In metres, y up, facing +z.

## train/

They couple in any order, either way round. How the parts are named is at the top of commandos' [`rail/vehicle.odin`](https://github.com/go-dockly/commandos/blob/main/rail/vehicle.odin).

| | Length over buffers | Triangles | |
|---|---|---|---|
| `locomotive.glb` | 15.2 m | 103,000 | wheels and rods turn |
| `freight_wagon_open.glb` | 7.7 m | 23,000 | |
| `freight_wagon_open_torn.glb` | 7.7 m | 21,000 | the same, damaged |
| `freight_wagon_covered.glb` | 11.6 m | 47,000 | four sliding doors, clip `doors` |

## Credits

`train/freight_wagon_covered.glb` is based on ["Train Car_56_MB"](https://sketchfab.com/3d-models/train-car-56-mb-dde60505016d4c27bf6225de5d402a18) by [Mehdi Shahsavan](https://sketchfab.com/ahmagh2e), licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). Changed: one wagon of the two, resized, set to standard gauge, other hooks and chains, fewer triangles, one smaller texture, wheels and doors as parts of their own. The licence asks for this credit wherever the model is used, the game included.
