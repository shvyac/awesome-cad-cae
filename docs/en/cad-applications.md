# CAD applications

[← Back to README](../../README.md)

Desktop and web CAD for 2D/3D mechanical design, parametric modeling, and scripting.

## FreeCAD
Parametric 3D CAD/CAE — Part Design, TechDraw, Assembly, FEM (CalculiX), CAM (formerly Path), and a large workbench ecosystem. Strong STEP/IGES support via OCCT. Version 1.1 (Mar 2026) added transparent previews, interactive fillet/chamfer draggers, and a new CAM tool library.

- https://www.freecad.org/
- https://blog.freecad.org/2026/03/25/freecad-version-1-1-released/ — 1.1 release notes
- https://github.com/FreeCAD/FreeCAD ![](https://shvyac.github.io/b/FreeCAD/FreeCAD.svg)
- https://wiki.freecad.org/

## SolveSpace
Lightweight parametric 2D/3D CAD with constraint solver; exports STEP/STL. Good for mechanisms and quick parts.

- https://solvespace.com/
- https://github.com/solvespace/solvespace ![](https://shvyac.github.io/b/solvespace/solvespace.svg)

## Dune 3D
Parametric 3D CAD from the author of Horizon EDA — SolveSpace constraint solver + OCCT kernel, STEP import/export. Handy for enclosures and parts around PCBs.

- https://dune3d.org/
- https://github.com/dune3d/dune3d ![](https://shvyac.github.io/b/dune3d/dune3d.svg)

## OpenSCAD / ImplicitCAD / OpenJSCAD
Code-first solid modeling (CSG). OpenSCAD is the widely used baseline; ImplicitCAD and OpenJSCAD are functional / JS alternatives.

- https://openscad.org/ — https://github.com/openscad/openscad ![](https://shvyac.github.io/b/openscad/openscad.svg)
- https://implicitcad.org/ — https://github.com/Haskell-Things/ImplicitCAD ![](https://shvyac.github.io/b/Haskell-Things/ImplicitCAD.svg)
- https://openjscad.xyz/ — https://github.com/jscad/OpenJSCAD.org ![](https://shvyac.github.io/b/jscad/OpenJSCAD.org.svg)

## LibreCAD / QCAD
2D CAD focused on DXF drafting.

- https://librecad.org/ — https://github.com/LibreCAD/LibreCAD ![](https://shvyac.github.io/b/LibreCAD/LibreCAD.svg)
- https://qcad.org/en/ — https://github.com/qcad/qcad ![](https://shvyac.github.io/b/qcad/qcad.svg)

## CADCraft
Open-source (Apache-2.0), clean-room 2D/3D CAD in pure Rust by the ArtCraft team, mostly 2D drafting today: reads DXF (R12–2018) and DWG (R13–2018), writes R2000, exports SVG/PNG/PDF, AutoLISP, and a built-in MCP server for agent control. macOS, Windows, Linux, FreeBSD and browser (WebAssembly); early development.

- https://github.com/storytold/cadcraft ![](https://shvyac.github.io/b/storytold/cadcraft.svg)

## OpenCAD Studio
Rust-based 2D/3D CAD with native DWG/DXF read/write and GPU-accelerated rendering — a young, fast-growing open-source AutoCAD-style drafting app.

- https://github.com/HakanSeven12/OpenCADStudio ![](https://shvyac.github.io/b/HakanSeven12/OpenCADStudio.svg)

## SolidCraft
Open-source parametric 3D CAD in pure Rust — sketch, constrain and extrude with a feature timeline that rebuilds when a parameter changes. Runs on desktop and in the browser (WebAssembly), reads/writes STEP, has a plugin ecosystem, and exposes a built-in MCP server (`solidcraft-cli mcp`) so AI agents can model with it.

- https://solidcraft.io/ — https://docs.solidcraft.io/
- https://github.com/tangency-labs/solidcraft ![](https://shvyac.github.io/b/tangency-labs/solidcraft.svg)

## openSolid
Desktop parametric CAD prototype for macOS, Windows and Linux. Build parts from sketches, edit the feature tree and generate engineering drawings. A built-in MCP server and Python SDK support automation, and OCCT handles STEP and IGES exchange.

- https://github.com/winterlzd/openSolid ![](https://shvyac.github.io/b/winterlzd/openSolid.svg)

## MitCad
Open-source (MIT) parametric desktop CAD for Windows, Linux and macOS — sketch constraints, a feature timeline, assemblies with joints, 3D-print slicer hand-off, a built-in MCP server, and import of FreeCAD, Fusion 360 (.f3d), Inventor (.ipt), DWG, IFC and Rhino files with their history.

- https://mitcad.org/ — https://github.com/mitcad/Mitcad ![](https://shvyac.github.io/b/mitcad/Mitcad.svg)

## BRL-CAD
Cross-platform combinatorial solid modeling with interactive 3D editor and ray tracer; long history in military/engineering CAD.

- https://brlcad.org/
- https://github.com/BRL-CAD/brlcad ![](https://shvyac.github.io/b/BRL-CAD/brlcad.svg)

## LeoCAD / CAD Sketcher / jsketcher / Fornjot / LoriCAD
Niche or experimental CAD: LEGO CAD, Blender constraint sketcher, browser CAD, Rust B-Rep kernel experiment (Fornjot — shut down, repo archived), Rust 2D CAD (LoriCAD, formerly OpenDraft).

- https://www.leocad.org/ — https://github.com/leozide/leocad ![](https://shvyac.github.io/b/leozide/leocad.svg)
- https://www.cadsketcher.com/ — https://github.com/hlorus/CAD_Sketcher ![](https://shvyac.github.io/b/hlorus/CAD_Sketcher.svg)
- https://web-cad.org/ — https://github.com/xibyte/jsketcher ![](https://shvyac.github.io/b/xibyte/jsketcher.svg)
- https://www.fornjot.app/ — https://github.com/hannobraun/fornjot ![](https://shvyac.github.io/b/hannobraun/fornjot.svg) (archived)
- https://github.com/OpenEngineeringSoftware/LoriCAD ![](https://shvyac.github.io/b/OpenEngineeringSoftware/LoriCAD.svg)

## CADground
Open-source (GPL-3.0-only) local browser workspace for inspecting real-world scans and reconstructing editable CAD. Agents navigate a virtual camera, take measurements and edit geometry through MCP; exports STEP, STL and GLB.

- https://github.com/flatlogic/cadground ![](https://shvyac.github.io/b/flatlogic/cadground.svg)

## CodeToCAD
Python scripting framework aimed at driving CAD/FEA tools from one API surface.

- https://github.com/CodeToCAD/CodeToCAD ![](https://shvyac.github.io/b/CodeToCAD/CodeToCAD.svg)

## Zoo Design Studio (KCL)
Code-and-GUI mechanical CAD using the KCL modeling language and a GPU-accelerated cloud geometry engine, with ML-assisted text-to-CAD. App is open source; the geometry engine is proprietary.

- https://zoo.dev/
- https://zoo.dev/docs/kcl
- https://github.com/KittyCAD/modeling-app ![](https://shvyac.github.io/b/KittyCAD/modeling-app.svg)

## CADAM
Open-source text-to-CAD web app from Adam (YC W25): describe a part in natural language, get a parametric OpenSCAD model rendered in the browser (WASM) with adjustable sliders; exports STL/SCAD.

- https://adam.new/opensource
- https://github.com/Adam-CAD/CADAM ![](https://shvyac.github.io/b/Adam-CAD/CADAM.svg)

## text-to-cad
MIT-licensed CAD skill/plugin library for AI coding agents (Claude Code, Codex, Cursor, Gemini, Copilot, and more). The agent writes build123d (OCCT) Python scripts that build STEP / STL / 3MF / GLB models, with a live CAD viewer and a one-line install. Extra skills cover DFM / DfAM checks, dimensioned engineering-drawing PDFs, DXF, URDF / SRDF / SDF robot files, G-code slicing (OrcaSlicer), and fabrication-service checks (SendCutSend, Bambu Lab).

- https://www.texttocad.dev/
- https://github.com/earthtojake/text-to-cad ![](https://shvyac.github.io/b/earthtojake/text-to-cad.svg)

## outprinted
AGPL-3.0 local-first parametric CAD desktop app and MCP server for 3D printing (macOS, Windows, Linux). Coding agents write editable `build123d` (OCCT) Python scripts; features include printability checks, local MuJoCo physics and linear-elastic FEA (Labs beta), OrcaSlicer slicing, and STEP / STL / 3MF / GLB export.

- https://outprinted.com
- https://github.com/outprinted/outprinted ![](https://shvyac.github.io/b/outprinted/outprinted.svg)

## itwalks
MIT-licensed skill for AI coding agents that design small legged robots, with a complete 3D-printable robot dog as one parametric Python model (solids by Manifold). After a change it checks collisions over the joint travel, assembly paths and part strength (finite elements), searches the gait in MuJoCo, and writes STL, URDF, MJCF, parts list and build guide.

- https://abdumutalipabay0.github.io/itwalks/
- https://github.com/abdumutalipabay0/itwalks ![](https://shvyac.github.io/b/abdumutalipabay0/itwalks.svg)

## DESIGN:OS 3D Blender
Free, source-available (PolyForm Shield 1.0.0) MCP server and skill for AI coding agents to model, render and check mechanical parts in Blender 5.2. Exports STL and glTF.

- https://jangtrinh.github.io/design-os-3d-blender/
- https://github.com/jangtrinh/design-os-3d-blender ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/jangtrinh/design-os-3d-blender.svg)

## SOMA
GPL-3.0 desktop app for designing parametric 3D models in CadQuery together with the coding agent of your choice (Claude Code, Codex, OpenCode and more).

- https://somacad.app/
- https://github.com/Kai-Jungsthoefel/SOMA ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Kai-Jungsthoefel/SOMA.svg)

## Open Maker
AGPL-3.0 free, open-source AI text-to-CAD for 3D printing on your own Mac or Windows PC, driven by Claude Code, Codex or Cursor; build123d-based.

- https://open-maker.app
- https://github.com/afterlight-engineering/open-maker ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/afterlight-engineering/open-maker.svg)

## FreeCAD Robust MCP Server
Apache-2.0 MCP server plus MCP Bridge workbench/addon that lets AI assistants drive FreeCAD.

- https://spkane.github.io/freecad-addon-robust-mcp-server/
- https://github.com/spkane/freecad-addon-robust-mcp-server ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/spkane/freecad-addon-robust-mcp-server.svg)

## Commercial CAD (reference)
Widely used commercial MCAD; useful for interoperability context (STEP exchange, learning materials).

- https://www.autodesk.com/products/fusion-360 — Autodesk Fusion (includes electronics successor to EAGLE)
- https://www.solidworks.com/ — SOLIDWORKS
- https://www.onshape.com/ — Onshape (browser-native)
- https://www.ptc.com/en/products/creo — Creo
- https://www.siemens.com/global/en/products/software/nx.html — Siemens NX
- https://www.cadprops.com/desktop/ — CADProps Viewer (Windows viewer and B-Rep measurement tool that reads SLDPRT/SLDASM, CATPart/CATProduct, NX, Creo, Inventor, Solid Edge, STEP, IGES, STL, DXF and G-code)
