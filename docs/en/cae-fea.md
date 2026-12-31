# CAE / FEA

[← Back to README](../../README.md)

Finite element and multiphysics structural / thermal solvers and frameworks.

## CalculiX + PrePoMax
Abaqus-like open-source 3D structural FEM (ccx/cgx). PrePoMax is a modern Windows GUI preprocessor/postprocessor (OCCT CAD import, Netgen/Gmsh meshing).

- https://www.dhondt.de/ — CalculiX official
- https://github.com/Dhondtguido/CalculiX ![](https://shvyac.github.io/b/Dhondtguido/CalculiX.svg)
- https://github.com/calculix
- https://prepomax.fs.um.si/ — PrePoMax
- https://gitlab.com/MatejB/PrePoMax

## FEniCS / FreeFEM / SfePy
PDE/FEM platforms with strong Python (or DSL) interfaces for research and custom physics.

- https://fenicsproject.org/ — https://github.com/FEniCS
- https://freefem.org/ — https://github.com/FreeFem/FreeFem-sources ![](https://shvyac.github.io/b/FreeFem/FreeFem-sources.svg)
- https://sfepy.org/

## AgentFEM
Open-source finite element workflows built on FEniCSx. Engineers and AI agents can edit and run the same Python model, including materials, contact and loading stages.

- https://github.com/haoming-luo/agentfem ![](https://shvyac.github.io/b/haoming-luo/agentfem.svg)
- https://lab.haoming-luo.com/springback/ — NUMISHEET ’93 draw-bend and springback replay with downloadable project

## deal.II / MFEM / MOOSE / libMesh
Large-scale C++ FEM libraries (HPC, adaptive mesh, multiphysics).

- https://dealii.org/
- https://mfem.org/
- https://mooseframework.inl.gov/
- https://libmesh.github.io/ — https://github.com/libMesh/libmesh ![](https://shvyac.github.io/b/libMesh/libmesh.svg)

## Elmer / Code_Aster
Open multiphysics FEM (Elmer) and EDF’s industrial structural mechanics suite (Code_Aster), often with SALOME-Meca.

- https://www.elmerfem.org/
- https://code-aster.org/

## FrontISTR / MYSTRAN / XC / Goma
Open FEM for large-scale nonlinear structures (FrontISTR), Nastran-like analysis (MYSTRAN), structural design (XC), and free/moving-boundary coupled transport (Goma).

- https://www.frontistr.com/ — https://gitlab.com/FrontISTR-Commons/FrontISTR (main development; GitHub is a mirror)
- https://mystran.com/ — https://github.com/dr-bill-c/MYSTRAN ![](https://shvyac.github.io/b/dr-bill-c/MYSTRAN.svg)
- https://github.com/xcfem/xc ![](https://shvyac.github.io/b/xcfem/xc.svg)
- https://www.gomafem.com/ — https://github.com/goma/goma ![](https://shvyac.github.io/b/goma/goma.svg)

## Ratchet
Free, open-source local MCP server for mechanical FEA on single parts (STEP in, safety factor, stress pictures and report out); GPL-3.0-or-later. Runs on the user's own PC; the user's AI assistant drives CalculiX, Gmsh and build123d over MCP.

- https://github.com/ratchet-design/ratchet ![](https://shvyac.github.io/b/ratchet-design/ratchet.svg)
- https://ratchetdesign.com/

## Lightweight Python FEA
Teaching and 2D structural scripts.

- https://github.com/anastruct/anaStruct ![](https://shvyac.github.io/b/anastruct/anaStruct.svg) — 2D structural analysis
- https://github.com/AppliedMechanics-EAFIT/SolidsPy ![](https://shvyac.github.io/b/AppliedMechanics-EAFIT/SolidsPy.svg) — 2D FEM
- https://github.com/CALFEM — CALFEM educational FEM
- https://github.com/JorgeDeLosSantos/nusa ![](https://shvyac.github.io/b/JorgeDeLosSantos/nusa.svg) — simple structural analysis with FEM

## OpenCourant (formerly OpenRadioss)
Explicit dynamics FEM solver for crash, impact, drop and blast (AGPL-3.0). Siemens retired OpenRadioss and deleted its GitHub repository in Oct 2026; OpenCourant is the community fork with full commit history, hosted under the Rocky Enterprise Software Foundation (RESF).

- https://opencourant.org/
- https://github.com/OpenCourant/OpenCourant ![](https://shvyac.github.io/b/OpenCourant/OpenCourant.svg)

## Kratos Multiphysics
BSD-licensed C++/Python framework for parallel multiphysics (structural, fluid, DEM, FSI, contact) with HPC/MPI support.

- https://kratosmultiphysics.github.io/Kratos/
- https://github.com/KratosMultiphysics/Kratos ![](https://shvyac.github.io/b/KratosMultiphysics/Kratos.svg)

## FEATool / WELSIM / FEBio
MATLAB/Octave multiphysics toolbox (FEATool), general-purpose engineering simulation UI (WELSIM), and biomechanics-focused nonlinear FEM (FEBio).

- https://www.featool.com/ — https://github.com/precise-simulation/featool-multiphysics ![](https://shvyac.github.io/b/precise-simulation/featool-multiphysics.svg)
- https://welsim.com/ — https://github.com/WelSimLLC/WelSim-Apps ![](https://shvyac.github.io/b/WelSimLLC/WelSim-Apps.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)

## JuliaFEM / NASTRAN-95
Julia-based open FEM for reliable, scalable, distributed analysis (JuliaFEM); NASA's open-sourced NASTRAN-95 FEM solver (historical reference).

- https://github.com/JuliaFEM/JuliaFEM.jl ![](https://shvyac.github.io/b/JuliaFEM/JuliaFEM.jl.svg)
- https://github.com/nasa/NASTRAN-95 ![](https://shvyac.github.io/b/nasa/NASTRAN-95.svg)

## Voxelyze / CFDEMcoupling / Modelica
Multi-material voxel simulation library for static and dynamic analysis (Voxelyze); coupled CFD-DEM simulation with LIGGGHTS and OpenFOAM (CFDEMcoupling); Modelica Standard Library for 1D/3D mechanical, electrical, thermal, fluid, and control models.

- https://github.com/jonhiller/Voxelyze ![](https://shvyac.github.io/b/jonhiller/Voxelyze.svg)
- https://github.com/CFDEMproject/CFDEMcoupling-PUBLIC ![](https://shvyac.github.io/b/CFDEMproject/CFDEMcoupling-PUBLIC.svg)
- https://github.com/modelica/ModelicaStandardLibrary ![](https://shvyac.github.io/b/modelica/ModelicaStandardLibrary.svg)

## PyOP2 / pyamg / OpenBLAS
Numerical building blocks: performance-portable parallel computations on unstructured meshes (PyOP2), algebraic multigrid solvers in Python (pyamg), and an optimized BLAS library (OpenBLAS).

- https://github.com/OP2/PyOP2 ![](https://shvyac.github.io/b/OP2/PyOP2.svg) — archived
- https://github.com/pyamg/pyamg ![](https://shvyac.github.io/b/pyamg/pyamg.svg)
- https://github.com/OpenMathLib/OpenBLAS ![](https://shvyac.github.io/b/OpenMathLib/OpenBLAS.svg)
