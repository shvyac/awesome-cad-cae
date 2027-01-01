# フォーマットと交換

[← README.ja.md に戻る](../../README.ja.md)

CAD、CAM、CAE ツール間の耐久性のある交換フォーマット。

## STEP (ISO 10303)
産業用 3D CAD 交換の主流（AP203 / AP214 / AP242）。FEA/CFD 準備で編集可能な B-Rep が必要なときは STL より STEP を優先。

- https://www.iso.org/standard/84667.html — ISO 10303 overview / AP242 family
- https://www.cax-if.org/ — CAX Interoperability Forum (recommended practices)
- https://dev.opencascade.org/doc/overview/html/occt_user_guides__step.html — OCCT STEP guide

## IGES
レガシーなサーフェス／ワイヤーフレーム交換（古いパイプラインではまだ一般的）。新規作業では可能な限り STEP を優先。

- https://www.nist.gov/publications/initial-graphics-exchange-specification-iges-version-50 — NIST IGES 5.0 reference

## メッシュ／可視化フォーマット
- STL / OBJ — テッセレーション幾何（3D 印刷、多くの CFD 壁面）
- glTF / GLB — 現代的な Web／ランタイム 3D
- VTK / VTU — CAE 結果（ParaView）
- DXF / DWG — 2D 製図の交換

## ブラウザで DWG / DXF
- https://github.com/mlightcad/cad-viewer ![](https://shvyac.github.io/b/mlightcad/cad-viewer.svg) — バックエンド不要、ブラウザだけで動く DXF/DWG ビューア／エディタ（Three.js/WebGL）

## コマンドラインで DWG / DXF
- https://github.com/Archee-Studio/cadaver ![](https://shvyac.github.io/b/Archee-Studio/cadaver.svg) — DWG/DXF を読み込み・編集・変換し、PNG・SVG・PDF に描画するヘッドレス CLI。CAD ソフト不要（MPL-2.0、リサーチプレビュー、macOS/Linux）

## UFF / MDF（試験 ↔ CAE）
- UFF Dataset 58/55 — モード／FRF 交換（TAC の pyUFF を参照）
- ASAM MDF/MF4 — 計測ログ（TAC の asammdf を参照）

## cadmpeg
ネイティブ CAD ファイル（SolidWorks、Fusion 360、Inventor、CATIA、Creo、NX、Rhino、FreeCAD など）を調べ、中立 IR 経由で STEP に変換するオープンソース（Apache-2.0）の CLI／Rust ライブラリ。クリーンルーム方式でベンダー SDK は使わない。対応レベルは形式ごとに異なる。

- https://github.com/cadmpeg/cadmpeg ![](https://shvyac.github.io/b/cadmpeg/cadmpeg.svg)
