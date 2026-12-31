# 商用ソルバのスクリプトと入出力

[← README.ja.md に戻る](../../README.ja.md)

商用ソルバ（Nastran、Abaqus、LS-DYNA、ANSA）の入力／結果ファイルを読み書き・変換・自動化するライブラリとスクリプト。

## Nastran
BDF/OP2/OP4 ファイルのインタフェースライブラリ（pyNastran）；Nastran 入力デックのブラウザ（nastran-find）。

- https://github.com/SteveDoyle2/pyNastran ![](https://shvyac.github.io/b/SteveDoyle2/pyNastran.svg)
- https://github.com/setvisible/nastran-find ![](https://shvyac.github.io/b/setvisible/nastran-find.svg)

## Abaqus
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

## LS-DYNA
LS-DYNA のバイナリ結果ファイルを読む Python ライブラリ（qd）；binout と d3plot を高速に読む C/C++/Python ライブラリ（dynareadout）；MATLAB のリーダと実行ラッパ（matlab-lsdyna）。

- https://github.com/qd-cae/qd-cae-python ![](https://shvyac.github.io/b/qd-cae/qd-cae-python.svg) — アーカイブ済み
- https://pypi.org/project/dynareadout/ — PyPI（元の GitHub リポジトリは公開終了）
- https://github.com/svenholcombe/matlab-lsdyna ![](https://shvyac.github.io/b/svenholcombe/matlab-lsdyna.svg)

## ANSA / CalculiX
Beta CAE スイートをスクリプト化する Python ユーティリティ（qd-ansa）；Python から CalculiX の FEA モデルを自動構築（pycalculix）。

- https://github.com/qd-cae/qd-ansa-extension ![](https://shvyac.github.io/b/qd-cae/qd-ansa-extension.svg)
- https://github.com/spacether/pycalculix ![](https://shvyac.github.io/b/spacether/pycalculix.svg) — アーカイブ済み

## メッシュ変換
有限要素メッシュファイルを複数形式間で変換（FEconv）。対応する有限要素メッシュと解析結果を検証し、CAE 形式間で転送（caexfer）。

- https://github.com/victorsndvg/FEconv ![](https://shvyac.github.io/b/victorsndvg/FEconv.svg)
- https://github.com/cmccomb/caexfer ![](https://shvyac.github.io/b/cmccomb/caexfer.svg)

## Abaqus ユーザーサブルーチン
UMAT / UEL ユーザーサブルーチンの集まりと、Abaqus と Intel Fortran 環境の設定ガイド。

- https://github.com/jgomezc1/ABAQUS-US ![](https://shvyac.github.io/b/jgomezc1/ABAQUS-US.svg)
- https://github.com/ALandauer/ABAQUS_Subroutines ![](https://shvyac.github.io/b/ALandauer/ABAQUS_Subroutines.svg)
- https://github.com/WeilinDeng/ABAQUS ![](https://shvyac.github.io/b/WeilinDeng/ABAQUS.svg)
- https://github.com/song2001/abaqus-fortran-env-setup ![](https://shvyac.github.io/b/song2001/abaqus-fortran-env-setup.svg)
