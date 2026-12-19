# tinycad

Small, simple CAD projects, one folder per project.

Each folder holds a SolidCraft design saved as plain JSON (`<name>.json`). That file is the only source tracked. STL, STEP, 3MF, renders, `.sc` saves and `.bak` files are ignored, since they rebuild from the JSON:

```nu
solidcraft-cli run --in wheel_chock/wheel_chock.json --out wheel_chock/wheel_chock.stl --out wheel_chock/wheel_chock.step --out wheel_chock/wheel_chock.3mf
```

Save designs as `.json`, not `.sc`. A `.sc` file is a zip with cached meshes, so it diffs as binary.

## Projects

- `wheel_chock/`: 3D-printed chock for a 606 mm OD tire (225/50R15), 175 mm wide, with a TPU heel pad (4 mm below the base) held by 4 M3x16 socket head screws in heat-set inserts.
