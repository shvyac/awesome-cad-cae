# CFD

[← README.ja.md に戻る](../../README.ja.md)

計算流体力学ソルバと関連マルチフィジックスコード。

## OpenFOAM
最も広く使われるオープンソース CFD ツールボックス — 流れ、伝熱、反応、多相。強い生態系（FreeCAD の CfdOF など）。

- https://www.openfoam.com/ — ESI/OpenCFD 版（最新 v2606、2026 年 6 月）
- https://www.openfoam.com/news/main-news/openfoam-v2606 — v2606 リリースノート
- https://github.com/OpenFOAM/OpenFOAM-dev ![](https://shvyac.github.io/b/OpenFOAM/OpenFOAM-dev.svg)
- https://openfoam.org/ — community edition lineage

## SU2
マルチフィジックス PDE ソルバと勾配ベースの空力形状最適化。

- https://su2code.github.io/
- https://github.com/su2code/SU2 ![](https://shvyac.github.io/b/su2code/SU2.svg)

## Palabos / Lethe / x3d2
格子ボルツマン CFD（Palabos）；高次 CG CFD–DEM（Lethe）；GPU 高次有限差分 CFD（x3d2 / Xcompact3d 系統）。

- https://palabos.unige.ch/ — https://gitlab.com/unigespc/palabos
- https://chaos-polymtl.github.io/lethe/ — https://github.com/chaos-polymtl/lethe ![](https://shvyac.github.io/b/chaos-polymtl/lethe.svg)
- https://xcompact3d.github.io/ — https://github.com/xcompact3d/x3d2 ![](https://shvyac.github.io/b/xcompact3d/x3d2.svg)

## Fire Dynamics Simulator (FDS)
NIST の火災駆動流れ CFD。Smokeview 可視化付き。

- https://pages.nist.gov/fds-smv/
- https://github.com/firemodels/fds ![](https://shvyac.github.io/b/firemodels/fds.svg)

## Foam-Agent
OpenFOAM のワークフローをエンドツーエンドで自動化する LLM マルチエージェントフレームワーク。自然言語の記述からメッシュ生成・ケース設定・実行・エラー修正まで行う（CMAME 掲載論文）。

- https://github.com/csml-rpi/Foam-Agent ![](https://shvyac.github.io/b/csml-rpi/Foam-Agent.svg)
