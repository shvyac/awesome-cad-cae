# CAD カーネルとスクリプト

[← README.ja.md に戻る](../../README.ja.md)

FreeCAD、CadQuery、多くの CAE プリプロセッサの下で使われる幾何カーネルと、Python／スクリプト可能なモデリング層。

## Open CASCADE Technology (OCCT)
オープンソースの B-Rep カーネル：ソリッド／サーフェス、ブーリアン、フィレット、STEP/IGES/BREP 交換、可視化。FreeCAD、CadQuery、build123d、PrePoMax の CAD 取り込みを支える。

- https://dev.opencascade.org/
- https://occt3d.com/
- https://github.com/Open-Cascade-SAS/OCCT ![](https://shvyac.github.io/b/Open-Cascade-SAS/OCCT.svg)

## CadQuery
OCCT 上の Python パラメトリック CAD — 流暢な API、STEP/STL/AMF/3MF 出力、ヘッドレス向け CQGI。

- https://cadquery.readthedocs.io/
- https://github.com/CadQuery/cadquery ![](https://shvyac.github.io/b/CadQuery/cadquery.svg)

## build123d
コンテキストマネージャ（`with`）API を持つ OCCT 上の Python BREP モデリング。CadQuery の進化系と評されることが多い。

- https://build123d.readthedocs.io/
- https://github.com/build123d/build123d ![](https://shvyac.github.io/b/build123d/build123d.svg)

## pythonocc / OCP
OCCT への Python バインディング（CadQuery／build123d が使うのは OCP）。

- https://github.com/tpaviot/pythonocc-core ![](https://shvyac.github.io/b/tpaviot/pythonocc-core.svg)
- https://github.com/CadQuery/OCP ![](https://shvyac.github.io/b/CadQuery/OCP.svg)

## Manifold
メッシュ（三角形）ベースのロバストな幾何ライブラリ。高速・確実なブーリアン演算で、OpenSCAD の Manifold バックエンドや Blender の Manifold ブーリアンソルバで採用。C++ / Python / JS(WASM) バインディング。

- https://manifoldcad.org/
- https://github.com/elalish/manifold ![](https://shvyac.github.io/b/elalish/manifold.svg)

## Truck
RICOS（日本）による Rust 製 B-Rep CAD カーネル。NURBS / トポロジー / メッシュ化 / WebGPU 描画をモジュール単位で提供。

- https://github.com/ricosjp/truck ![](https://shvyac.github.io/b/ricosjp/truck.svg)

## Arc
機械部品を記述するテキスト言語（Rust、Apache-2.0、初期段階）。形状・はめあい・ルールを 1 つのファイルに書き、コンパイラが検査して図面（PDF/DXF/DWG）、STEP、STL、部品表を出力する。CLI と MCP サーバー付き。

- https://github.com/Archee-Studio/arc ![](https://shvyac.github.io/b/Archee-Studio/arc.svg)

## 歯車設計（FreeCAD Gears / py_gearworks / cq_gears）
パラメトリックな歯車生成ツール。インボリュート、サイクロイド、かさ歯車、ウォーム、タイミングギアに対応する FreeCAD ワークベンチ（FreeCAD Gears）、build123d で正確な歯車と歯車対を作る py_gearworks、CadQuery で平・はすば・かさ歯車、ラック、遊星歯車を作る cq_gears（2024 年 12 月以降更新なし）。

- https://github.com/looooo/freecad.gears ![](https://shvyac.github.io/b/looooo/freecad.gears.svg)
- https://github.com/GarryBGoode/py_gearworks ![](https://shvyac.github.io/b/GarryBGoode/py_gearworks.svg)
- https://github.com/meadiode/cq_gears ![](https://shvyac.github.io/b/meadiode/cq_gears.svg)
