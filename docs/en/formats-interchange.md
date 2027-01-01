# Formats & interchange

[← Back to README](../../README.md)

Durable exchange formats between CAD, CAM, and CAE tools.

## STEP (ISO 10303)
Primary industrial 3D CAD exchange (AP203 / AP214 / AP242). Prefer STEP over STL when you need editable B-Rep for FEA/CFD prep.

- https://www.iso.org/standard/84667.html — ISO 10303 overview / AP242 family
- https://www.cax-if.org/ — CAX Interoperability Forum (recommended practices)
- https://dev.opencascade.org/doc/overview/html/occt_user_guides__step.html — OCCT STEP guide
- https://github.com/maodiehaqi/sw2step ![](https://shvyac.github.io/b/maodiehaqi/sw2step.svg) — zero-SolidWorks offline batch converter for SolidWorks `.SLDASM`/`.SLDPRT` folders & ZIPs to exact B-Rep STEP (AP214), 3MF, and STL with pre-flight reference check and BOM CSV export (Apache 2.0, Python / Windows `.exe`)

## IGES
Legacy surface/wireframe exchange (still common in older pipelines). Prefer STEP for new work when possible.

- https://www.nist.gov/publications/initial-graphics-exchange-specification-iges-version-50 — NIST IGES 5.0 reference

## Mesh / viz formats
- STL / OBJ — tessellated geometry (3D printing, many CFD walls)
- glTF / GLB — modern web/runtime 3D
- VTK / VTU — CAE results (ParaView)
- DXF / DWG — 2D drafting interchange

## DWG / DXF in the browser
- https://github.com/mlightcad/cad-viewer ![](https://shvyac.github.io/b/mlightcad/cad-viewer.svg) — fully client-side DXF/DWG viewer and editor (Three.js/WebGL, no backend)
- https://github.com/truedraftcad/truedraft-cad ![](https://shvyac.github.io/b/truedraftcad/truedraft-cad.svg) — open-source (AGPL-3.0) browser 2D/3D architectural floor plan CAD with layered AutoCAD R12 DXF import/export, vector PDF blueprints, and watertight FDM STL export (https://www.truedraftcad.com/)

## DWG / DXF command line
- https://github.com/Archee-Studio/cadaver ![](https://shvyac.github.io/b/Archee-Studio/cadaver.svg) — headless CLI that reads, edits and converts DWG/DXF and renders PNG, SVG and PDF; no CAD program needed (MPL-2.0, research preview, macOS/Linux)

## UFF / MDF (test ↔ CAE)
- UFF Dataset 58/55 — modal/FRF interchange (see pyUFF under TAC)
- ASAM MDF/MF4 — measurement logs (see asammdf under TAC)

## cadmpeg
Open-source (Apache-2.0) CLI and Rust library that inspects and converts native CAD files (SolidWorks, Fusion 360, Inventor, CATIA, Creo, NX, Rhino, FreeCAD …) to STEP via a neutral IR — clean-room, no vendor SDKs. Support level varies per format.

- https://github.com/cadmpeg/cadmpeg ![](https://shvyac.github.io/b/cadmpeg/cadmpeg.svg)
