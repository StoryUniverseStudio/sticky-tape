# Sticky tape: notes for AI agents

Clear tape and masking tape for Blender and Cycles. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Sticky tape.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Clear tape', 'Masking tape']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Clear tape**, **Masking tape**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `wear`.

## Change it

The script is `sticky-tape/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
