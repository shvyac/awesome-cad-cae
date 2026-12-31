# メッシュと可視化

[← README.ja.md に戻る](../../README.ja.md)

FEA/CFD 向けの形状メッシングと結果のポスト処理。

## Gmsh
組み込み CAD（OCCT 任意）とポストプロセッサを持つオープンソース 3D FE メッシュ生成器。スクリプト可能な `.geo` ワークフローと STEP 取り込み。

- https://gmsh.info/
- https://gitlab.onelab.info/gmsh/gmsh

## Netgen / NGSolve
自動四面体メッシング（PrePoMax 内部でも使用）と NGSolve FEM プラットフォーム。

- https://ngsolve.org/
- https://github.com/NGSolve/netgen ![](https://shvyac.github.io/b/NGSolve/netgen.svg)

## SALOME
オープンソースのプリ／ポストプラットフォーム：CAD、メッシング（ヘキサ含む）、Code_Aster 他ソルバとの連携。

- https://www.salome-platform.org/

## ParaView
VTK／OpenFOAM／FEA 結果向けの事実上標準のオープンソース科学可視化。Python スクリプトと大規模データパイプライン。現行リリース系列は 6.1.x。

- https://www.paraview.org/
- https://www.kitware.com/paraview-6-1-0-release-notes/ — 6.1 リリースノート
- https://github.com/Kitware/ParaView ![](https://shvyac.github.io/b/Kitware/ParaView.svg)

## VTK
ParaView や多くの CAE ビューアの基盤となる Visualization Toolkit。

- https://vtk.org/
- https://github.com/Kitware/VTK ![](https://shvyac.github.io/b/Kitware/VTK.svg)

## PyVista / pygmsh / meshzoo
VTK と Gmsh の Python 層：3D プロットとメッシュ解析を簡潔に行う PyVista、Python から Gmsh を操作する pygmsh、標準的な領域向けの簡易メッシュ集 meshzoo。

- https://github.com/pyvista/pyvista ![](https://shvyac.github.io/b/pyvista/pyvista.svg)
- https://github.com/nschloe/pygmsh ![](https://shvyac.github.io/b/nschloe/pygmsh.svg)
- https://github.com/meshpro/meshzoo ![](https://shvyac.github.io/b/meshpro/meshzoo.svg)

## meshio
Gmsh、VTK/VTU、Abaqus、Nastran、Exodus、XDMF など多数のメッシュ形式を読み書きする Python ライブラリと CLI（`meshio convert`）。

- https://github.com/nschloe/meshio ![](https://shvyac.github.io/b/nschloe/meshio.svg)

## MeshPy / PyMesh / smesh
Python 向けの三角形／四面体メッシュ生成（MeshPy）、ジオメトリ処理ライブラリ（PyMesh）、OpenCascade ベースのメッシュフレームワーク（smesh）。

- https://mathema.tician.de/software/meshpy
- http://pymesh.readthedocs.io/en/latest
- https://github.com/tpaviot/smesh ![](https://shvyac.github.io/b/tpaviot/smesh.svg)

## Robust-Hexahedral-Re-Meshing / gridder
ヘキサ再メッシュ向けの構造単純化；ロスアラモス国立研究所による、2D/3D 直交格子を作る簡易の対話型グリッド生成ツール。

- https://github.com/gaoxifeng/Robust-Hexahedral-Re-Meshing ![](https://shvyac.github.io/b/gaoxifeng/Robust-Hexahedral-Re-Meshing.svg)
- https://github.com/lanl/gridder ![](https://shvyac.github.io/b/lanl/gridder.svg)

## IsoSurfaceExtraction / glue
規則ボクセル格子からの等値面抽出；複数ファイルにまたがる科学データセットの可視化を連携。

- https://github.com/mkazhdan/IsoSurfaceExtraction ![](https://shvyac.github.io/b/mkazhdan/IsoSurfaceExtraction.svg)
- https://github.com/glue-viz/glue ![](https://shvyac.github.io/b/glue-viz/glue.svg)

## SciBlend
科学可視化向け Blender アドオン群。VTK/VTU や OpenFOAM などの CAE 結果を Blender に取り込み、CFD/FEA データをフォトリアルにレンダリング・アニメーション化。

- https://github.com/SciBlend/SciBlend ![](https://shvyac.github.io/b/SciBlend/SciBlend.svg)
