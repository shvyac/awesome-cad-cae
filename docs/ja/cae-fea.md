# CAE / FEA

[← README.ja.md に戻る](../../README.ja.md)

有限要素およびマルチフィジックスの構造／熱ソルバとフレームワーク。

## CalculiX + PrePoMax
Abaqus 風のオープンソース 3D 構造 FEM（ccx/cgx）。PrePoMax は現代的な Windows GUI のプリ／ポストプロセッサ（OCCT CAD 取り込み、Netgen/Gmsh メッシング）。

- https://www.dhondt.de/ — CalculiX official
- https://github.com/Dhondtguido/CalculiX ![](https://shvyac.github.io/b/Dhondtguido/CalculiX.svg)
- https://github.com/calculix
- https://prepomax.fs.um.si/ — PrePoMax
- https://gitlab.com/MatejB/PrePoMax

## FEniCS / FreeFEM / SfePy
研究やカスタム物理向けに、Python（または DSL）インタフェースが強い PDE/FEM プラットフォーム。

- https://fenicsproject.org/ — https://github.com/FEniCS
- https://freefem.org/ — https://github.com/FreeFem/FreeFem-sources ![](https://shvyac.github.io/b/FreeFem/FreeFem-sources.svg)
- https://sfepy.org/

## AgentFEM
FEniCSx を使ったオープンソースの有限要素解析環境。材料、接触条件、荷重履歴を Python で記述し、人と AI エージェントが同じ解析モデルを編集・実行できます。

- https://github.com/haoming-luo/agentfem ![](https://shvyac.github.io/b/haoming-luo/agentfem.svg)
- https://lab.haoming-luo.com/springback/ — NUMISHEET ’93 の曲げ加工とスプリングバックの解析結果をブラウザで再生

## deal.II / MFEM / MOOSE / libMesh
大規模 C++ FEM ライブラリ（HPC、適応メッシュ、マルチフィジックス）。

- https://dealii.org/
- https://mfem.org/
- https://mooseframework.inl.gov/
- https://libmesh.github.io/ — https://github.com/libMesh/libmesh ![](https://shvyac.github.io/b/libMesh/libmesh.svg)

## Elmer / Code_Aster
オープンなマルチフィジックス FEM（Elmer）と、EDF の産業向け構造力学スイート（Code_Aster）。しばしば SALOME-Meca と併用。

- https://www.elmerfem.org/
- https://code-aster.org/

## FrontISTR / MYSTRAN / XC / Goma
大規模非線形構造向けオープン FEM（FrontISTR）、Nastran 風解析（MYSTRAN）、構造設計（XC）、自由／移動境界の連成輸送（Goma）。

- https://www.frontistr.com/ — https://gitlab.com/FrontISTR-Commons/FrontISTR（主開発。GitHub はミラー）
- https://mystran.com/ — https://github.com/dr-bill-c/MYSTRAN ![](https://shvyac.github.io/b/dr-bill-c/MYSTRAN.svg)
- https://github.com/xcfem/xc ![](https://shvyac.github.io/b/xcfem/xc.svg)
- https://www.gomafem.com/ — https://github.com/goma/goma ![](https://shvyac.github.io/b/goma/goma.svg)

## Ratchet
単一パーツの力学 FEA を行う、無料のオープンソース ローカル MCP サーバー（STEP を入力すると安全率、応力画像、レポートを出力）。GPL-3.0-or-later。ユーザー自身の PC 上で、ユーザー自身の AI が MCP 経由で CalculiX、Gmsh、build123d を操作します。

- https://github.com/ratchet-design/ratchet ![](https://shvyac.github.io/b/ratchet-design/ratchet.svg)
- https://ratchetdesign.com/

## 軽量 Python FEA
教育用および 2D 構造スクリプト。

- https://github.com/anastruct/anaStruct ![](https://shvyac.github.io/b/anastruct/anaStruct.svg) — 2D structural analysis
- https://github.com/AppliedMechanics-EAFIT/SolidsPy ![](https://shvyac.github.io/b/AppliedMechanics-EAFIT/SolidsPy.svg) — 2D FEM
- https://github.com/CALFEM — CALFEM educational FEM
- https://github.com/JorgeDeLosSantos/nusa ![](https://shvyac.github.io/b/JorgeDeLosSantos/nusa.svg) — FEM による簡易構造解析

## OpenCourant（旧 OpenRadioss）
衝突・衝撃・落下・爆発向けの陽解法 FEM ソルバ（AGPL-3.0）。Siemens が 2026 年 10 月に OpenRadioss を終了し GitHub リポジトリを削除したため、全コミット履歴を引き継いだコミュニティフォーク。RESF（Rocky Enterprise Software Foundation）傘下。

- https://opencourant.org/
- https://github.com/OpenCourant/OpenCourant ![](https://shvyac.github.io/b/OpenCourant/OpenCourant.svg)

## Kratos Multiphysics
BSD ライセンスの C++/Python 並列マルチフィジックスフレームワーク（構造、流体、DEM、FSI、接触）。HPC/MPI 対応。

- https://kratosmultiphysics.github.io/Kratos/
- https://github.com/KratosMultiphysics/Kratos ![](https://shvyac.github.io/b/KratosMultiphysics/Kratos.svg)

## FEATool / WELSIM / FEBio
MATLAB/Octave マルチフィジックスツールボックス（FEATool）、汎用エンジニアリングシミュレーション UI（WELSIM）、生体力学寄りの非線形 FEM（FEBio）。

- https://www.featool.com/ — https://github.com/precise-simulation/featool-multiphysics ![](https://shvyac.github.io/b/precise-simulation/featool-multiphysics.svg)
- https://welsim.com/ — https://github.com/WelSimLLC/WelSim-Apps ![](https://shvyac.github.io/b/WelSimLLC/WelSim-Apps.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)

## JuliaFEM / NASTRAN-95
信頼性・拡張性・分散実行を目指す Julia 製のオープン FEM（JuliaFEM）；NASA が公開した NASTRAN-95 FEM ソルバ（歴史的参考）。

- https://github.com/JuliaFEM/JuliaFEM.jl ![](https://shvyac.github.io/b/JuliaFEM/JuliaFEM.jl.svg)
- https://github.com/nasa/NASTRAN-95 ![](https://shvyac.github.io/b/nasa/NASTRAN-95.svg)

## Voxelyze / CFDEMcoupling / Modelica
静的・動的解析向けの多材料ボクセルシミュレーションライブラリ（Voxelyze）；LIGGGHTS と OpenFOAM による CFD-DEM 連成（CFDEMcoupling）；機械／電気／熱／流体／制御の 1D/3D モデル向け Modelica 標準ライブラリ。

- https://github.com/jonhiller/Voxelyze ![](https://shvyac.github.io/b/jonhiller/Voxelyze.svg)
- https://github.com/CFDEMproject/CFDEMcoupling-PUBLIC ![](https://shvyac.github.io/b/CFDEMproject/CFDEMcoupling-PUBLIC.svg)
- https://github.com/modelica/ModelicaStandardLibrary ![](https://shvyac.github.io/b/modelica/ModelicaStandardLibrary.svg)

## PyOP2 / pyamg / OpenBLAS
数値計算の基盤部品：非構造メッシュ上の性能可搬な並列計算（PyOP2）、Python の代数的マルチグリッドソルバ（pyamg）、最適化された BLAS ライブラリ（OpenBLAS）。

- https://github.com/OP2/PyOP2 ![](https://shvyac.github.io/b/OP2/PyOP2.svg) — アーカイブ済み
- https://github.com/pyamg/pyamg ![](https://shvyac.github.io/b/pyamg/pyamg.svg)
- https://github.com/OpenMathLib/OpenBLAS ![](https://shvyac.github.io/b/OpenMathLib/OpenBLAS.svg)
