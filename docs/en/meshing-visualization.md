# Meshing & visualization

[← Back to README](../../README.md)

Geometry meshing for FEA/CFD and post-processing of results.

## Gmsh
Open-source 3D FE mesh generator with built-in CAD (OCCT optional) and post-processor; scriptable `.geo` workflows and STEP import.

- https://gmsh.info/
- https://gitlab.onelab.info/gmsh/gmsh

## Netgen / NGSolve
Automatic tetrahedral meshing (also used inside PrePoMax) and NGSolve FEM platform.

- https://ngsolve.org/
- https://github.com/NGSolve/netgen ![](https://shvyac.github.io/b/NGSolve/netgen.svg)

## SALOME
Open-source pre/post platform: CAD, meshing (incl. hex), and integration with Code_Aster / other solvers.

- https://www.salome-platform.org/

## ParaView
De-facto open-source scientific visualization for VTK/OpenFOAM/FEA results; Python scripting and large-data pipelines. Current release line: 6.1.x.

- https://www.paraview.org/
- https://www.kitware.com/paraview-6-1-0-release-notes/ — 6.1 release notes
- https://github.com/Kitware/ParaView ![](https://shvyac.github.io/b/Kitware/ParaView.svg)

## VTK
Visualization Toolkit underlying ParaView and many CAE viewers.

- https://vtk.org/
- https://github.com/Kitware/VTK ![](https://shvyac.github.io/b/Kitware/VTK.svg)

## PyVista / pygmsh / meshzoo
Python layers over VTK and Gmsh: streamlined 3D plotting and mesh analysis (PyVista), Gmsh scripting from Python (pygmsh), and a collection of simple meshes for canonical domains (meshzoo).

- https://github.com/pyvista/pyvista ![](https://shvyac.github.io/b/pyvista/pyvista.svg)
- https://github.com/nschloe/pygmsh ![](https://shvyac.github.io/b/nschloe/pygmsh.svg)
- https://github.com/meshpro/meshzoo ![](https://shvyac.github.io/b/meshpro/meshzoo.svg)

## meshio
Python library and CLI (`meshio convert`) to read/write many mesh formats — Gmsh, VTK/VTU, Abaqus, Nastran, Exodus, XDMF and more.

- https://github.com/nschloe/meshio ![](https://shvyac.github.io/b/nschloe/meshio.svg)

## MeshPy / PyMesh / smesh
Triangular and tetrahedral mesh generation for Python (MeshPy), geometry processing library for Python (PyMesh), and an OpenCascade-based mesh framework (smesh).

- https://mathema.tician.de/software/meshpy
- http://pymesh.readthedocs.io/en/latest
- https://github.com/tpaviot/smesh ![](https://shvyac.github.io/b/tpaviot/smesh.svg)

## Robust-Hexahedral-Re-Meshing / gridder
Structure simplification for hexahedral re-meshing; simple interactive 2D/3D orthogonal grid generator from Los Alamos National Laboratory.

- https://github.com/gaoxifeng/Robust-Hexahedral-Re-Meshing ![](https://shvyac.github.io/b/gaoxifeng/Robust-Hexahedral-Re-Meshing.svg)
- https://github.com/lanl/gridder ![](https://shvyac.github.io/b/lanl/gridder.svg)

## IsoSurfaceExtraction / glue
Isosurface extraction from regular voxel grids; linked visualizations of scientific datasets across many files.

- https://github.com/mkazhdan/IsoSurfaceExtraction ![](https://shvyac.github.io/b/mkazhdan/IsoSurfaceExtraction.svg)
- https://github.com/glue-viz/glue ![](https://shvyac.github.io/b/glue-viz/glue.svg)

## SciBlend
Blender add-on suite for scientific visualization — import VTK/VTU, OpenFOAM and other CAE results into Blender for photorealistic rendering and animation of CFD/FEA data.

- https://github.com/SciBlend/SciBlend ![](https://shvyac.github.io/b/SciBlend/SciBlend.svg)
