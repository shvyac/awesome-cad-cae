# EDA

[← README.ja.md に戻る](../../README.ja.md)

電子設計自動化 — 回路図、PCB レイアウト、関連ツール。

## KiCad
主要のフリー／オープンソース EDA スイート：回路図、PCB、3D ビューア、大きなライブラリ生態系。KiCad 10（2026 年 3 月）でデザインバリアントと高速配線の等長調整が強化。

- https://www.kicad.org/
- https://github.com/KiCad
- https://www.kicad.org/blog/2026/03/Version-10.0.0-Released/ — KiCad 10 リリースノート

## LibrePCB / Horizon EDA
ライブラリワークフローを統合した現代的なオープンソース PCB 設計。

- https://librepcb.org/ — https://github.com/LibrePCB/LibrePCB ![](https://shvyac.github.io/b/LibrePCB/LibrePCB.svg)
- https://horizon-eda.org/ — https://github.com/horizon-eda/horizon ![](https://shvyac.github.io/b/horizon-eda/horizon.svg)

## atopile
コードで回路基板を設計する言語＋ツールチェーン（`.ato`）。モジュール再利用、制約による部品選定、バージョン管理を前提とし、KiCad へレイアウトを出力。

- https://atopile.io/
- https://github.com/atopile/atopile ![](https://shvyac.github.io/b/atopile/atopile.svg)

## Fritzing
ブレッドボードビュー付きのメイカー向け EDA。試作や簡易基板製作に向く。

- https://fritzing.org/
- https://github.com/fritzing/fritzing-app ![](https://shvyac.github.io/b/fritzing/fritzing-app.svg)

## DesignSpark PCB / DipTrace
無料またはフリーミアムの Windows 向け PCB ツール。

- https://www.rs-online.com/designspark/pcb-software
- https://diptrace.com/

## Autodesk Fusion Electronics（EAGLE 後継）
Autodesk EAGLE のアクセスは 2026-06-07 に終了済み。Fusion Electronics（EAGLE の設計／ライブラリをインポート可能）または KiCad へ移行。

- https://www.autodesk.com/products/fusion-360/blog/eagle-to-autodesk-fusion-transition/
- https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Autodesk-EAGLE-Announcement-Next-steps-and-FAQ.html

## Japan / 日本語向け PCB ツール

#### CADLUS PCB
プロ向け設定・部品ライブラリ・DXF 入力・アシスト機能を備えた基板設計 CAD。

- http://shop.cadlus.com/html/newpage.html?code=1

#### プリント基板エディタ PCBE
版下印刷 / ガーバー作成向けパターンエディタ。

- https://www.vector.co.jp/soft/winnt/business/se056371.html

#### Minimal Board Editor
軽量な基板エディタ。

- https://www.suigyodo.com/online/mbe/mbe.htm

## レガシー EDA（歴史的）
アーカイブ参照として残す古いフリーウェア。新規プロジェクトでは KiCad / LibrePCB / Horizon を優先。

- http://www.freepcb.com/ — FreePCB（開発はほぼ停止）
- http://pcb.geda-project.org/ — gEDA PCB（歴史的な Unix PCB エディタ系統）

## OpenECraft
Apache-2.0。Rust 製のオープンソース電気 CAE エディタ：回路図、レポート、3D 盤レイアウト。デスクトップとウェブに対応し、MCP もサポート。

- https://openecraft.org/
- https://github.com/nilres/OpenECraft ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/nilres/OpenECraft.svg)
