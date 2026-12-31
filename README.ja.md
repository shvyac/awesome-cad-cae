# awesome-cad-cam-cae（日本語）— CAD / CAM / CAE

[English README](README.md)

機械設計・加工（CAM / CNC）・シミュレーション・EDA・フォーマット・オープンソースツールチェーンなど、CAD / CAM / CAE に役立つリソース集。エンジニアとメイカー向け。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [CAD アプリケーション](#cad-アプリケーション)
- [CAD カーネルとスクリプト](#cad-カーネルとスクリプト)
- [フォーマットと交換](#フォーマットと交換)
- [EDA](#eda)
- [メッシュと可視化](#メッシュと可視化)
- [CAE / FEA](#cae--fea)
- [商用ソルバのスクリプトと入出力](#商用ソルバのスクリプトと入出力)
- [CFD](#cfd)
- [トポロジー最適化](#トポロジー最適化)
- [最適化と実験計画法（DOE）](#最適化と実験計画法doe)
- [MBD](#mbd)
- [試験と解析の相関（TAC）](#試験と解析の相関tac)
- [CAM / CNC](#cam--cnc)
- [エディタとシンタックスハイライト](#エディタとシンタックスハイライト)
- [学習と規格](#学習と規格)
- [関連リスト](#関連リスト)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## CAD アプリケーション

2D/3D 機械設計、パラメトリックモデリング、スクリプト向けのデスクトップ／Web CAD。

### FreeCAD
パラメトリック 3D CAD/CAE — Part Design、TechDraw、Assembly、FEM（CalculiX）、CAM（旧 Path）、豊富なワークベンチ群。OCCT 経由で STEP/IGES に強い。バージョン 1.1（2026 年 3 月）で透過プレビュー、フィレット／面取りの対話型ドラッガー、新しい CAM ツールライブラリを追加。

- https://www.freecad.org/
- https://blog.freecad.org/2026/03/25/freecad-version-1-1-released/ — 1.1 リリースノート
- https://github.com/FreeCAD/FreeCAD ![](https://shvyac.github.io/b/FreeCAD/FreeCAD.svg)
- https://wiki.freecad.org/

### SolveSpace
拘束ソルバ付きの軽量パラメトリック 2D/3D CAD。STEP/STL を出力。機構や簡易部品向き。

- https://solvespace.com/
- https://github.com/solvespace/solvespace ![](https://shvyac.github.io/b/solvespace/solvespace.svg)

### Dune 3D
Horizon EDA 作者によるパラメトリック 3D CAD — SolveSpace の拘束ソルバ＋OCCT カーネル、STEP 入出力。基板周りの筐体や部品の設計に便利。

- https://dune3d.org/
- https://github.com/dune3d/dune3d ![](https://shvyac.github.io/b/dune3d/dune3d.svg)

### OpenSCAD / ImplicitCAD / OpenJSCAD
コードファーストのソリッドモデリング（CSG）。OpenSCAD が広く使われる基準線。ImplicitCAD と OpenJSCAD は関数型／JS の代替。

- https://openscad.org/ — https://github.com/openscad/openscad ![](https://shvyac.github.io/b/openscad/openscad.svg)
- https://implicitcad.org/ — https://github.com/Haskell-Things/ImplicitCAD ![](https://shvyac.github.io/b/Haskell-Things/ImplicitCAD.svg)
- https://openjscad.xyz/ — https://github.com/jscad/OpenJSCAD.org ![](https://shvyac.github.io/b/jscad/OpenJSCAD.org.svg)

### LibreCAD / QCAD
DXF 製図に特化した 2D CAD。

- https://librecad.org/ — https://github.com/LibreCAD/LibreCAD ![](https://shvyac.github.io/b/LibreCAD/LibreCAD.svg)
- https://qcad.org/en/ — https://github.com/qcad/qcad ![](https://shvyac.github.io/b/qcad/qcad.svg)

### CADCraft
ArtCraft チームが純 Rust で書いたオープンソース(Apache-2.0)のクリーンルーム実装 2D/3D CAD。現状は 2D 製図が中心で、DXF(R12〜2018)と DWG(R13〜2018)の読み込み、R2000 での保存、SVG/PNG/PDF 書き出し、AutoLISP、エージェント操作用の MCP サーバーを内蔵。macOS・Windows・Linux・FreeBSD とブラウザ(WebAssembly)で動作。開発初期段階。

- https://github.com/storytold/cadcraft ![](https://shvyac.github.io/b/storytold/cadcraft.svg)

### OpenCAD Studio
DWG/DXF のネイティブ読み書きと GPU 加速描画を備えた Rust 製 2D/3D CAD。急成長中の AutoCAD 風オープンソース製図アプリ。

- https://github.com/HakanSeven12/OpenCADStudio ![](https://shvyac.github.io/b/HakanSeven12/OpenCADStudio.svg)

### SolidCraft
純 Rust 製のオープンソース・パラメトリック 3D CAD。スケッチ・拘束・押し出しを行い、パラメータを変えるとフィーチャータイムラインが再構築される。デスクトップとブラウザ（WebAssembly）で動作し、STEP の入出力、プラグインのエコシステム、AI エージェントから操作できる組み込み MCP サーバー（`solidcraft-cli mcp`）を備える。

- https://solidcraft.io/ — https://docs.solidcraft.io/
- https://github.com/tangency-labs/solidcraft ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tangency-labs/solidcraft.svg)

### openSolid
macOS・Windows・Linux 向けのパラメトリック CAD の試作版。スケッチから部品を作成し、フィーチャーツリーを編集して図面を生成できる。内蔵 MCP サーバーと Python SDK による自動化に対応し、STEP・IGES の入出力には OCCT を使用する。

- https://github.com/winterlzd/openSolid ![](https://shvyac.github.io/b/winterlzd/openSolid.svg)

### MitCad
Windows / Linux / macOS 向けのオープンソース（MIT）パラメトリックデスクトップ CAD。拘束スケッチ、フィーチャタイムライン、ジョイント付きアセンブリ、3D プリント用スライサー連携、内蔵 MCP サーバを備え、FreeCAD・Fusion 360（.f3d）・Inventor（.ipt）・DWG・IFC・Rhino ファイルを履歴付きで読み込める。

- https://mitcad.org/ — https://github.com/mitcad/Mitcad ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/mitcad/Mitcad.svg)

### BRL-CAD
対話型 3D エディタとレイトレーサを備えたクロスプラットフォームの組み合わせソリッドモデリング。軍事／工学 CAD での長い歴史。

- https://brlcad.org/
- https://github.com/BRL-CAD/brlcad ![](https://shvyac.github.io/b/BRL-CAD/brlcad.svg)

### LeoCAD / CAD Sketcher / jsketcher / Fornjot / LoriCAD
ニッチ／実験的 CAD：LEGO CAD、Blender 拘束スケッチャ、ブラウザ CAD、Rust B-Rep カーネル実験（Fornjot — プロジェクト終了、リポジトリはアーカイブ済み）、Rust 製 2D CAD（OpenDraft）。

- https://www.leocad.org/ — https://github.com/leozide/leocad ![](https://shvyac.github.io/b/leozide/leocad.svg)
- https://www.cadsketcher.com/ — https://github.com/hlorus/CAD_Sketcher ![](https://shvyac.github.io/b/hlorus/CAD_Sketcher.svg)
- https://web-cad.org/ — https://github.com/xibyte/jsketcher ![](https://shvyac.github.io/b/xibyte/jsketcher.svg)
- https://www.fornjot.app/ — https://github.com/hannobraun/fornjot ![](https://shvyac.github.io/b/hannobraun/fornjot.svg)（アーカイブ済み）
- https://github.com/OpenEngineeringSoftware/LoriCAD ![](https://shvyac.github.io/b/OpenEngineeringSoftware/LoriCAD.svg)

### CodeToCAD
単一の API 面から CAD/FEA ツールを駆動することを目指す Python スクリプトフレームワーク。

- https://github.com/CodeToCAD/CodeToCAD ![](https://shvyac.github.io/b/CodeToCAD/CodeToCAD.svg)

### Zoo Design Studio（KCL）
KCL モデリング言語と GPU 加速クラウド幾何エンジンを使う、コード＋GUI の機械 CAD。ML による Text-to-CAD 支援付き。アプリはオープンソース、幾何エンジンはプロプライエタリ。

- https://zoo.dev/
- https://zoo.dev/docs/kcl
- https://github.com/KittyCAD/modeling-app ![](https://shvyac.github.io/b/KittyCAD/modeling-app.svg)

### CADAM
Adam（YC W25）によるオープンソースの Text-to-CAD Web アプリ。自然言語で部品を記述するとパラメトリックな OpenSCAD モデルを生成し、ブラウザ（WASM）上でスライダー調整・STL/SCAD 出力が可能。

- https://adam.new/opensource
- https://github.com/Adam-CAD/CADAM ![](https://shvyac.github.io/b/Adam-CAD/CADAM.svg)

### text-to-cad
AI コーディングエージェント（Claude Code、Codex、Cursor、Gemini、Copilot など）向けの MIT ライセンス CAD スキル／プラグイン集。エージェントが build123d（OCCT）の Python スクリプトを書き、STEP / STL / 3MF / GLB を生成。ライブ CAD ビューア付きでワンライン導入。追加スキルとして DFM / DfAM チェック、寸法入り製図 PDF、DXF、URDF / SRDF / SDF ロボット記述、G-code スライス（OrcaSlicer）、製造サービス事前チェック（SendCutSend、Bambu Lab）を備える。

- https://www.texttocad.dev/
- https://github.com/earthtojake/text-to-cad ![](https://shvyac.github.io/b/earthtojake/text-to-cad.svg)

### outprinted
3D プリント向けの AGPL-3.0 ローカルファースト・パラメトリック CAD デスクトップアプリ兼 MCP サーバー（macOS、Windows、Linux）。コーディングエージェントが編集可能な `build123d` (OCCT) Python スクリプトを作成。印刷可否のチェック、ローカルでの MuJoCo 物理シミュレーションと線形弾性 FEA（Labs ベータ）、OrcaSlicer によるスライス、STEP / STL / 3MF / GLB エクスポートに対応。

- https://outprinted.com
- https://github.com/outprinted/outprinted ![](https://shvyac.github.io/b/outprinted/outprinted.svg)

### itwalks
小型の歩行ロボットを設計する AI コーディングエージェント向けの MIT ライセンスのスキル。3D プリントできる四足ロボット一式を、1 つのパラメトリックな Python モデル（ソリッド演算は Manifold）として収録。寸法を変えると、関節可動域全体での干渉、組立経路、部品強度（有限要素法）を確認し、MuJoCo で歩容を探索して、STL、URDF、MJCF、部品表、組立手順書を出力する。

- https://abdumutalipabay0.github.io/itwalks/
- https://github.com/abdumutalipabay0/itwalks ![](https://shvyac.github.io/b/abdumutalipabay0/itwalks.svg)

### DESIGN:OS 3D Blender
AI コーディングエージェントが Blender 5.2 で機械部品をモデリング、レンダリング、検査するための無料の MCP サーバーとスキル。ソース公開（PolyForm Shield 1.0.0）。STL と glTF に書き出す。

- https://github.com/jangtrinh/design-os-3d-blender

### 商用 CAD（参考）
広く使われる商用 MCAD。相互運用の文脈（STEP 交換、学習資料）に有用。

- https://www.autodesk.com/products/fusion-360 — Autodesk Fusion（EAGLE 後継のエレクトロニクス機能を含む）
- https://www.solidworks.com/ — SOLIDWORKS
- https://www.onshape.com/ — Onshape（ブラウザネイティブ）
- https://www.ptc.com/en/products/creo — Creo
- https://www.siemens.com/global/en/products/software/nx.html — Siemens NX
- https://www.cadprops.com/desktop/ — CADProps Viewer（Windows 用ビューア・B-Rep 計測ツール。SLDPRT/SLDASM、CATPart/CATProduct、NX、Creo、Inventor、Solid Edge、STEP、IGES、STL、DXF、G-code に対応）

---

## CAD カーネルとスクリプト

FreeCAD、CadQuery、多くの CAE プリプロセッサの下で使われる幾何カーネルと、Python／スクリプト可能なモデリング層。

### Open CASCADE Technology (OCCT)
オープンソースの B-Rep カーネル：ソリッド／サーフェス、ブーリアン、フィレット、STEP/IGES/BREP 交換、可視化。FreeCAD、CadQuery、build123d、PrePoMax の CAD 取り込みを支える。

- https://dev.opencascade.org/
- https://occt3d.com/
- https://github.com/Open-Cascade-SAS/OCCT ![](https://shvyac.github.io/b/Open-Cascade-SAS/OCCT.svg)

### CadQuery
OCCT 上の Python パラメトリック CAD — 流暢な API、STEP/STL/AMF/3MF 出力、ヘッドレス向け CQGI。

- https://cadquery.readthedocs.io/
- https://github.com/CadQuery/cadquery ![](https://shvyac.github.io/b/CadQuery/cadquery.svg)

### build123d
コンテキストマネージャ（`with`）API を持つ OCCT 上の Python BREP モデリング。CadQuery の進化系と評されることが多い。

- https://build123d.readthedocs.io/
- https://github.com/build123d/build123d ![](https://shvyac.github.io/b/build123d/build123d.svg)

### pythonocc / OCP
OCCT への Python バインディング（CadQuery／build123d が使うのは OCP）。

- https://github.com/tpaviot/pythonocc-core ![](https://shvyac.github.io/b/tpaviot/pythonocc-core.svg)
- https://github.com/CadQuery/OCP ![](https://shvyac.github.io/b/CadQuery/OCP.svg)

### Manifold
メッシュ（三角形）ベースのロバストな幾何ライブラリ。高速・確実なブーリアン演算で、OpenSCAD の Manifold バックエンドや Blender の Manifold ブーリアンソルバで採用。C++ / Python / JS(WASM) バインディング。

- https://manifoldcad.org/
- https://github.com/elalish/manifold ![](https://shvyac.github.io/b/elalish/manifold.svg)

### Truck
RICOS（日本）による Rust 製 B-Rep CAD カーネル。NURBS / トポロジー / メッシュ化 / WebGPU 描画をモジュール単位で提供。

- https://github.com/ricosjp/truck ![](https://shvyac.github.io/b/ricosjp/truck.svg)

### 歯車設計（FreeCAD Gears / py_gearworks / cq_gears）
パラメトリックな歯車生成ツール。インボリュート、サイクロイド、かさ歯車、ウォーム、タイミングギアに対応する FreeCAD ワークベンチ（FreeCAD Gears）、build123d で正確な歯車と歯車対を作る py_gearworks、CadQuery で平・はすば・かさ歯車、ラック、遊星歯車を作る cq_gears（2024 年 12 月以降更新なし）。

- https://github.com/looooo/freecad.gears ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/looooo/freecad.gears.svg)
- https://github.com/GarryBGoode/py_gearworks ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GarryBGoode/py_gearworks.svg)
- https://github.com/meadiode/cq_gears ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/meadiode/cq_gears.svg)

---

## フォーマットと交換

CAD、CAM、CAE ツール間の耐久性のある交換フォーマット。

### STEP (ISO 10303)
産業用 3D CAD 交換の主流（AP203 / AP214 / AP242）。FEA/CFD 準備で編集可能な B-Rep が必要なときは STL より STEP を優先。

- https://www.iso.org/standard/84667.html — ISO 10303 overview / AP242 family
- https://www.cax-if.org/ — CAX Interoperability Forum (recommended practices)
- https://dev.opencascade.org/doc/overview/html/occt_user_guides__step.html — OCCT STEP guide

### IGES
レガシーなサーフェス／ワイヤーフレーム交換（古いパイプラインではまだ一般的）。新規作業では可能な限り STEP を優先。

- https://www.nist.gov/publications/initial-graphics-exchange-specification-iges-version-50 — NIST IGES 5.0 reference

### メッシュ／可視化フォーマット
- STL / OBJ — テッセレーション幾何（3D 印刷、多くの CFD 壁面）
- glTF / GLB — 現代的な Web／ランタイム 3D
- VTK / VTU — CAE 結果（ParaView）
- DXF / DWG — 2D 製図の交換

### ブラウザで DWG / DXF
- https://github.com/mlightcad/cad-viewer ![](https://shvyac.github.io/b/mlightcad/cad-viewer.svg) — バックエンド不要、ブラウザだけで動く DXF/DWG ビューア／エディタ（Three.js/WebGL）

### UFF / MDF（試験 ↔ CAE）
- UFF Dataset 58/55 — モード／FRF 交換（TAC の pyUFF を参照）
- ASAM MDF/MF4 — 計測ログ（TAC の asammdf を参照）

### cadmpeg
ネイティブ CAD ファイル（SolidWorks、Fusion 360、Inventor、CATIA、Creo、NX、Rhino、FreeCAD など）を調べ、中立 IR 経由で STEP に変換するオープンソース（Apache-2.0）の CLI／Rust ライブラリ。クリーンルーム方式でベンダー SDK は使わない。対応レベルは形式ごとに異なる。

- https://github.com/cadmpeg/cadmpeg ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cadmpeg/cadmpeg.svg)

---

## EDA

電子設計自動化 — 回路図、PCB レイアウト、関連ツール。

### KiCad
主要のフリー／オープンソース EDA スイート：回路図、PCB、3D ビューア、大きなライブラリ生態系。KiCad 10（2026 年 3 月）でデザインバリアントと高速配線の等長調整が強化。

- https://www.kicad.org/
- https://github.com/KiCad
- https://www.kicad.org/blog/2026/03/Version-10.0.0-Released/ — KiCad 10 リリースノート

### LibrePCB / Horizon EDA
ライブラリワークフローを統合した現代的なオープンソース PCB 設計。

- https://librepcb.org/ — https://github.com/LibrePCB/LibrePCB ![](https://shvyac.github.io/b/LibrePCB/LibrePCB.svg)
- https://horizon-eda.org/ — https://github.com/horizon-eda/horizon ![](https://shvyac.github.io/b/horizon-eda/horizon.svg)

### atopile
コードで回路基板を設計する言語＋ツールチェーン（`.ato`）。モジュール再利用、制約による部品選定、バージョン管理を前提とし、KiCad へレイアウトを出力。

- https://atopile.io/
- https://github.com/atopile/atopile ![](https://shvyac.github.io/b/atopile/atopile.svg)

### Fritzing
ブレッドボードビュー付きのメイカー向け EDA。試作や簡易基板製作に向く。

- https://fritzing.org/
- https://github.com/fritzing/fritzing-app ![](https://shvyac.github.io/b/fritzing/fritzing-app.svg)

### DesignSpark PCB / DipTrace
無料またはフリーミアムの Windows 向け PCB ツール。

- https://www.rs-online.com/designspark/pcb-software
- https://diptrace.com/

### Autodesk Fusion Electronics（EAGLE 後継）
Autodesk EAGLE のアクセスは 2026-06-07 に終了済み。Fusion Electronics（EAGLE の設計／ライブラリをインポート可能）または KiCad へ移行。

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

### レガシー EDA（歴史的）
アーカイブ参照として残す古いフリーウェア。新規プロジェクトでは KiCad / LibrePCB / Horizon を優先。

- http://www.freepcb.com/ — FreePCB（開発はほぼ停止）
- http://pcb.geda-project.org/ — gEDA PCB（歴史的な Unix PCB エディタ系統）

---

## メッシュと可視化

FEA/CFD 向けの形状メッシングと結果のポスト処理。

### Gmsh
組み込み CAD（OCCT 任意）とポストプロセッサを持つオープンソース 3D FE メッシュ生成器。スクリプト可能な `.geo` ワークフローと STEP 取り込み。

- https://gmsh.info/
- https://gitlab.onelab.info/gmsh/gmsh

### Netgen / NGSolve
自動四面体メッシング（PrePoMax 内部でも使用）と NGSolve FEM プラットフォーム。

- https://ngsolve.org/
- https://github.com/NGSolve/netgen ![](https://shvyac.github.io/b/NGSolve/netgen.svg)

### SALOME
オープンソースのプリ／ポストプラットフォーム：CAD、メッシング（ヘキサ含む）、Code_Aster 他ソルバとの連携。

- https://www.salome-platform.org/

### ParaView
VTK／OpenFOAM／FEA 結果向けの事実上標準のオープンソース科学可視化。Python スクリプトと大規模データパイプライン。現行リリース系列は 6.1.x。

- https://www.paraview.org/
- https://www.kitware.com/paraview-6-1-0-release-notes/ — 6.1 リリースノート
- https://github.com/Kitware/ParaView ![](https://shvyac.github.io/b/Kitware/ParaView.svg)

### VTK
ParaView や多くの CAE ビューアの基盤となる Visualization Toolkit。

- https://vtk.org/
- https://github.com/Kitware/VTK ![](https://shvyac.github.io/b/Kitware/VTK.svg)

### PyVista / pygmsh / meshzoo
VTK と Gmsh の Python 層：3D プロットとメッシュ解析を簡潔に行う PyVista、Python から Gmsh を操作する pygmsh、標準的な領域向けの簡易メッシュ集 meshzoo。

- https://github.com/pyvista/pyvista ![](https://shvyac.github.io/b/pyvista/pyvista.svg)
- https://github.com/nschloe/pygmsh ![](https://shvyac.github.io/b/nschloe/pygmsh.svg)
- https://github.com/meshpro/meshzoo ![](https://shvyac.github.io/b/meshpro/meshzoo.svg)

### meshio
Gmsh、VTK/VTU、Abaqus、Nastran、Exodus、XDMF など多数のメッシュ形式を読み書きする Python ライブラリと CLI（`meshio convert`）。

- https://github.com/nschloe/meshio ![](https://shvyac.github.io/b/nschloe/meshio.svg)

### MeshPy / PyMesh / smesh
Python 向けの三角形／四面体メッシュ生成（MeshPy）、ジオメトリ処理ライブラリ（PyMesh）、OpenCascade ベースのメッシュフレームワーク（smesh）。

- https://mathema.tician.de/software/meshpy
- http://pymesh.readthedocs.io/en/latest
- https://github.com/tpaviot/smesh ![](https://shvyac.github.io/b/tpaviot/smesh.svg)

### Robust-Hexahedral-Re-Meshing / gridder
ヘキサ再メッシュ向けの構造単純化；ロスアラモス国立研究所による、2D/3D 直交格子を作る簡易の対話型グリッド生成ツール。

- https://github.com/gaoxifeng/Robust-Hexahedral-Re-Meshing ![](https://shvyac.github.io/b/gaoxifeng/Robust-Hexahedral-Re-Meshing.svg)
- https://github.com/lanl/gridder ![](https://shvyac.github.io/b/lanl/gridder.svg)

### IsoSurfaceExtraction / glue
規則ボクセル格子からの等値面抽出；複数ファイルにまたがる科学データセットの可視化を連携。

- https://github.com/mkazhdan/IsoSurfaceExtraction ![](https://shvyac.github.io/b/mkazhdan/IsoSurfaceExtraction.svg)
- https://github.com/glue-viz/glue ![](https://shvyac.github.io/b/glue-viz/glue.svg)

### SciBlend
科学可視化向け Blender アドオン群。VTK/VTU や OpenFOAM などの CAE 結果を Blender に取り込み、CFD/FEA データをフォトリアルにレンダリング・アニメーション化。

- https://github.com/SciBlend/SciBlend ![](https://shvyac.github.io/b/SciBlend/SciBlend.svg)

---

## CAE / FEA

有限要素およびマルチフィジックスの構造／熱ソルバとフレームワーク。

### CalculiX + PrePoMax
Abaqus 風のオープンソース 3D 構造 FEM（ccx/cgx）。PrePoMax は現代的な Windows GUI のプリ／ポストプロセッサ（OCCT CAD 取り込み、Netgen/Gmsh メッシング）。

- https://www.dhondt.de/ — CalculiX official
- https://github.com/Dhondtguido/CalculiX ![](https://shvyac.github.io/b/Dhondtguido/CalculiX.svg)
- https://github.com/calculix
- https://prepomax.fs.um.si/ — PrePoMax
- https://gitlab.com/MatejB/PrePoMax

### FEniCS / FreeFEM / SfePy
研究やカスタム物理向けに、Python（または DSL）インタフェースが強い PDE/FEM プラットフォーム。

- https://fenicsproject.org/ — https://github.com/FEniCS
- https://freefem.org/ — https://github.com/FreeFem/FreeFem-sources ![](https://shvyac.github.io/b/FreeFem/FreeFem-sources.svg)
- https://sfepy.org/

### AgentFEM
FEniCSx を使ったオープンソースの有限要素解析環境。材料、接触条件、荷重履歴を Python で記述し、人と AI エージェントが同じ解析モデルを編集・実行できます。

- https://github.com/haoming-luo/agentfem ![](https://shvyac.github.io/b/haoming-luo/agentfem.svg)
- https://lab.haoming-luo.com/springback/ — NUMISHEET ’93 の曲げ加工とスプリングバックの解析結果をブラウザで再生

### deal.II / MFEM / MOOSE / libMesh
大規模 C++ FEM ライブラリ（HPC、適応メッシュ、マルチフィジックス）。

- https://dealii.org/
- https://mfem.org/
- https://mooseframework.inl.gov/
- https://libmesh.github.io/ — https://github.com/libMesh/libmesh ![](https://shvyac.github.io/b/libMesh/libmesh.svg)

### Elmer / Code_Aster
オープンなマルチフィジックス FEM（Elmer）と、EDF の産業向け構造力学スイート（Code_Aster）。しばしば SALOME-Meca と併用。

- https://www.elmerfem.org/
- https://code-aster.org/

### FrontISTR / MYSTRAN / XC / Goma
大規模非線形構造向けオープン FEM（FrontISTR）、Nastran 風解析（MYSTRAN）、構造設計（XC）、自由／移動境界の連成輸送（Goma）。

- https://www.frontistr.com/ — https://gitlab.com/FrontISTR-Commons/FrontISTR（主開発。GitHub はミラー）
- https://mystran.com/ — https://github.com/dr-bill-c/MYSTRAN ![](https://shvyac.github.io/b/dr-bill-c/MYSTRAN.svg)
- https://github.com/xcfem/xc ![](https://shvyac.github.io/b/xcfem/xc.svg)
- https://www.gomafem.com/ — https://github.com/goma/goma ![](https://shvyac.github.io/b/goma/goma.svg)

### Ratchet
単一パーツの力学 FEA を行う、無料のオープンソース ローカル MCP サーバー（STEP を入力すると安全率、応力画像、レポートを出力）。GPL-3.0-or-later。ユーザー自身の PC 上で、ユーザー自身の AI が MCP 経由で CalculiX、Gmsh、build123d を操作します。

- https://github.com/ratchet-design/ratchet ![](https://shvyac.github.io/b/ratchet-design/ratchet.svg)
- https://ratchetdesign.com/

### 軽量 Python FEA
教育用および 2D 構造スクリプト。

- https://github.com/anastruct/anaStruct ![](https://shvyac.github.io/b/anastruct/anaStruct.svg) — 2D structural analysis
- https://github.com/AppliedMechanics-EAFIT/SolidsPy ![](https://shvyac.github.io/b/AppliedMechanics-EAFIT/SolidsPy.svg) — 2D FEM
- https://github.com/CALFEM — CALFEM educational FEM
- https://github.com/JorgeDeLosSantos/nusa ![](https://shvyac.github.io/b/JorgeDeLosSantos/nusa.svg) — FEM による簡易構造解析

### OpenCourant（旧 OpenRadioss）
衝突・衝撃・落下・爆発向けの陽解法 FEM ソルバ（AGPL-3.0）。Siemens が 2026 年 10 月に OpenRadioss を終了し GitHub リポジトリを削除したため、全コミット履歴を引き継いだコミュニティフォーク。RESF（Rocky Enterprise Software Foundation）傘下。

- https://opencourant.org/
- https://github.com/OpenCourant/OpenCourant ![](https://shvyac.github.io/b/OpenCourant/OpenCourant.svg)

### Kratos Multiphysics
BSD ライセンスの C++/Python 並列マルチフィジックスフレームワーク（構造、流体、DEM、FSI、接触）。HPC/MPI 対応。

- https://kratosmultiphysics.github.io/Kratos/
- https://github.com/KratosMultiphysics/Kratos ![](https://shvyac.github.io/b/KratosMultiphysics/Kratos.svg)

### FEATool / WELSIM / FEBio
MATLAB/Octave マルチフィジックスツールボックス（FEATool）、汎用エンジニアリングシミュレーション UI（WELSIM）、生体力学寄りの非線形 FEM（FEBio）。

- https://www.featool.com/ — https://github.com/precise-simulation/featool-multiphysics ![](https://shvyac.github.io/b/precise-simulation/featool-multiphysics.svg)
- https://welsim.com/ — https://github.com/WelSimLLC/WelSim-Apps ![](https://shvyac.github.io/b/WelSimLLC/WelSim-Apps.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)

### JuliaFEM / NASTRAN-95
信頼性・拡張性・分散実行を目指す Julia 製のオープン FEM（JuliaFEM）；NASA が公開した NASTRAN-95 FEM ソルバ（歴史的参考）。

- https://github.com/JuliaFEM/JuliaFEM.jl ![](https://shvyac.github.io/b/JuliaFEM/JuliaFEM.jl.svg)
- https://github.com/nasa/NASTRAN-95 ![](https://shvyac.github.io/b/nasa/NASTRAN-95.svg)

### Voxelyze / CFDEMcoupling / Modelica
静的・動的解析向けの多材料ボクセルシミュレーションライブラリ（Voxelyze）；LIGGGHTS と OpenFOAM による CFD-DEM 連成（CFDEMcoupling）；機械／電気／熱／流体／制御の 1D/3D モデル向け Modelica 標準ライブラリ。

- https://github.com/jonhiller/Voxelyze ![](https://shvyac.github.io/b/jonhiller/Voxelyze.svg)
- https://github.com/CFDEMproject/CFDEMcoupling-PUBLIC ![](https://shvyac.github.io/b/CFDEMproject/CFDEMcoupling-PUBLIC.svg)
- https://github.com/modelica/ModelicaStandardLibrary ![](https://shvyac.github.io/b/modelica/ModelicaStandardLibrary.svg)

### PyOP2 / pyamg / OpenBLAS
数値計算の基盤部品：非構造メッシュ上の性能可搬な並列計算（PyOP2）、Python の代数的マルチグリッドソルバ（pyamg）、最適化された BLAS ライブラリ（OpenBLAS）。

- https://github.com/OP2/PyOP2 ![](https://shvyac.github.io/b/OP2/PyOP2.svg) — アーカイブ済み
- https://github.com/pyamg/pyamg ![](https://shvyac.github.io/b/pyamg/pyamg.svg)
- https://github.com/OpenMathLib/OpenBLAS ![](https://shvyac.github.io/b/OpenMathLib/OpenBLAS.svg)

---

## 商用ソルバのスクリプトと入出力

商用ソルバ（Nastran、Abaqus、LS-DYNA、ANSA）の入力／結果ファイルを読み書き・変換・自動化するライブラリとスクリプト。

### Nastran
BDF/OP2/OP4 ファイルのインタフェースライブラリ（pyNastran）；Nastran 入力デックのブラウザ（nastran-find）。

- https://github.com/SteveDoyle2/pyNastran ![](https://shvyac.github.io/b/SteveDoyle2/pyNastran.svg)
- https://github.com/setvisible/nastran-find ![](https://shvyac.github.io/b/setvisible/nastran-find.svg)

### Abaqus
Python から Abaqus のシミュレーションを構築・後処理・プロット（abapy）；入力ファイルのパーサ（AbqParse）；Abaqus から LS-DYNA キーワードへの変換（abaqus2dyna）；Abaqus/Python スクリプト用の型ヒント（abqpy）；自動化スクリプト（abaqus_scripts）；ODB の後処理（postPro4Abq、PyQus）；ODB から VTK への変換（odb2vtk）；ジョブ状況のプロッタ（jobwatch）；ドキュメントのキーワード抽出（Abaqus-Documentation-Scraper）。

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
LS-DYNA のバイナリ結果ファイルを読む Python ライブラリ（qd）；binout と d3plot を高速に読む C/C++/Python ライブラリ（dynareadout）；MATLAB のリーダと実行ラッパ（matlab-lsdyna）。

- https://github.com/qd-cae/qd-cae-python ![](https://shvyac.github.io/b/qd-cae/qd-cae-python.svg) — アーカイブ済み
- https://pypi.org/project/dynareadout/ — PyPI（元の GitHub リポジトリは公開終了）
- https://github.com/svenholcombe/matlab-lsdyna ![](https://shvyac.github.io/b/svenholcombe/matlab-lsdyna.svg)

### ANSA / CalculiX
Beta CAE スイートをスクリプト化する Python ユーティリティ（qd-ansa）；Python から CalculiX の FEA モデルを自動構築（pycalculix）。

- https://github.com/qd-cae/qd-ansa-extension ![](https://shvyac.github.io/b/qd-cae/qd-ansa-extension.svg)
- https://github.com/spacether/pycalculix ![](https://shvyac.github.io/b/spacether/pycalculix.svg) — アーカイブ済み

### メッシュ変換
有限要素メッシュファイルを複数形式間で変換（FEconv）。対応する有限要素メッシュと解析結果を検証し、CAE 形式間で転送（caexfer）。

- https://github.com/victorsndvg/FEconv ![](https://shvyac.github.io/b/victorsndvg/FEconv.svg)
- https://github.com/cmccomb/caexfer ![](https://shvyac.github.io/b/cmccomb/caexfer.svg)

### Abaqus ユーザーサブルーチン
UMAT / UEL ユーザーサブルーチンの集まりと、Abaqus と Intel Fortran 環境の設定ガイド。

- https://github.com/jgomezc1/ABAQUS-US ![](https://shvyac.github.io/b/jgomezc1/ABAQUS-US.svg)
- https://github.com/ALandauer/ABAQUS_Subroutines ![](https://shvyac.github.io/b/ALandauer/ABAQUS_Subroutines.svg)
- https://github.com/WeilinDeng/ABAQUS ![](https://shvyac.github.io/b/WeilinDeng/ABAQUS.svg)
- https://github.com/song2001/abaqus-fortran-env-setup ![](https://shvyac.github.io/b/song2001/abaqus-fortran-env-setup.svg)

---

## CFD

計算流体力学ソルバと関連マルチフィジックスコード。

### OpenFOAM
最も広く使われるオープンソース CFD ツールボックス — 流れ、伝熱、反応、多相。強い生態系（FreeCAD の CfdOF など）。

- https://www.openfoam.com/ — ESI/OpenCFD 版（最新 v2606、2026 年 6 月）
- https://www.openfoam.com/news/main-news/openfoam-v2606 — v2606 リリースノート
- https://github.com/OpenFOAM/OpenFOAM-dev ![](https://shvyac.github.io/b/OpenFOAM/OpenFOAM-dev.svg)
- https://openfoam.org/ — community edition lineage

### SU2
マルチフィジックス PDE ソルバと勾配ベースの空力形状最適化。

- https://su2code.github.io/
- https://github.com/su2code/SU2 ![](https://shvyac.github.io/b/su2code/SU2.svg)

### Palabos / Lethe / x3d2
格子ボルツマン CFD（Palabos）；高次 CG CFD–DEM（Lethe）；GPU 高次有限差分 CFD（x3d2 / Xcompact3d 系統）。

- https://palabos.unige.ch/ — https://gitlab.com/unigespc/palabos
- https://chaos-polymtl.github.io/lethe/ — https://github.com/chaos-polymtl/lethe ![](https://shvyac.github.io/b/chaos-polymtl/lethe.svg)
- https://xcompact3d.github.io/ — https://github.com/xcompact3d/x3d2 ![](https://shvyac.github.io/b/xcompact3d/x3d2.svg)

### Fire Dynamics Simulator (FDS)
NIST の火災駆動流れ CFD。Smokeview 可視化付き。

- https://pages.nist.gov/fds-smv/
- https://github.com/firemodels/fds ![](https://shvyac.github.io/b/firemodels/fds.svg)

### Foam-Agent
OpenFOAM のワークフローをエンドツーエンドで自動化する LLM マルチエージェントフレームワーク。自然言語の記述からメッシュ生成・ケース設定・実行・エラー修正まで行う（CMAME 掲載論文）。

- https://github.com/csml-rpi/Foam-Agent ![](https://shvyac.github.io/b/csml-rpi/Foam-Agent.svg)

---

## トポロジー最適化

荷重と拘束のもとでの材料配置最適化。

### OpenLSTO / FEniTop / FreeTO / ToOptiX
レベルセット TO（OpenLSTO）、FEniCSx 並列 TO（FEniTop）、MATLAB 自由形状 3D TO（FreeTO）、Blender/FreeCAD アドオン付きマルチフィジックス TO（ToOptiX）。

- https://github.com/M2DOLab/OpenLSTO ![](https://shvyac.github.io/b/M2DOLab/OpenLSTO.svg)
- https://github.com/missionlab/fenitop ![](https://shvyac.github.io/b/missionlab/fenitop.svg)
- https://github.com/ooibhadode/FreeTO ![](https://shvyac.github.io/b/ooibhadode/FreeTO.svg)
- https://github.com/Foxelmanian/ToOptix ![](https://shvyac.github.io/b/Foxelmanian/ToOptix.svg)

---

## 最適化と実験計画法（DOE）

汎用の最適化、実験計画法、多分野設計フレームワーク。

### OpenMDAO / pyDOE
システム解析と多分野最適化のための高性能 Python プラットフォーム（OpenMDAO）；実験計画法ライブラリ（pyDOE）。

- https://github.com/OpenMDAO/OpenMDAO ![](https://shvyac.github.io/b/OpenMDAO/OpenMDAO.svg)
- https://github.com/pydoe/pydoe ![](https://shvyac.github.io/b/pydoe/pydoe.svg)

### CasADi / YALMIP
自動微分を備えた数値最適化のシンボリックフレームワーク（CasADi）；最適化モデリング用の MATLAB ツールボックス（YALMIP）。

- https://github.com/casadi/casadi ![](https://shvyac.github.io/b/casadi/casadi.svg)
- https://github.com/yalmip/YALMIP ![](https://shvyac.github.io/b/yalmip/YALMIP.svg)

---

## MBD

マルチボディダイナミクスとモーションシミュレーション。

### MBDyn / Project Chrono / Simbody / EXUDYN
汎用 MBD（MBDyn）；車両／ロボット／粉体などのマルチフィジックス（Chrono）；関節付き生体力学（Simbody）；Python/C++ 柔軟 MBD（EXUDYN）。

- https://www.mbdyn.org/ — https://public.gitlab.polimi.it/DAER/mbdyn
- https://projectchrono.org/ — https://github.com/projectchrono/chrono ![](https://shvyac.github.io/b/projectchrono/chrono.svg)
- https://github.com/simbody/simbody ![](https://shvyac.github.io/b/simbody/simbody.svg)
- https://github.com/jgerstmayr/EXUDYN ![](https://shvyac.github.io/b/jgerstmayr/EXUDYN.svg)

### OpenSim / Pinocchio
筋骨格ダイナミクス（OpenSim）；ロボティクス向け高速剛体ダイナミクス（Pinocchio）。

- https://opensim.stanford.edu/ — https://github.com/opensim-org
- https://github.com/stack-of-tasks/pinocchio ![](https://shvyac.github.io/b/stack-of-tasks/pinocchio.svg)

---

## 試験と解析の相関（TAC）

CAE 結果と実機試験を突き合わせるためのツール — 計測データ、実験モード解析、モデル更新。

### 試験・シミュレーションデータ管理

#### asammdf
ASAM MDF/MF4 計測ファイル向けの高速 Python リーダ／ライタ／GUI（自動車／航空宇宙リグ、CAN/LIN）。

- https://github.com/danielhrisca/asammdf ![](https://shvyac.github.io/b/danielhrisca/asammdf.svg)
- https://asammdf.readthedocs.io/

#### MDSplus
階層的な実験／シミュレーションデータツリー。核融合研究に起源があり、sim と試験の相関に広く使われる。

- https://mdsplus.org/
- https://github.com/MDSplus/mdsplus ![](https://shvyac.github.io/b/MDSplus/mdsplus.svg)

#### openMDM / odsbox
Eclipse ASAM ODS 計測データ管理（openMDM）；Python ODS REST ラッパ（odsbox）。

- https://openmdm.org/
- https://github.com/peak-solution/odsbox ![](https://shvyac.github.io/b/peak-solution/odsbox.svg)

#### SciDataTool
sim と試験信号の比較向けに、時間／空間／周波数の統一的な科学フィールド保存／ポスト処理。

- https://github.com/Eomys/SciDataTool ![](https://shvyac.github.io/b/Eomys/SciDataTool.svg)

### 実験モード解析（EMA / OMA）

#### pyEMA / sdypy-EMA / pyOMA2 / OpenModal
FRF からのモードパラメータ抽出（LSCF/LSFD）；SDyPy 後継；出力のみ OMA（SSI/FDD）；フル GUI の EMA スイート。

- https://github.com/ladisk/pyEMA ![](https://shvyac.github.io/b/ladisk/pyEMA.svg)
- https://github.com/sdypy/sdypy-EMA ![](https://shvyac.github.io/b/sdypy/sdypy-EMA.svg)
- https://github.com/dagghe/pyOMA2 ![](https://shvyac.github.io/b/dagghe/pyOMA2.svg)
- https://www.openmodal.com/ — https://github.com/openmodal/OpenModal ![](https://shvyac.github.io/b/openmodal/OpenModal.svg)

#### pyFRF / pyUFF
時間信号からの FRF 推定器（H1/H2/Hv）；CAT ↔ CAE 交換向け UFF Dataset 58/55/2411/2412 I/O。

- https://github.com/ladisk/pyFRF ![](https://shvyac.github.io/b/ladisk/pyFRF.svg)
- https://github.com/ladisk/pyuff ![](https://shvyac.github.io/b/ladisk/pyuff.svg)

### 相関指標とモデル更新

#### SDynPy / SMAC
Sandia 構造ダイナミクス Python（MAC/COMAC、FRF、曲線フィット）；MATLAB モード曲線フィット（SMAC）。

- https://sandialabs.github.io/sdynpy/ — https://github.com/sandialabs/sdynpy ![](https://shvyac.github.io/b/sandialabs/sdynpy.svg)
- https://github.com/sandialabs/SMAC ![](https://shvyac.github.io/b/sandialabs/SMAC.svg)

#### pyFBS
周波数ベース部分構造合成と伝達経路解析 — 計測 FRF と FEA 部品の結合。

- https://pyfbs.readthedocs.io/
- https://gitlab.com/pyFBS/pyFBS

#### Dakota / PyDynamic
Sandia の最適化／UQ／モデル校正ツールキット；PTB/NPL の動的計測不確かさ伝播。

- https://dakota.sandia.gov/ — https://github.com/snl-dakota/dakota ![](https://shvyac.github.io/b/snl-dakota/dakota.svg)
- https://pydynamic.readthedocs.io/ — https://github.com/PTBresearch/PyDynamic ![](https://shvyac.github.io/b/PTBresearch/PyDynamic.svg)

### ドメイン固有の検証

#### ROSS / OpenFAST / FEBio
計測応答比較付きロータダイナミクス FEM（ROSS）；NLR（旧 NREL）風力タービンの空力・サーボ・弾性検証（OpenFAST）；生体力学 V&V（FEBio）。

- https://ross.readthedocs.io/ — https://github.com/petrobras/ross ![](https://shvyac.github.io/b/petrobras/ross.svg)
- https://openfast.readthedocs.io/ — https://github.com/OpenFAST/openfast ![](https://shvyac.github.io/b/OpenFAST/openfast.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)

---

## CAM / CNC

CAD モデルから加工までをつなぐ、ツールパス生成と工作機械の制御。

### OpenCAMLib
3D ミーリングのツールパス生成向け CAM アルゴリズムの C++ ライブラリ。

- https://github.com/aewallin/opencamlib ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/aewallin/opencamlib.svg)

### Kiri:Moto（Grid.Space）
3D プリント、CNC 切削、レーザー加工に対応するブラウザベースのスライサー／CAM。メッシュ編集の Mesh:Tool とともに grid-apps リポジトリで開発。

- https://github.com/GridSpace/grid-apps ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GridSpace/grid-apps.svg)

### LinuxCNC
CNC 工作機械用のオープンソース制御ソフト。フライス盤、旋盤、プラズマ／レーザー切断機、ロボットアーム、ヘキサポッドなどに対応。

- https://github.com/LinuxCNC/linuxcnc ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LinuxCNC/linuxcnc.svg)

### Universal G-Code Sender
Java 製のクロスプラットフォーム G-code 送信・可視化ツール。GRBL、TinyG、g2core、Smoothieware に対応。

- https://universalgcodesender.com/ — https://github.com/winder/Universal-G-Code-Sender ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/winder/Universal-G-Code-Sender.svg)

### CAMotics
3 軸 CNC の G-code を切削前に確認できる、オープンソースのシミュレーションソフト（GPL-2.0-or-later）。

- https://camotics.org/ — https://github.com/CauldronDevelopmentLLC/CAMotics ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/CauldronDevelopmentLLC/CAMotics.svg)

### dxf2gcode
CNC 工作機械向けに DXF を G-code に変換するツール（GPL-3.0）。

- https://github.com/dxf2gcode/dxf2gcode ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/dxf2gcode/dxf2gcode.svg)

### deepnest-next
レーザー切断機、プラズマ切断機などの CNC 向け、コミュニティ保守のオープンソースネスティングアプリ（MIT）。

- https://www.deepnest.net/ — https://github.com/deepnest-next/deepnest ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/deepnest-next/deepnest.svg)

### LaserWeb
レーザー切断機などの CNC を制御する、ブラウザベースの LaserWeb / CNCWeb（AGPL-3.0）。

- https://github.com/LaserWeb/LaserWeb4 ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LaserWeb/LaserWeb4.svg)

### FluidNC
CNC 工作機械向けのモーション制御ファームウェア（GPL-3.0）。ESP32 向けに Grbl を発展させたもの。

- https://github.com/bdring/FluidNC ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/bdring/FluidNC.svg)

### grblHAL
組み込み向け CNC G-code インタプリタ／モーションコントローラ（GPL-3.0）。32 ビットコントローラ向けに Grbl を移植・拡張したもの。

- https://github.com/grblHAL/core ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/grblHAL/core.svg)

### CNCjs
Grbl、Marlin、Smoothieware、TinyG で動く CNC コントローラ向けの Web ベースインターフェース（MIT）。

- https://cnc.js.org/ — https://github.com/cncjs/cncjs ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cncjs/cncjs.svg)

### bCNC
GRBL 向けの CNC コマンド送信、オートレベリング、G-code 編集ツール（GPL-2.0）。

- https://github.com/vlachoudis/bCNC ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/vlachoudis/bCNC.svg)

### Candle
G-code ビジュアライザ付きの GRBL コントローラアプリ。Qt 製（GPL-3.0）。

- https://github.com/Denvi/Candle ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Denvi/Candle.svg)

### MetalAbout
金属加工向けの無料オンライン計算ツール（金属重量、梁のたわみ、プレスブレーキの必要トン数、溶接コストなど）と、ブラウザで動く STL / DXF ビューア。登録不要。

- https://www.metalabout.net

### 商用 CAM（参考）
相互運用の文脈のために挙げる商用 CAM パッケージ。

- https://www.mastercam.com/ — Mastercam
- https://www.solidcam.com/ — SolidCAM

---

## エディタとシンタックスハイライト

ソルバ入力ファイル向けのエディタプラグイン。

### Vim
LS-DYNA、Abaqus、RADIOSS の入力ファイル向けプラグインとレキサ。

- https://github.com/gradzikb/vim-lsdyna ![](https://shvyac.github.io/b/gradzikb/vim-lsdyna.svg)
- https://github.com/tbhartman/vim-lexer-lsdyna ![](https://shvyac.github.io/b/tbhartman/vim-lexer-lsdyna.svg)
- https://github.com/gradzikb/vim-abaqus ![](https://shvyac.github.io/b/gradzikb/vim-abaqus.svg)
- https://github.com/gradzikb/vim-radioss ![](https://shvyac.github.io/b/gradzikb/vim-radioss.svg)

### Sublime Text
LS-DYNA と Abaqus のシンタックスハイライト。

- https://github.com/bendeaton/LS-DYNA-Sublime ![](https://shvyac.github.io/b/bendeaton/LS-DYNA-Sublime.svg)
- https://github.com/bendeaton/Abaqus-Sublime ![](https://shvyac.github.io/b/bendeaton/Abaqus-Sublime.svg)

---

## 学習と規格

入門パスと耐久性のある参照（ランダムなチュートリアルより公式ドキュメントを優先）。

### 推奨オープンソースワークフロー
1. **CAD** — FreeCAD または CadQuery/build123d → **STEP** を出力
2. **Mesh** — Gmsh（または FreeCAD FEM / PrePoMax / SALOME）
3. **FEA** — CalculiX（PrePoMax/FreeCAD）または FEniCSx / Code_Aster
4. **CFD** — OpenFOAM（任意で FreeCAD CfdOF）
5. **Post** — ParaView

### ドキュメントとコミュニティ
- https://wiki.freecad.org/ — FreeCAD documentation
- https://www.dhondt.de/ — CalculiX manuals
- https://www.openfoam.com/documentation/overview — OpenFOAM docs
- https://gmsh.info/doc/texinfo/gmsh.html — Gmsh reference
- https://fenicsproject.org/documentation/ — FEniCS docs
- https://calculix.discourse.group/ — CalculiX community forum

### 規格団体
- https://www.iso.org/committee/54158.html — ISO/TC 184/SC 4（産業データ、STEP）
- https://www.asam.net/ — ASAM（MDF、ODS、関連する試験データ規格）
- https://www.nafems.org/ — NAFEMS（エンジニアリングシミュレーションコミュニティ／ベストプラクティス）

---

## 関連リスト

- https://github.com/shvyac/awesome-meshless-cae ![](https://shvyac.github.io/b/shvyac/awesome-meshless-cae.svg) — メッシュレス／メッシュフリー CAE ツール（SPH、MPS、LBM、MPM、ペリダイナミクス、IGA、AI サロゲート）
- https://github.com/qd-cae/awesome-CAE ![](https://shvyac.github.io/b/qd-cae/awesome-CAE.svg) — CAE のフレームワーク・ライブラリ・ソフトウェア（Abaqus / Nastran / LS-DYNA のスクリプト）
- https://github.com/mlightcad/awesome-cad ![](https://shvyac.github.io/b/mlightcad/awesome-cad.svg) — open-source CAD software & libraries
- https://github.com/kimimgo/awesome-ai-cae ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) — AI-callable CAE/CAD tooling
- https://awesome.re/ — Awesome manifesto

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
