# 学習と規格

[← README.ja.md に戻る](../../README.ja.md)

入門パスと耐久性のある参照（ランダムなチュートリアルより公式ドキュメントを優先）。

## 推奨オープンソースワークフロー
1. **CAD** — FreeCAD または CadQuery/build123d → **STEP** を出力
2. **Mesh** — Gmsh（または FreeCAD FEM / PrePoMax / SALOME）
3. **FEA** — CalculiX（PrePoMax/FreeCAD）または FEniCSx / Code_Aster
4. **CFD** — OpenFOAM（任意で FreeCAD CfdOF）
5. **Post** — ParaView

## ドキュメントとコミュニティ
- https://wiki.freecad.org/ — FreeCAD documentation
- https://www.dhondt.de/ — CalculiX manuals
- https://www.openfoam.com/documentation/overview — OpenFOAM docs
- https://gmsh.info/doc/texinfo/gmsh.html — Gmsh reference
- https://fenicsproject.org/documentation/ — FEniCS docs
- https://calculix.discourse.group/ — CalculiX community forum

## 規格団体
- https://www.iso.org/committee/54158.html — ISO/TC 184/SC 4（産業データ、STEP）
- https://www.asam.net/ — ASAM（MDF、ODS、関連する試験データ規格）
- https://www.nafems.org/ — NAFEMS（エンジニアリングシミュレーションコミュニティ／ベストプラクティス）
