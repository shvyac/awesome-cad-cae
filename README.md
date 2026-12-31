# awesome-cad-cam-cae — CAD / CAM / CAE

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

Useful CAD / CAM / CAE resources — mechanical design, manufacturing and CNC, simulation, EDA, formats, and open-source toolchains for engineers and makers. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Index

- [CAD applications](#cad-applications)
- [CAD kernels & scripting](#cad-kernels--scripting)
- [Formats & interchange](#formats--interchange)
- [EDA](#eda)
- [Meshing & visualization](#meshing--visualization)
- [CAE / FEA](#cae--fea)
- [Commercial-solver scripting & I/O](#commercial-solver-scripting--io)
- [CFD](#cfd)
- [Topology optimization](#topology-optimization)
- [Optimization & DOE](#optimization--doe)
- [MBD](#mbd)
- [Test-Analysis Correlation (TAC)](#test-analysis-correlation-tac)
- [CAM / CNC](#cam--cnc)
- [Editors & syntax highlighting](#editors--syntax-highlighting)
- [Learning & standards](#learning--standards)
- [Related lists](#related-lists)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## CAD applications

Desktop and web CAD for 2D/3D mechanical design, parametric modeling, and scripting.

### FreeCAD
Parametric 3D CAD/CAE — Part Design, TechDraw, Assembly, FEM (CalculiX), CAM (formerly Path), and a large workbench ecosystem. Strong STEP/IGES support via OCCT. Version 1.1 (Mar 2026) added transparent previews, interactive fillet/chamfer draggers, and a new CAM tool library.

- https://www.freecad.org/
- https://blog.freecad.org/2026/03/25/freecad-version-1-1-released/ — 1.1 release notes
- https://github.com/FreeCAD/FreeCAD ![](https://shvyac.github.io/b/FreeCAD/FreeCAD.svg)
- https://wiki.freecad.org/

### SolveSpace
Lightweight parametric 2D/3D CAD with constraint solver; exports STEP/STL. Good for mechanisms and quick parts.

- https://solvespace.com/
- https://github.com/solvespace/solvespace ![](https://shvyac.github.io/b/solvespace/solvespace.svg)

### Dune 3D
Parametric 3D CAD from the author of Horizon EDA — SolveSpace constraint solver + OCCT kernel, STEP import/export. Handy for enclosures and parts around PCBs.

- https://dune3d.org/
- https://github.com/dune3d/dune3d ![](https://shvyac.github.io/b/dune3d/dune3d.svg)

### OpenSCAD / ImplicitCAD / OpenJSCAD
Code-first solid modeling (CSG). OpenSCAD is the widely used baseline; ImplicitCAD and OpenJSCAD are functional / JS alternatives.

- https://openscad.org/ — https://github.com/openscad/openscad ![](https://shvyac.github.io/b/openscad/openscad.svg)
- https://implicitcad.org/ — https://github.com/Haskell-Things/ImplicitCAD ![](https://shvyac.github.io/b/Haskell-Things/ImplicitCAD.svg)
- https://openjscad.xyz/ — https://github.com/jscad/OpenJSCAD.org ![](https://shvyac.github.io/b/jscad/OpenJSCAD.org.svg)

### LibreCAD / QCAD
2D CAD focused on DXF drafting.

- https://librecad.org/ — https://github.com/LibreCAD/LibreCAD ![](https://shvyac.github.io/b/LibreCAD/LibreCAD.svg)
- https://qcad.org/en/ — https://github.com/qcad/qcad ![](https://shvyac.github.io/b/qcad/qcad.svg)

### CADCraft
Open-source (Apache-2.0), clean-room 2D/3D CAD in pure Rust by the ArtCraft team, mostly 2D drafting today: reads DXF (R12–2018) and DWG (R13–2018), writes R2000, exports SVG/PNG/PDF, AutoLISP, and a built-in MCP server for agent control. macOS, Windows, Linux, FreeBSD and browser (WebAssembly); early development.

- https://github.com/storytold/cadcraft ![](https://shvyac.github.io/b/storytold/cadcraft.svg)

### OpenCAD Studio
Rust-based 2D/3D CAD with native DWG/DXF read/write and GPU-accelerated rendering — a young, fast-growing open-source AutoCAD-style drafting app.

- https://github.com/HakanSeven12/OpenCADStudio ![](https://shvyac.github.io/b/HakanSeven12/OpenCADStudio.svg)

### SolidCraft
Open-source parametric 3D CAD in pure Rust — sketch, constrain and extrude with a feature timeline that rebuilds when a parameter changes. Runs on desktop and in the browser (WebAssembly), reads/writes STEP, has a plugin ecosystem, and exposes a built-in MCP server (`solidcraft-cli mcp`) so AI agents can model with it.

- https://solidcraft.io/ — https://docs.solidcraft.io/
- https://github.com/tangency-labs/solidcraft ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tangency-labs/solidcraft.svg)

### openSolid
Desktop parametric CAD prototype for macOS, Windows and Linux. Build parts from sketches, edit the feature tree and generate engineering drawings. A built-in MCP server and Python SDK support automation, and OCCT handles STEP and IGES exchange.

- https://github.com/winterlzd/openSolid ![](https://shvyac.github.io/b/winterlzd/openSolid.svg)

### MitCad
Open-source (MIT) parametric desktop CAD for Windows, Linux and macOS — sketch constraints, a feature timeline, assemblies with joints, 3D-print slicer hand-off, a built-in MCP server, and import of FreeCAD, Fusion 360 (.f3d), Inventor (.ipt), DWG, IFC and Rhino files with their history.

- https://mitcad.org/ — https://github.com/mitcad/Mitcad ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/mitcad/Mitcad.svg)

### BRL-CAD
Cross-platform combinatorial solid modeling with interactive 3D editor and ray tracer; long history in military/engineering CAD.

- https://brlcad.org/
- https://github.com/BRL-CAD/brlcad ![](https://shvyac.github.io/b/BRL-CAD/brlcad.svg)

### LeoCAD / CAD Sketcher / jsketcher / Fornjot / LoriCAD
Niche or experimental CAD: LEGO CAD, Blender constraint sketcher, browser CAD, Rust B-Rep kernel experiment (Fornjot — shut down, repo archived), Rust 2D CAD (LoriCAD, formerly OpenDraft).

- https://www.leocad.org/ — https://github.com/leozide/leocad ![](https://shvyac.github.io/b/leozide/leocad.svg)
- https://www.cadsketcher.com/ — https://github.com/hlorus/CAD_Sketcher ![](https://shvyac.github.io/b/hlorus/CAD_Sketcher.svg)
- https://web-cad.org/ — https://github.com/xibyte/jsketcher ![](https://shvyac.github.io/b/xibyte/jsketcher.svg)
- https://www.fornjot.app/ — https://github.com/hannobraun/fornjot ![](https://shvyac.github.io/b/hannobraun/fornjot.svg) (archived)
- https://github.com/OpenEngineeringSoftware/LoriCAD ![](https://shvyac.github.io/b/OpenEngineeringSoftware/LoriCAD.svg)

### CADground
Open-source (GPL-3.0-only) local browser workspace for inspecting real-world scans and reconstructing editable CAD. Agents navigate a virtual camera, take measurements and edit geometry through MCP; exports STEP, STL and GLB.

- https://github.com/flatlogic/cadground ![](https://shvyac.github.io/b/flatlogic/cadground.svg)

### CodeToCAD
Python scripting framework aimed at driving CAD/FEA tools from one API surface.

- https://github.com/CodeToCAD/CodeToCAD ![](https://shvyac.github.io/b/CodeToCAD/CodeToCAD.svg)

### Zoo Design Studio (KCL)
Code-and-GUI mechanical CAD using the KCL modeling language and a GPU-accelerated cloud geometry engine, with ML-assisted text-to-CAD. App is open source; the geometry engine is proprietary.

- https://zoo.dev/
- https://zoo.dev/docs/kcl
- https://github.com/KittyCAD/modeling-app ![](https://shvyac.github.io/b/KittyCAD/modeling-app.svg)

### CADAM
Open-source text-to-CAD web app from Adam (YC W25): describe a part in natural language, get a parametric OpenSCAD model rendered in the browser (WASM) with adjustable sliders; exports STL/SCAD.

- https://adam.new/opensource
- https://github.com/Adam-CAD/CADAM ![](https://shvyac.github.io/b/Adam-CAD/CADAM.svg)

### text-to-cad
MIT-licensed CAD skill/plugin library for AI coding agents (Claude Code, Codex, Cursor, Gemini, Copilot, and more). The agent writes build123d (OCCT) Python scripts that build STEP / STL / 3MF / GLB models, with a live CAD viewer and a one-line install. Extra skills cover DFM / DfAM checks, dimensioned engineering-drawing PDFs, DXF, URDF / SRDF / SDF robot files, G-code slicing (OrcaSlicer), and fabrication-service checks (SendCutSend, Bambu Lab).

- https://www.texttocad.dev/
- https://github.com/earthtojake/text-to-cad ![](https://shvyac.github.io/b/earthtojake/text-to-cad.svg)

### outprinted
AGPL-3.0 local-first parametric CAD desktop app and MCP server for 3D printing (macOS, Windows, Linux). Coding agents write editable `build123d` (OCCT) Python scripts; features include printability checks, local MuJoCo physics and linear-elastic FEA (Labs beta), OrcaSlicer slicing, and STEP / STL / 3MF / GLB export.

- https://outprinted.com
- https://github.com/outprinted/outprinted ![](https://shvyac.github.io/b/outprinted/outprinted.svg)

### itwalks
MIT-licensed skill for AI coding agents that design small legged robots, with a complete 3D-printable robot dog as one parametric Python model (solids by Manifold). After a change it checks collisions over the joint travel, assembly paths and part strength (finite elements), searches the gait in MuJoCo, and writes STL, URDF, MJCF, parts list and build guide.

- https://abdumutalipabay0.github.io/itwalks/
- https://github.com/abdumutalipabay0/itwalks ![](https://shvyac.github.io/b/abdumutalipabay0/itwalks.svg)

### DESIGN:OS 3D Blender
Free, source-available (PolyForm Shield 1.0.0) MCP server and skill for AI coding agents to model, render and check mechanical parts in Blender 5.2. Exports STL and glTF.

- https://github.com/jangtrinh/design-os-3d-blender

### Commercial CAD (reference)
Widely used commercial MCAD; useful for interoperability context (STEP exchange, learning materials).

- https://www.autodesk.com/products/fusion-360 — Autodesk Fusion (includes electronics successor to EAGLE)
- https://www.solidworks.com/ — SOLIDWORKS
- https://www.onshape.com/ — Onshape (browser-native)
- https://www.ptc.com/en/products/creo — Creo
- https://www.siemens.com/global/en/products/software/nx.html — Siemens NX
- https://www.cadprops.com/desktop/ — CADProps Viewer (Windows viewer and B-Rep measurement tool that reads SLDPRT/SLDASM, CATPart/CATProduct, NX, Creo, Inventor, Solid Edge, STEP, IGES, STL, DXF and G-code)

---

## CAD kernels & scripting

Geometric kernels and Python/scriptable modeling layers used under FreeCAD, CadQuery, and many CAE preprocessors.

### Open CASCADE Technology (OCCT)
Open-source B-Rep kernel: solids/surfaces, booleans, fillets, STEP/IGES/BREP exchange, visualization. Powers FreeCAD, CadQuery, build123d, and PrePoMax CAD import.

- https://dev.opencascade.org/
- https://occt3d.com/
- https://github.com/Open-Cascade-SAS/OCCT ![](https://shvyac.github.io/b/Open-Cascade-SAS/OCCT.svg)

### CadQuery
Python parametric CAD on OCCT — fluent API, STEP/STL/AMF/3MF export, CQGI for headless scripts.

- https://cadquery.readthedocs.io/
- https://github.com/CadQuery/cadquery ![](https://shvyac.github.io/b/CadQuery/cadquery.svg)

### build123d
Python BREP modeling on OCCT with context-manager (`with`) API; often described as a CadQuery evolution.

- https://build123d.readthedocs.io/
- https://github.com/build123d/build123d ![](https://shvyac.github.io/b/build123d/build123d.svg)

### pythonocc / OCP
Python bindings to OCCT (OCP is what CadQuery/build123d use).

- https://github.com/tpaviot/pythonocc-core ![](https://shvyac.github.io/b/tpaviot/pythonocc-core.svg)
- https://github.com/CadQuery/OCP ![](https://shvyac.github.io/b/CadQuery/OCP.svg)

### Manifold
Robust triangle-mesh geometry library with fast, guaranteed-manifold booleans — the Manifold backend in OpenSCAD and the Manifold boolean solver in Blender. C++ / Python / JS (WASM) bindings.

- https://manifoldcad.org/
- https://github.com/elalish/manifold ![](https://shvyac.github.io/b/elalish/manifold.svg)

### Truck
Rust B-Rep CAD kernel by RICOS (Japan) — modular crates for NURBS geometry, topology, meshing, and WebGPU rendering.

- https://github.com/ricosjp/truck ![](https://shvyac.github.io/b/ricosjp/truck.svg)

### Gear design (FreeCAD Gears / py_gearworks / cq_gears)
Parametric gear generators: a FreeCAD workbench for involute, cycloid, bevel, worm and timing gears (FreeCAD Gears), accurate gears and gear pairs on build123d (py_gearworks), and spur / helical / bevel gears, racks and planetary gearsets on CadQuery (cq_gears; no updates since December 2024).

- https://github.com/looooo/freecad.gears ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/looooo/freecad.gears.svg)
- https://github.com/GarryBGoode/py_gearworks ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GarryBGoode/py_gearworks.svg)
- https://github.com/meadiode/cq_gears ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/meadiode/cq_gears.svg)

---

## Formats & interchange

Durable exchange formats between CAD, CAM, and CAE tools.

### STEP (ISO 10303)
Primary industrial 3D CAD exchange (AP203 / AP214 / AP242). Prefer STEP over STL when you need editable B-Rep for FEA/CFD prep.

- https://www.iso.org/standard/84667.html — ISO 10303 overview / AP242 family
- https://www.cax-if.org/ — CAX Interoperability Forum (recommended practices)
- https://dev.opencascade.org/doc/overview/html/occt_user_guides__step.html — OCCT STEP guide
- https://github.com/maodiehaqi/sw2step ![](https://shvyac.github.io/b/maodiehaqi/sw2step.svg) — zero-SolidWorks offline batch converter for SolidWorks `.SLDASM`/`.SLDPRT` folders & ZIPs to exact B-Rep STEP (AP214), 3MF, and STL with pre-flight reference check and BOM CSV export (Apache 2.0, Python / Windows `.exe`)

### IGES
Legacy surface/wireframe exchange (still common in older pipelines). Prefer STEP for new work when possible.

- https://www.nist.gov/publications/initial-graphics-exchange-specification-iges-version-50 — NIST IGES 5.0 reference

### Mesh / viz formats
- STL / OBJ — tessellated geometry (3D printing, many CFD walls)
- glTF / GLB — modern web/runtime 3D
- VTK / VTU — CAE results (ParaView)
- DXF / DWG — 2D drafting interchange

### DWG / DXF in the browser
- https://github.com/mlightcad/cad-viewer ![](https://shvyac.github.io/b/mlightcad/cad-viewer.svg) — fully client-side DXF/DWG viewer and editor (Three.js/WebGL, no backend)
- https://github.com/truedraftcad/truedraft-cad ![](https://shvyac.github.io/b/truedraftcad/truedraft-cad.svg) — open-source (AGPL-3.0) browser 2D/3D architectural floor plan CAD with layered AutoCAD R12 DXF import/export, vector PDF blueprints, and watertight FDM STL export (https://www.truedraftcad.com/)

### UFF / MDF (test ↔ CAE)
- UFF Dataset 58/55 — modal/FRF interchange (see pyUFF under TAC)
- ASAM MDF/MF4 — measurement logs (see asammdf under TAC)

### cadmpeg
Open-source (Apache-2.0) CLI and Rust library that inspects and converts native CAD files (SolidWorks, Fusion 360, Inventor, CATIA, Creo, NX, Rhino, FreeCAD …) to STEP via a neutral IR — clean-room, no vendor SDKs. Support level varies per format.

- https://github.com/cadmpeg/cadmpeg ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cadmpeg/cadmpeg.svg)

---

## EDA

Electronic design automation — schematic, PCB layout, and related tools.

### KiCad
Leading free/open-source EDA suite: schematic, PCB, 3D viewer, and large library ecosystem. KiCad 10 (Mar 2026) added design variants and improved high-speed length tuning.

- https://www.kicad.org/
- https://github.com/KiCad
- https://www.kicad.org/blog/2026/03/Version-10.0.0-Released/ — KiCad 10 release notes

### LibrePCB / Horizon EDA
Modern open-source PCB design with integrated library workflows.

- https://librepcb.org/ — https://github.com/LibrePCB/LibrePCB ![](https://shvyac.github.io/b/LibrePCB/LibrePCB.svg)
- https://horizon-eda.org/ — https://github.com/horizon-eda/horizon ![](https://shvyac.github.io/b/horizon-eda/horizon.svg)

### atopile
Design circuit boards with code (`.ato` language) — reusable modules, constraint-based part selection, and version-controlled hardware; outputs layouts to KiCad.

- https://atopile.io/
- https://github.com/atopile/atopile ![](https://shvyac.github.io/b/atopile/atopile.svg)

### Fritzing
Maker-oriented EDA with breadboard view; suited to prototyping and simple PCB fabrication.

- https://fritzing.org/
- https://github.com/fritzing/fritzing-app ![](https://shvyac.github.io/b/fritzing/fritzing-app.svg)

### DesignSpark PCB / DipTrace
Free or freemium Windows-friendly PCB tools.

- https://www.rs-online.com/designspark/pcb-software
- https://diptrace.com/

### Autodesk Fusion Electronics (EAGLE successor)
Autodesk EAGLE access ended on 2026-06-07; use Fusion Electronics (imports EAGLE designs/libraries) or migrate to KiCad.

- https://www.autodesk.com/products/fusion-360/blog/eagle-to-autodesk-fusion-transition/
- https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Autodesk-EAGLE-Announcement-Next-steps-and-FAQ.html

### Japan / 日本語向け PCB ツール

#### CADLUS PCB
プロ向け設定・部品ライブラリ・DXF 入力・アシスト機能を備えた基板設計 CAD。

- http://shop.cadlus.com/html/newpage.html?code=1

#### プリント基板エディタ PCBE
版下印刷 / ガーバー作成向けパターンエディタ。

- https://www.vector.co.jp/soft/winnt/business/se056371.html

#### Minimal Board Editor
軽量な基板エディタ。

- https://www.suigyodo.com/online/mbe/mbe.htm

### Legacy EDA (historical)
Older freeware still linked for archival reference; prefer KiCad / LibrePCB / Horizon for new projects.

- http://www.freepcb.com/ — FreePCB (development largely stopped)
- http://pcb.geda-project.org/ — gEDA PCB (historic Unix PCB editor lineage)

---

## Meshing & visualization

Geometry meshing for FEA/CFD and post-processing of results.

### Gmsh
Open-source 3D FE mesh generator with built-in CAD (OCCT optional) and post-processor; scriptable `.geo` workflows and STEP import.

- https://gmsh.info/
- https://gitlab.onelab.info/gmsh/gmsh

### Netgen / NGSolve
Automatic tetrahedral meshing (also used inside PrePoMax) and NGSolve FEM platform.

- https://ngsolve.org/
- https://github.com/NGSolve/netgen ![](https://shvyac.github.io/b/NGSolve/netgen.svg)

### SALOME
Open-source pre/post platform: CAD, meshing (incl. hex), and integration with Code_Aster / other solvers.

- https://www.salome-platform.org/

### ParaView
De-facto open-source scientific visualization for VTK/OpenFOAM/FEA results; Python scripting and large-data pipelines. Current release line: 6.1.x.

- https://www.paraview.org/
- https://www.kitware.com/paraview-6-1-0-release-notes/ — 6.1 release notes
- https://github.com/Kitware/ParaView ![](https://shvyac.github.io/b/Kitware/ParaView.svg)

### VTK
Visualization Toolkit underlying ParaView and many CAE viewers.

- https://vtk.org/
- https://github.com/Kitware/VTK ![](https://shvyac.github.io/b/Kitware/VTK.svg)

### PyVista / pygmsh / meshzoo
Python layers over VTK and Gmsh: streamlined 3D plotting and mesh analysis (PyVista), Gmsh scripting from Python (pygmsh), and a collection of simple meshes for canonical domains (meshzoo).

- https://github.com/pyvista/pyvista ![](https://shvyac.github.io/b/pyvista/pyvista.svg)
- https://github.com/nschloe/pygmsh ![](https://shvyac.github.io/b/nschloe/pygmsh.svg)
- https://github.com/meshpro/meshzoo ![](https://shvyac.github.io/b/meshpro/meshzoo.svg)

### meshio
Python library and CLI (`meshio convert`) to read/write many mesh formats — Gmsh, VTK/VTU, Abaqus, Nastran, Exodus, XDMF and more.

- https://github.com/nschloe/meshio ![](https://shvyac.github.io/b/nschloe/meshio.svg)

### MeshPy / PyMesh / smesh
Triangular and tetrahedral mesh generation for Python (MeshPy), geometry processing library for Python (PyMesh), and an OpenCascade-based mesh framework (smesh).

- https://mathema.tician.de/software/meshpy
- http://pymesh.readthedocs.io/en/latest
- https://github.com/tpaviot/smesh ![](https://shvyac.github.io/b/tpaviot/smesh.svg)

### Robust-Hexahedral-Re-Meshing / gridder
Structure simplification for hexahedral re-meshing; simple interactive 2D/3D orthogonal grid generator from Los Alamos National Laboratory.

- https://github.com/gaoxifeng/Robust-Hexahedral-Re-Meshing ![](https://shvyac.github.io/b/gaoxifeng/Robust-Hexahedral-Re-Meshing.svg)
- https://github.com/lanl/gridder ![](https://shvyac.github.io/b/lanl/gridder.svg)

### IsoSurfaceExtraction / glue
Isosurface extraction from regular voxel grids; linked visualizations of scientific datasets across many files.

- https://github.com/mkazhdan/IsoSurfaceExtraction ![](https://shvyac.github.io/b/mkazhdan/IsoSurfaceExtraction.svg)
- https://github.com/glue-viz/glue ![](https://shvyac.github.io/b/glue-viz/glue.svg)

### SciBlend
Blender add-on suite for scientific visualization — import VTK/VTU, OpenFOAM and other CAE results into Blender for photorealistic rendering and animation of CFD/FEA data.

- https://github.com/SciBlend/SciBlend ![](https://shvyac.github.io/b/SciBlend/SciBlend.svg)

---

## CAE / FEA

Finite element and multiphysics structural / thermal solvers and frameworks.

### CalculiX + PrePoMax
Abaqus-like open-source 3D structural FEM (ccx/cgx). PrePoMax is a modern Windows GUI preprocessor/postprocessor (OCCT CAD import, Netgen/Gmsh meshing).

- https://www.dhondt.de/ — CalculiX official
- https://github.com/Dhondtguido/CalculiX ![](https://shvyac.github.io/b/Dhondtguido/CalculiX.svg)
- https://github.com/calculix
- https://prepomax.fs.um.si/ — PrePoMax
- https://gitlab.com/MatejB/PrePoMax

### FEniCS / FreeFEM / SfePy
PDE/FEM platforms with strong Python (or DSL) interfaces for research and custom physics.

- https://fenicsproject.org/ — https://github.com/FEniCS
- https://freefem.org/ — https://github.com/FreeFem/FreeFem-sources ![](https://shvyac.github.io/b/FreeFem/FreeFem-sources.svg)
- https://sfepy.org/

### AgentFEM
Open-source finite element workflows built on FEniCSx. Engineers and AI agents can edit and run the same Python model, including materials, contact and loading stages.

- https://github.com/haoming-luo/agentfem ![](https://shvyac.github.io/b/haoming-luo/agentfem.svg)
- https://lab.haoming-luo.com/springback/ — NUMISHEET ’93 draw-bend and springback replay with downloadable project

### deal.II / MFEM / MOOSE / libMesh
Large-scale C++ FEM libraries (HPC, adaptive mesh, multiphysics).

- https://dealii.org/
- https://mfem.org/
- https://mooseframework.inl.gov/
- https://libmesh.github.io/ — https://github.com/libMesh/libmesh ![](https://shvyac.github.io/b/libMesh/libmesh.svg)

### Elmer / Code_Aster
Open multiphysics FEM (Elmer) and EDF’s industrial structural mechanics suite (Code_Aster), often with SALOME-Meca.

- https://www.elmerfem.org/
- https://code-aster.org/

### FrontISTR / MYSTRAN / XC / Goma
Open FEM for large-scale nonlinear structures (FrontISTR), Nastran-like analysis (MYSTRAN), structural design (XC), and free/moving-boundary coupled transport (Goma).

- https://www.frontistr.com/ — https://gitlab.com/FrontISTR-Commons/FrontISTR (main development; GitHub is a mirror)
- https://mystran.com/ — https://github.com/dr-bill-c/MYSTRAN ![](https://shvyac.github.io/b/dr-bill-c/MYSTRAN.svg)
- https://github.com/xcfem/xc ![](https://shvyac.github.io/b/xcfem/xc.svg)
- https://www.gomafem.com/ — https://github.com/goma/goma ![](https://shvyac.github.io/b/goma/goma.svg)

### Ratchet
Free, open-source local MCP server for mechanical FEA on single parts (STEP in, safety factor, stress pictures and report out); GPL-3.0-or-later. Runs on the user's own PC; the user's AI assistant drives CalculiX, Gmsh and build123d over MCP.

- https://github.com/ratchet-design/ratchet ![](https://shvyac.github.io/b/ratchet-design/ratchet.svg)
- https://ratchetdesign.com/

### Lightweight Python FEA
Teaching and 2D structural scripts.

- https://github.com/anastruct/anaStruct ![](https://shvyac.github.io/b/anastruct/anaStruct.svg) — 2D structural analysis
- https://github.com/AppliedMechanics-EAFIT/SolidsPy ![](https://shvyac.github.io/b/AppliedMechanics-EAFIT/SolidsPy.svg) — 2D FEM
- https://github.com/CALFEM — CALFEM educational FEM
- https://github.com/JorgeDeLosSantos/nusa ![](https://shvyac.github.io/b/JorgeDeLosSantos/nusa.svg) — simple structural analysis with FEM

### OpenCourant (formerly OpenRadioss)
Explicit dynamics FEM solver for crash, impact, drop and blast (AGPL-3.0). Siemens retired OpenRadioss and deleted its GitHub repository in Oct 2026; OpenCourant is the community fork with full commit history, hosted under the Rocky Enterprise Software Foundation (RESF).

- https://opencourant.org/
- https://github.com/OpenCourant/OpenCourant ![](https://shvyac.github.io/b/OpenCourant/OpenCourant.svg)

### Kratos Multiphysics
BSD-licensed C++/Python framework for parallel multiphysics (structural, fluid, DEM, FSI, contact) with HPC/MPI support.

- https://kratosmultiphysics.github.io/Kratos/
- https://github.com/KratosMultiphysics/Kratos ![](https://shvyac.github.io/b/KratosMultiphysics/Kratos.svg)

### FEATool / WELSIM / FEBio
MATLAB/Octave multiphysics toolbox (FEATool), general-purpose engineering simulation UI (WELSIM), and biomechanics-focused nonlinear FEM (FEBio).

- https://www.featool.com/ — https://github.com/precise-simulation/featool-multiphysics ![](https://shvyac.github.io/b/precise-simulation/featool-multiphysics.svg)
- https://welsim.com/ — https://github.com/WelSimLLC/WelSim-Apps ![](https://shvyac.github.io/b/WelSimLLC/WelSim-Apps.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)

### JuliaFEM / NASTRAN-95
Julia-based open FEM for reliable, scalable, distributed analysis (JuliaFEM); NASA's open-sourced NASTRAN-95 FEM solver (historical reference).

- https://github.com/JuliaFEM/JuliaFEM.jl ![](https://shvyac.github.io/b/JuliaFEM/JuliaFEM.jl.svg)
- https://github.com/nasa/NASTRAN-95 ![](https://shvyac.github.io/b/nasa/NASTRAN-95.svg)

### Voxelyze / CFDEMcoupling / Modelica
Multi-material voxel simulation library for static and dynamic analysis (Voxelyze); coupled CFD-DEM simulation with LIGGGHTS and OpenFOAM (CFDEMcoupling); Modelica Standard Library for 1D/3D mechanical, electrical, thermal, fluid, and control models.

- https://github.com/jonhiller/Voxelyze ![](https://shvyac.github.io/b/jonhiller/Voxelyze.svg)
- https://github.com/CFDEMproject/CFDEMcoupling-PUBLIC ![](https://shvyac.github.io/b/CFDEMproject/CFDEMcoupling-PUBLIC.svg)
- https://github.com/modelica/ModelicaStandardLibrary ![](https://shvyac.github.io/b/modelica/ModelicaStandardLibrary.svg)

### PyOP2 / pyamg / OpenBLAS
Numerical building blocks: performance-portable parallel computations on unstructured meshes (PyOP2), algebraic multigrid solvers in Python (pyamg), and an optimized BLAS library (OpenBLAS).

- https://github.com/OP2/PyOP2 ![](https://shvyac.github.io/b/OP2/PyOP2.svg) — archived
- https://github.com/pyamg/pyamg ![](https://shvyac.github.io/b/pyamg/pyamg.svg)
- https://github.com/OpenMathLib/OpenBLAS ![](https://shvyac.github.io/b/OpenMathLib/OpenBLAS.svg)

---

## Commercial-solver scripting & I/O

Libraries and scripts for reading, writing, converting, and automating input / result files of commercial solvers (Nastran, Abaqus, LS-DYNA, ANSA).

### Nastran
Interface library for BDF/OP2/OP4 files (pyNastran); browser for Nastran input decks (nastran-find).

- https://github.com/SteveDoyle2/pyNastran ![](https://shvyac.github.io/b/SteveDoyle2/pyNastran.svg)
- https://github.com/setvisible/nastran-find ![](https://shvyac.github.io/b/setvisible/nastran-find.svg)

### Abaqus
Build, post-process and plot Abaqus simulations from Python (abapy); input-file parser (AbqParse); Abaqus-to-LS-DYNA keyword converter (abaqus2dyna); type hints for Abaqus/Python scripting (abqpy); automation scripts (abaqus_scripts); ODB post-processing (postPro4Abq, PyQus); ODB-to-VTK conversion (odb2vtk); job status plotter (jobwatch); documentation keyword scraper (Abaqus-Documentation-Scraper).

- https://github.com/lcharleux/abapy ![](https://shvyac.github.io/b/lcharleux/abapy.svg)
- https://github.com/crmccreary/AbqParse ![](https://shvyac.github.io/b/crmccreary/AbqParse.svg)
- https://github.com/tbhartman/abaqus2dyna ![](https://shvyac.github.io/b/tbhartman/abaqus2dyna.svg)
- https://github.com/haiiliin/abqpy ![](https://shvyac.github.io/b/haiiliin/abqpy.svg)
- https://github.com/rodrigo1392
- https://github.com/mengomarlene/postPro4Abq ![](https://shvyac.github.io/b/mengomarlene/postPro4Abq.svg)
- https://github.com/JorgeDeLosSantos/pyqus ![](https://shvyac.github.io/b/JorgeDeLosSantos/pyqus.svg)
- https://github.com/Liujie-SYSU/odb2vtk ![](https://shvyac.github.io/b/Liujie-SYSU/odb2vtk.svg)
- https://github.com/jakobgager/jobwatch ![](https://shvyac.github.io/b/jakobgager/jobwatch.svg)
- https://github.com/bendeaton/Abaqus-Documentation-Scraper ![](https://shvyac.github.io/b/bendeaton/Abaqus-Documentation-Scraper.svg)

### LS-DYNA
Python library for reading binary LS-DYNA result files (qd); fast C/C++/Python reader for binout and d3plot (dynareadout); MATLAB reader and runner (matlab-lsdyna).

- https://github.com/qd-cae/qd-cae-python ![](https://shvyac.github.io/b/qd-cae/qd-cae-python.svg) — archived
- https://pypi.org/project/dynareadout/ — PyPI (original GitHub repository no longer available)
- https://github.com/svenholcombe/matlab-lsdyna ![](https://shvyac.github.io/b/svenholcombe/matlab-lsdyna.svg)

### ANSA / CalculiX
Python utility library for scripting Beta CAE suite (qd-ansa); automated FEA model building in CalculiX from Python (pycalculix).

- https://github.com/qd-cae/qd-ansa-extension ![](https://shvyac.github.io/b/qd-cae/qd-ansa-extension.svg)
- https://github.com/spacether/pycalculix ![](https://shvyac.github.io/b/spacether/pycalculix.svg) — archived

### Mesh conversion
Converts finite element mesh files between several formats (FEconv); validates and transfers supported finite-element meshes and results across CAE formats (caexfer).

- https://github.com/victorsndvg/FEconv ![](https://shvyac.github.io/b/victorsndvg/FEconv.svg)
- https://github.com/cmccomb/caexfer ![](https://shvyac.github.io/b/cmccomb/caexfer.svg)

### Abaqus user subroutines
Collections of UMAT / UEL user subroutines and a guide for setting up Abaqus with an Intel Fortran environment.

- https://github.com/jgomezc1/ABAQUS-US ![](https://shvyac.github.io/b/jgomezc1/ABAQUS-US.svg)
- https://github.com/ALandauer/ABAQUS_Subroutines ![](https://shvyac.github.io/b/ALandauer/ABAQUS_Subroutines.svg)
- https://github.com/WeilinDeng/ABAQUS ![](https://shvyac.github.io/b/WeilinDeng/ABAQUS.svg)
- https://github.com/song2001/abaqus-fortran-env-setup ![](https://shvyac.github.io/b/song2001/abaqus-fortran-env-setup.svg)

---

## CFD

Computational fluid dynamics solvers and related multiphysics codes.

### OpenFOAM
Most widely used open-source CFD toolbox — flow, heat transfer, reactions, multiphase; strong ecosystem (CfdOF in FreeCAD, etc.).

- https://www.openfoam.com/ — ESI/OpenCFD edition (latest v2606, June 2026)
- https://www.openfoam.com/news/main-news/openfoam-v2606 — v2606 release notes
- https://github.com/OpenFOAM/OpenFOAM-dev ![](https://shvyac.github.io/b/OpenFOAM/OpenFOAM-dev.svg)
- https://openfoam.org/ — community edition lineage

### SU2
Multiphysics PDE solver and gradient-based aerodynamic shape optimization.

- https://su2code.github.io/
- https://github.com/su2code/SU2 ![](https://shvyac.github.io/b/su2code/SU2.svg)

### Palabos / Lethe / x3d2
Lattice Boltzmann CFD (Palabos); high-order CG CFD–DEM (Lethe); GPU high-order finite-difference CFD (x3d2 / Xcompact3d line).

- https://palabos.unige.ch/ — https://gitlab.com/unigespc/palabos
- https://chaos-polymtl.github.io/lethe/ — https://github.com/chaos-polymtl/lethe ![](https://shvyac.github.io/b/chaos-polymtl/lethe.svg)
- https://xcompact3d.github.io/ — https://github.com/xcompact3d/x3d2 ![](https://shvyac.github.io/b/xcompact3d/x3d2.svg)

### Fire Dynamics Simulator (FDS)
NIST fire-driven flow CFD with Smokeview visualization.

- https://pages.nist.gov/fds-smv/
- https://github.com/firemodels/fds ![](https://shvyac.github.io/b/firemodels/fds.svg)

### Foam-Agent
LLM-based multi-agent framework that automates OpenFOAM workflows end to end — from a natural-language description to meshing, case setup, run, and error correction (published in CMAME).

- https://github.com/csml-rpi/Foam-Agent ![](https://shvyac.github.io/b/csml-rpi/Foam-Agent.svg)

---

## Topology optimization

Material layout optimization under loads and constraints.

### OpenLSTO / FEniTop / FreeTO / ToOptiX
Level-set TO (OpenLSTO), FEniCSx parallel TO (FEniTop), MATLAB freeform 3D TO (FreeTO), multiphysics TO with Blender/FreeCAD addons (ToOptiX).

- https://github.com/M2DOLab/OpenLSTO ![](https://shvyac.github.io/b/M2DOLab/OpenLSTO.svg)
- https://github.com/missionlab/fenitop ![](https://shvyac.github.io/b/missionlab/fenitop.svg)
- https://github.com/ooibhadode/FreeTO ![](https://shvyac.github.io/b/ooibhadode/FreeTO.svg)
- https://github.com/Foxelmanian/ToOptix ![](https://shvyac.github.io/b/Foxelmanian/ToOptix.svg)

---

## Optimization & DOE

General optimization, design of experiments, and multidisciplinary design frameworks.

### OpenMDAO / pyDOE
High-performance Python platform for systems analysis and multidisciplinary optimization (OpenMDAO); design-of-experiments library (pyDOE).

- https://github.com/OpenMDAO/OpenMDAO ![](https://shvyac.github.io/b/OpenMDAO/OpenMDAO.svg)
- https://github.com/pydoe/pydoe ![](https://shvyac.github.io/b/pydoe/pydoe.svg)

### CasADi / YALMIP
Symbolic framework for numeric optimization with automatic differentiation (CasADi); MATLAB toolbox for optimization modeling (YALMIP).

- https://github.com/casadi/casadi ![](https://shvyac.github.io/b/casadi/casadi.svg)
- https://github.com/yalmip/YALMIP ![](https://shvyac.github.io/b/yalmip/YALMIP.svg)

---

## MBD

Multibody dynamics and motion simulation.

### MBDyn / Project Chrono / Simbody / EXUDYN
General-purpose MBD (MBDyn); multiphysics vehicles/robots/granular (Chrono); articulated biomechanics (Simbody); Python/C++ flexible MBD (EXUDYN).

- https://www.mbdyn.org/ — https://public.gitlab.polimi.it/DAER/mbdyn
- https://projectchrono.org/ — https://github.com/projectchrono/chrono ![](https://shvyac.github.io/b/projectchrono/chrono.svg)
- https://github.com/simbody/simbody ![](https://shvyac.github.io/b/simbody/simbody.svg)
- https://github.com/jgerstmayr/EXUDYN ![](https://shvyac.github.io/b/jgerstmayr/EXUDYN.svg)

### OpenSim / Pinocchio
Musculoskeletal dynamics (OpenSim); fast rigid-body dynamics for robotics (Pinocchio).

- https://opensim.stanford.edu/ — https://github.com/opensim-org
- https://github.com/stack-of-tasks/pinocchio ![](https://shvyac.github.io/b/stack-of-tasks/pinocchio.svg)

---

## Test-Analysis Correlation (TAC)

Tools for correlating CAE results with physical tests — measurement data, experimental modal analysis, and model updating.

### Test & simulation data management

#### asammdf
Fast Python reader/writer/GUI for ASAM MDF/MF4 measurement files (automotive/aerospace rigs, CAN/LIN).

- https://github.com/danielhrisca/asammdf ![](https://shvyac.github.io/b/danielhrisca/asammdf.svg)
- https://asammdf.readthedocs.io/

#### MDSplus
Hierarchical experiment/simulation data trees; originated in fusion research, used broadly for correlating sim vs. test.

- https://mdsplus.org/
- https://github.com/MDSplus/mdsplus ![](https://shvyac.github.io/b/MDSplus/mdsplus.svg)

#### openMDM / odsbox
Eclipse ASAM ODS measurement data management (openMDM); Python ODS REST wrapper (odsbox).

- https://openmdm.org/
- https://github.com/peak-solution/odsbox ![](https://shvyac.github.io/b/peak-solution/odsbox.svg)

#### SciDataTool
Unified scientific field storage/postprocessing (time/space/frequency) for comparing sim vs. test signals.

- https://github.com/Eomys/SciDataTool ![](https://shvyac.github.io/b/Eomys/SciDataTool.svg)

### Experimental modal analysis (EMA / OMA)

#### pyEMA / sdypy-EMA / pyOMA2 / OpenModal
Modal parameter extraction from FRFs (LSCF/LSFD); SDyPy successor; output-only OMA (SSI/FDD); full-GUI EMA suite.

- https://github.com/ladisk/pyEMA ![](https://shvyac.github.io/b/ladisk/pyEMA.svg)
- https://github.com/sdypy/sdypy-EMA ![](https://shvyac.github.io/b/sdypy/sdypy-EMA.svg)
- https://github.com/dagghe/pyOMA2 ![](https://shvyac.github.io/b/dagghe/pyOMA2.svg)
- https://www.openmodal.com/ — https://github.com/openmodal/OpenModal ![](https://shvyac.github.io/b/openmodal/OpenModal.svg)

#### pyFRF / pyUFF
FRF estimators (H1/H2/Hv) from time signals; UFF Dataset 58/55/2411/2412 I/O for CAT ↔ CAE interchange.

- https://github.com/ladisk/pyFRF ![](https://shvyac.github.io/b/ladisk/pyFRF.svg)
- https://github.com/ladisk/pyuff ![](https://shvyac.github.io/b/ladisk/pyuff.svg)

### Correlation metrics & model updating

#### SDynPy / SMAC
Sandia structural dynamics Python (MAC/COMAC, FRF, curve-fitting); MATLAB modal curve-fitter (SMAC).

- https://sandialabs.github.io/sdynpy/ — https://github.com/sandialabs/sdynpy ![](https://shvyac.github.io/b/sandialabs/sdynpy.svg)
- https://github.com/sandialabs/SMAC ![](https://shvyac.github.io/b/sandialabs/SMAC.svg)

#### pyFBS
Frequency-Based Substructuring and Transfer Path Analysis — couple measured FRFs with FEA components.

- https://pyfbs.readthedocs.io/
- https://gitlab.com/pyFBS/pyFBS

#### Dakota / PyDynamic
Sandia optimization/UQ/model calibration toolkit; PTB/NPL dynamic measurement uncertainty propagation.

- https://dakota.sandia.gov/ — https://github.com/snl-dakota/dakota ![](https://shvyac.github.io/b/snl-dakota/dakota.svg)
- https://pydynamic.readthedocs.io/ — https://github.com/PTBresearch/PyDynamic ![](https://shvyac.github.io/b/PTBresearch/PyDynamic.svg)

### Domain-specific validation

#### ROSS / OpenFAST / FEBio
Rotordynamics FEM with measured-response comparison (ROSS); NLR (formerly NREL) wind-turbine aero-servo-elastic validation (OpenFAST); biomechanics V&V (FEBio).

- https://ross.readthedocs.io/ — https://github.com/petrobras/ross ![](https://shvyac.github.io/b/petrobras/ross.svg)
- https://openfast.readthedocs.io/ — https://github.com/OpenFAST/openfast ![](https://shvyac.github.io/b/OpenFAST/openfast.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)

---

## CAM / CNC

Toolpath generation and machine control, from CAD model to machined part.

### OpenCAMLib
C++ library of computer-aided manufacturing algorithms for 3D milling toolpaths.

- https://github.com/aewallin/opencamlib ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/aewallin/opencamlib.svg)

### Kiri:Moto (Grid.Space)
Browser-based slicer and CAM for 3D printing, CNC milling and laser cutting; developed in the grid-apps repository together with the Mesh:Tool mesh editor.

- https://github.com/GridSpace/grid-apps ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GridSpace/grid-apps.svg)

### LinuxCNC
Open-source control software for CNC machines: milling machines, lathes, plasma and laser cutters, robot arms, hexapods and more.

- https://github.com/LinuxCNC/linuxcnc ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LinuxCNC/linuxcnc.svg)

### Universal G-Code Sender
Java-based cross-platform G-code sender with visualization, for GRBL, TinyG, g2core and Smoothieware controllers.

- https://universalgcodesender.com/ — https://github.com/winder/Universal-G-Code-Sender ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/winder/Universal-G-Code-Sender.svg)

### CAMotics
Open-source 3-axis CNC G-code simulator (GPL-2.0-or-later) that shows the material removal of a toolpath before cutting.

- https://camotics.org/ — https://github.com/CauldronDevelopmentLLC/CAMotics ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/CauldronDevelopmentLLC/CAMotics.svg)

### dxf2gcode
DXF to G-code converter for CNC machines (GPL-3.0).

- https://github.com/dxf2gcode/dxf2gcode ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/dxf2gcode/dxf2gcode.svg)

### deepnest-next
Community-maintained open-source nesting application (MIT) for laser cutters, plasma cutters and other CNC machines.

- https://www.deepnest.net/ — https://github.com/deepnest-next/deepnest ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/deepnest-next/deepnest.svg)

### LaserWeb
Browser-based LaserWeb / CNCWeb for controlling laser cutters and similar CNC machines (AGPL-3.0).

- https://github.com/LaserWeb/LaserWeb4 ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LaserWeb/LaserWeb4.svg)

### FluidNC
Motion-control firmware for CNC machines (GPL-3.0), a successor to Grbl aimed at ESP32 controllers.

- https://github.com/bdring/FluidNC ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/bdring/FluidNC.svg)

### grblHAL
Embedded CNC G-code interpreter and motion controller (GPL-3.0), a portable continuation of Grbl for 32-bit controllers.

- https://github.com/grblHAL/core ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/grblHAL/core.svg)

### CNCjs
Web-based interface for CNC controllers running Grbl, Marlin, Smoothieware or TinyG (MIT).

- https://cnc.js.org/ — https://github.com/cncjs/cncjs ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cncjs/cncjs.svg)

### bCNC
GRBL CNC command sender, autoleveller and G-code editor (GPL-2.0).

- https://github.com/vlachoudis/bCNC ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/vlachoudis/bCNC.svg)

### Candle
GRBL controller application with a G-code visualizer, written in Qt (GPL-3.0).

- https://github.com/Denvi/Candle ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Denvi/Candle.svg)

### MetalAbout
Free online engineering calculators for metalworking (metal weight, beam deflection, press brake tonnage, welding cost) plus browser-based STL and DXF viewers. No signup.

- https://www.metalabout.net

### Commercial CAM (reference)
Commercial CAM packages, listed for interoperability context.

- https://www.mastercam.com/ — Mastercam
- https://www.solidcam.com/ — SolidCAM

---

## Editors & syntax highlighting

Editor plugins for solver input files.

### Vim
Plugins and lexers for LS-DYNA, Abaqus, and RADIOSS input files.

- https://github.com/gradzikb/vim-lsdyna ![](https://shvyac.github.io/b/gradzikb/vim-lsdyna.svg)
- https://github.com/tbhartman/vim-lexer-lsdyna ![](https://shvyac.github.io/b/tbhartman/vim-lexer-lsdyna.svg)
- https://github.com/gradzikb/vim-abaqus ![](https://shvyac.github.io/b/gradzikb/vim-abaqus.svg)
- https://github.com/gradzikb/vim-radioss ![](https://shvyac.github.io/b/gradzikb/vim-radioss.svg)

### Sublime Text
Syntax highlighting for LS-DYNA and Abaqus.

- https://github.com/bendeaton/LS-DYNA-Sublime ![](https://shvyac.github.io/b/bendeaton/LS-DYNA-Sublime.svg)
- https://github.com/bendeaton/Abaqus-Sublime ![](https://shvyac.github.io/b/bendeaton/Abaqus-Sublime.svg)

---

## Learning & standards

Intro paths and durable references (prefer official docs over random tutorials).

### Suggested open-source workflow
1. **CAD** — FreeCAD or CadQuery/build123d → export **STEP**
2. **Mesh** — Gmsh (or FreeCAD FEM / PrePoMax / SALOME)
3. **FEA** — CalculiX (PrePoMax/FreeCAD) or FEniCSx / Code_Aster
4. **CFD** — OpenFOAM (optionally FreeCAD CfdOF)
5. **Post** — ParaView

### Docs & community
- https://wiki.freecad.org/ — FreeCAD documentation
- https://www.dhondt.de/ — CalculiX manuals
- https://www.openfoam.com/documentation/overview — OpenFOAM docs
- https://gmsh.info/doc/texinfo/gmsh.html — Gmsh reference
- https://fenicsproject.org/documentation/ — FEniCS docs
- https://calculix.discourse.group/ — CalculiX community forum

### Standards bodies
- https://www.iso.org/committee/54158.html — ISO/TC 184/SC 4 (industrial data, STEP)
- https://www.asam.net/ — ASAM (MDF, ODS, and related test-data standards)
- https://www.nafems.org/ — NAFEMS (engineering simulation community / best practices)

---

## Related lists

- https://github.com/shvyac/awesome-meshless-cae ![](https://shvyac.github.io/b/shvyac/awesome-meshless-cae.svg) — meshless / mesh-free CAE tools (SPH, MPS, LBM, MPM, peridynamics, IGA, AI surrogates)
- https://github.com/qd-cae/awesome-CAE ![](https://shvyac.github.io/b/qd-cae/awesome-CAE.svg) — CAE frameworks, libraries and software (Abaqus / Nastran / LS-DYNA scripting)
- https://github.com/mlightcad/awesome-cad ![](https://shvyac.github.io/b/mlightcad/awesome-cad.svg) — open-source CAD software & libraries
- https://github.com/kimimgo/awesome-ai-cae ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) — AI-callable CAE/CAD tooling
- https://awesome.re/ — Awesome manifesto

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
