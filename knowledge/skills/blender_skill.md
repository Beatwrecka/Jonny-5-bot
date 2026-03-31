# Blender 3D Creator Skill (Jonny's Lab Edition)

This skill allows Hermes to interact with Blender via its Python API (`bpy`) and Command Line Interface.

## Usage Guide

To use Blender, you must generate a Python script and execute it using the `--python` flag.

### Command Pattern
```bash
/Applications/Blender.app/Contents/MacOS/blender --background --python gen_model.py
```

### Core Python Template (`bpy`)
```python
import bpy

# Clear default objects
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()

# Create a sample object
bpy.ops.mesh.primitive_cube_add(size=2, location=(0, 0, 0))

# Save the blend file
bpy.ops.wm.save_as_mainfile(filepath="output.blend")
```

### Organizing Assets for Jonny's Lab
You can ask the agent to:
- "Check the `/Assets` folder and import all `.obj` files into a new Blender scene."
- "Create a 3D mock-up of a website layout using cubes and planes for my next project."
- "Render a simple scene to a `.png` file."

---

## Configuration
> [!IMPORTANT]
> Ensure Blender is installed and the path in the command pattern above is correct for your system.
