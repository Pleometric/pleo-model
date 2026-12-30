# Pleo

Pleo is a rigged, animated 3D penguin with 18 hats and one very good pompadour.

<img src="docs/pleo.png" width="360" alt="Pleo, a purple penguin with heart eyes and a black pompadour, mid-dance">

## Files

| Path | What it is |
|---|---|
| `glb/pleo.glb` | Pleo with the pompadour |
| `glb/pleo-no-hat.glb` | Pleo with no hat |
| `glb/pleo-<hat>.glb` | Pleo wearing one hat, one file per hat |
| `pleo.blend` | Editable Blender source with every hat, the rig and the animations |
| `textures/` | Texture source files |

Each GLB is self-contained: model, rig, blend shapes, textures and animations.

## Hats

![All 19 styles](docs/hats.png)

In `pleo.blend`, select `Pleo_Rig`, open **Object Properties > Custom Properties** and change **Hat** from 0 (none) to 19. The numbers match the picture above.

## Animations

30 fps, included in every GLB:

- `Hat Dance` (loops)
- `Idle`
- `Walk`
- `Jump`

## Blend shapes

On `Pleo_Body`:

- `Blink` closes the eyes
- `Crest_Tuck` tucks the head feathers under a hat. In the `.blend` it follows the Hat setting.

## Notes

- `pleo.blend` was saved with Blender 5.3. Older versions may not open it correctly.
- In the GLBs, the hair and belly materials are baked to textures. The `.blend` keeps the editable versions.

## License

Pleo © 2026 [Pleometric](https://github.com/Pleometric), licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

You can share and adapt Pleo for **non-commercial** purposes if you give credit, link to the license and say if you made changes. For example:

> "Pleo" by Pleometric (https://github.com/Pleometric/pleo-model), CC BY-NC 4.0

For commercial use, please ask first by opening an issue.
