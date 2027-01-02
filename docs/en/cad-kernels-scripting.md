# CAD kernels & scripting

[← Back to README](../../README.md)

Geometric kernels and Python/scriptable modeling layers used under FreeCAD, CadQuery, and many CAE preprocessors.

## Open CASCADE Technology (OCCT)
Open-source B-Rep kernel: solids/surfaces, booleans, fillets, STEP/IGES/BREP exchange, visualization. Powers FreeCAD, CadQuery, build123d, and PrePoMax CAD import.

- https://dev.opencascade.org/
- https://occt3d.com/
- https://github.com/Open-Cascade-SAS/OCCT ![](https://shvyac.github.io/b/Open-Cascade-SAS/OCCT.svg)

## CadQuery
Python parametric CAD on OCCT — fluent API, STEP/STL/AMF/3MF export, CQGI for headless scripts.

- https://cadquery.readthedocs.io/
- https://github.com/CadQuery/cadquery ![](https://shvyac.github.io/b/CadQuery/cadquery.svg)

## build123d
Python BREP modeling on OCCT with context-manager (`with`) API; often described as a CadQuery evolution.

- https://build123d.readthedocs.io/
- https://github.com/build123d/build123d ![](https://shvyac.github.io/b/build123d/build123d.svg)

## pythonocc / OCP
Python bindings to OCCT (OCP is what CadQuery/build123d use).

- https://github.com/tpaviot/pythonocc-core ![](https://shvyac.github.io/b/tpaviot/pythonocc-core.svg)
- https://github.com/CadQuery/OCP ![](https://shvyac.github.io/b/CadQuery/OCP.svg)

## Manifold
Robust triangle-mesh geometry library with fast, guaranteed-manifold booleans — the Manifold backend in OpenSCAD and the Manifold boolean solver in Blender. C++ / Python / JS (WASM) bindings.

- https://manifoldcad.org/
- https://github.com/elalish/manifold ![](https://shvyac.github.io/b/elalish/manifold.svg)

## Truck
Rust B-Rep CAD kernel by RICOS (Japan) — modular crates for NURBS geometry, topology, meshing, and WebGPU rendering.

- https://github.com/ricosjp/truck ![](https://shvyac.github.io/b/ricosjp/truck.svg)

## Arc
Text language for mechanical parts (Rust, Apache-2.0, early stage) — one file holds the shape, fits and rules; the compiler checks it and writes drawings (PDF/DXF/DWG), STEP, STL and a parts list. CLI and MCP server.

- https://github.com/Archee-Studio/arc ![](https://shvyac.github.io/b/Archee-Studio/arc.svg)

## Gear design (FreeCAD Gears / py_gearworks / cq_gears)
Parametric gear generators: a FreeCAD workbench for involute, cycloid, bevel, worm and timing gears (FreeCAD Gears), accurate gears and gear pairs on build123d (py_gearworks), and spur / helical / bevel gears, racks and planetary gearsets on CadQuery (cq_gears; no updates since December 2024).

- https://github.com/looooo/freecad.gears ![](https://shvyac.github.io/b/looooo/freecad.gears.svg)
- https://github.com/GarryBGoode/py_gearworks ![](https://shvyac.github.io/b/GarryBGoode/py_gearworks.svg)
- https://github.com/meadiode/cq_gears ![](https://shvyac.github.io/b/meadiode/cq_gears.svg)
