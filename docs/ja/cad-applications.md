# CAD アプリケーション

[← README.ja.md に戻る](../../README.ja.md)

2D/3D 機械設計、パラメトリックモデリング、スクリプト向けのデスクトップ／Web CAD。

## FreeCAD
パラメトリック 3D CAD/CAE — Part Design、TechDraw、Assembly、FEM（CalculiX）、CAM（旧 Path）、豊富なワークベンチ群。OCCT 経由で STEP/IGES に強い。バージョン 1.1（2026 年 3 月）で透過プレビュー、フィレット／面取りの対話型ドラッガー、新しい CAM ツールライブラリを追加。

- https://www.freecad.org/
- https://blog.freecad.org/2026/03/25/freecad-version-1-1-released/ — 1.1 リリースノート
- https://github.com/FreeCAD/FreeCAD ![](https://shvyac.github.io/b/FreeCAD/FreeCAD.svg)
- https://wiki.freecad.org/

## SolveSpace
拘束ソルバ付きの軽量パラメトリック 2D/3D CAD。STEP/STL を出力。機構や簡易部品向き。

- https://solvespace.com/
- https://github.com/solvespace/solvespace ![](https://shvyac.github.io/b/solvespace/solvespace.svg)

## Dune 3D
Horizon EDA 作者によるパラメトリック 3D CAD — SolveSpace の拘束ソルバ＋OCCT カーネル、STEP 入出力。基板周りの筐体や部品の設計に便利。

- https://dune3d.org/
- https://github.com/dune3d/dune3d ![](https://shvyac.github.io/b/dune3d/dune3d.svg)

## OpenSCAD / ImplicitCAD / OpenJSCAD
コードファーストのソリッドモデリング（CSG）。OpenSCAD が広く使われる基準線。ImplicitCAD と OpenJSCAD は関数型／JS の代替。

- https://openscad.org/ — https://github.com/openscad/openscad ![](https://shvyac.github.io/b/openscad/openscad.svg)
- https://implicitcad.org/ — https://github.com/Haskell-Things/ImplicitCAD ![](https://shvyac.github.io/b/Haskell-Things/ImplicitCAD.svg)
- https://openjscad.xyz/ — https://github.com/jscad/OpenJSCAD.org ![](https://shvyac.github.io/b/jscad/OpenJSCAD.org.svg)

## LibreCAD / QCAD
DXF 製図に特化した 2D CAD。

- https://librecad.org/ — https://github.com/LibreCAD/LibreCAD ![](https://shvyac.github.io/b/LibreCAD/LibreCAD.svg)
- https://qcad.org/en/ — https://github.com/qcad/qcad ![](https://shvyac.github.io/b/qcad/qcad.svg)

## CADCraft
ArtCraft チームが純 Rust で書いたオープンソース(Apache-2.0)のクリーンルーム実装 2D/3D CAD。現状は 2D 製図が中心で、DXF(R12〜2018)と DWG(R13〜2018)の読み込み、R2000 での保存、SVG/PNG/PDF 書き出し、AutoLISP、エージェント操作用の MCP サーバーを内蔵。macOS・Windows・Linux・FreeBSD とブラウザ(WebAssembly)で動作。開発初期段階。

- https://github.com/storytold/cadcraft ![](https://shvyac.github.io/b/storytold/cadcraft.svg)

## OpenCAD Studio
DWG/DXF のネイティブ読み書きと GPU 加速描画を備えた Rust 製 2D/3D CAD。急成長中の AutoCAD 風オープンソース製図アプリ。

- https://github.com/HakanSeven12/OpenCADStudio ![](https://shvyac.github.io/b/HakanSeven12/OpenCADStudio.svg)

## SolidCraft
純 Rust 製のオープンソース・パラメトリック 3D CAD。スケッチ・拘束・押し出しを行い、パラメータを変えるとフィーチャータイムラインが再構築される。デスクトップとブラウザ（WebAssembly）で動作し、STEP の入出力、プラグインのエコシステム、AI エージェントから操作できる組み込み MCP サーバー（`solidcraft-cli mcp`）を備える。

- https://solidcraft.io/ — https://docs.solidcraft.io/
- https://github.com/tangency-labs/solidcraft ![](https://shvyac.github.io/b/tangency-labs/solidcraft.svg)

## openSolid
macOS・Windows・Linux 向けのパラメトリック CAD の試作版。スケッチから部品を作成し、フィーチャーツリーを編集して図面を生成できる。内蔵 MCP サーバーと Python SDK による自動化に対応し、STEP・IGES の入出力には OCCT を使用する。

- https://github.com/winterlzd/openSolid ![](https://shvyac.github.io/b/winterlzd/openSolid.svg)

## MitCad
Windows / Linux / macOS 向けのオープンソース（MIT）パラメトリックデスクトップ CAD。拘束スケッチ、フィーチャタイムライン、ジョイント付きアセンブリ、3D プリント用スライサー連携、内蔵 MCP サーバを備え、FreeCAD・Fusion 360（.f3d）・Inventor（.ipt）・DWG・IFC・Rhino ファイルを履歴付きで読み込める。

- https://mitcad.org/ — https://github.com/mitcad/Mitcad ![](https://shvyac.github.io/b/mitcad/Mitcad.svg)

## BRL-CAD
対話型 3D エディタとレイトレーサを備えたクロスプラットフォームの組み合わせソリッドモデリング。軍事／工学 CAD での長い歴史。

- https://brlcad.org/
- https://github.com/BRL-CAD/brlcad ![](https://shvyac.github.io/b/BRL-CAD/brlcad.svg)

## LeoCAD / CAD Sketcher / jsketcher / Fornjot / LoriCAD
ニッチ／実験的 CAD：LEGO CAD、Blender 拘束スケッチャ、ブラウザ CAD、Rust B-Rep カーネル実験（Fornjot — プロジェクト終了、リポジトリはアーカイブ済み）、Rust 製 2D CAD（OpenDraft）。

- https://www.leocad.org/ — https://github.com/leozide/leocad ![](https://shvyac.github.io/b/leozide/leocad.svg)
- https://www.cadsketcher.com/ — https://github.com/hlorus/CAD_Sketcher ![](https://shvyac.github.io/b/hlorus/CAD_Sketcher.svg)
- https://web-cad.org/ — https://github.com/xibyte/jsketcher ![](https://shvyac.github.io/b/xibyte/jsketcher.svg)
- https://www.fornjot.app/ — https://github.com/hannobraun/fornjot ![](https://shvyac.github.io/b/hannobraun/fornjot.svg)（アーカイブ済み）
- https://github.com/OpenEngineeringSoftware/LoriCAD ![](https://shvyac.github.io/b/OpenEngineeringSoftware/LoriCAD.svg)

## CodeToCAD
単一の API 面から CAD/FEA ツールを駆動することを目指す Python スクリプトフレームワーク。

- https://github.com/CodeToCAD/CodeToCAD ![](https://shvyac.github.io/b/CodeToCAD/CodeToCAD.svg)

## Zoo Design Studio（KCL）
KCL モデリング言語と GPU 加速クラウド幾何エンジンを使う、コード＋GUI の機械 CAD。ML による Text-to-CAD 支援付き。アプリはオープンソース、幾何エンジンはプロプライエタリ。

- https://zoo.dev/
- https://zoo.dev/docs/kcl
- https://github.com/KittyCAD/modeling-app ![](https://shvyac.github.io/b/KittyCAD/modeling-app.svg)

## CADAM
Adam（YC W25）によるオープンソースの Text-to-CAD Web アプリ。自然言語で部品を記述するとパラメトリックな OpenSCAD モデルを生成し、ブラウザ（WASM）上でスライダー調整・STL/SCAD 出力が可能。

- https://adam.new/opensource
- https://github.com/Adam-CAD/CADAM ![](https://shvyac.github.io/b/Adam-CAD/CADAM.svg)

## text-to-cad
AI コーディングエージェント（Claude Code、Codex、Cursor、Gemini、Copilot など）向けの MIT ライセンス CAD スキル／プラグイン集。エージェントが build123d（OCCT）の Python スクリプトを書き、STEP / STL / 3MF / GLB を生成。ライブ CAD ビューア付きでワンライン導入。追加スキルとして DFM / DfAM チェック、寸法入り製図 PDF、DXF、URDF / SRDF / SDF ロボット記述、G-code スライス（OrcaSlicer）、製造サービス事前チェック（SendCutSend、Bambu Lab）を備える。

- https://www.texttocad.dev/
- https://github.com/earthtojake/text-to-cad ![](https://shvyac.github.io/b/earthtojake/text-to-cad.svg)

## outprinted
3D プリント向けの AGPL-3.0 ローカルファースト・パラメトリック CAD デスクトップアプリ兼 MCP サーバー（macOS、Windows、Linux）。コーディングエージェントが編集可能な `build123d` (OCCT) Python スクリプトを作成。印刷可否のチェック、ローカルでの MuJoCo 物理シミュレーションと線形弾性 FEA（Labs ベータ）、OrcaSlicer によるスライス、STEP / STL / 3MF / GLB エクスポートに対応。

- https://outprinted.com
- https://github.com/outprinted/outprinted ![](https://shvyac.github.io/b/outprinted/outprinted.svg)

## itwalks
小型の歩行ロボットを設計する AI コーディングエージェント向けの MIT ライセンスのスキル。3D プリントできる四足ロボット一式を、1 つのパラメトリックな Python モデル（ソリッド演算は Manifold）として収録。寸法を変えると、関節可動域全体での干渉、組立経路、部品強度（有限要素法）を確認し、MuJoCo で歩容を探索して、STL、URDF、MJCF、部品表、組立手順書を出力する。

- https://abdumutalipabay0.github.io/itwalks/
- https://github.com/abdumutalipabay0/itwalks ![](https://shvyac.github.io/b/abdumutalipabay0/itwalks.svg)

## DESIGN:OS 3D Blender
AI コーディングエージェントが Blender 5.2 で機械部品をモデリング、レンダリング、検査するための無料の MCP サーバーとスキル。ソース公開（PolyForm Shield 1.0.0）。STL と glTF に書き出す。

- https://jangtrinh.github.io/design-os-3d-blender/
- https://github.com/jangtrinh/design-os-3d-blender ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/jangtrinh/design-os-3d-blender.svg)

## SOMA
GPL-3.0。CadQuery でパラメトリック 3D モデルを、好みのコーディングエージェント（Claude Code、Codex、OpenCode など）と一緒に設計するデスクトップアプリ。

- https://somacad.app/
- https://github.com/Kai-Jungsthoefel/SOMA ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Kai-Jungsthoefel/SOMA.svg)

## Open Maker
AGPL-3.0。3D プリント向けの無料・オープンソースの AI text-to-CAD。Mac / Windows PC 上で Claude Code、Codex、Cursor から使う。build123d ベース。

- https://open-maker.app
- https://github.com/afterlight-engineering/open-maker ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/afterlight-engineering/open-maker.svg)

## FreeCAD Robust MCP Server
Apache-2.0。AI アシスタントから FreeCAD を操作できる MCP サーバーと MCP Bridge ワークベンチ／アドオン。

- https://spkane.github.io/freecad-addon-robust-mcp-server/
- https://github.com/spkane/freecad-addon-robust-mcp-server ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/spkane/freecad-addon-robust-mcp-server.svg)

## 商用 CAD（参考）
広く使われる商用 MCAD。相互運用の文脈（STEP 交換、学習資料）に有用。

- https://www.autodesk.com/products/fusion-360 — Autodesk Fusion（EAGLE 後継のエレクトロニクス機能を含む）
- https://www.solidworks.com/ — SOLIDWORKS
- https://www.onshape.com/ — Onshape（ブラウザネイティブ）
- https://www.ptc.com/en/products/creo — Creo
- https://www.siemens.com/global/en/products/software/nx.html — Siemens NX
- https://www.cadprops.com/desktop/ — CADProps Viewer（Windows 用ビューア・B-Rep 計測ツール。SLDPRT/SLDASM、CATPart/CATProduct、NX、Creo、Inventor、Solid Edge、STEP、IGES、STL、DXF、G-code に対応）
