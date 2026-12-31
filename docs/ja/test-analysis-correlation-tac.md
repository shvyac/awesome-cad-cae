# 試験と解析の相関（TAC）

[← README.ja.md に戻る](../../README.ja.md)

CAE 結果と実機試験を突き合わせるためのツール — 計測データ、実験モード解析、モデル更新。

## 試験・シミュレーションデータ管理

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

## 実験モード解析（EMA / OMA）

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

## 相関指標とモデル更新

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

## ドメイン固有の検証

#### ROSS / OpenFAST / FEBio
計測応答比較付きロータダイナミクス FEM（ROSS）；NLR（旧 NREL）風力タービンの空力・サーボ・弾性検証（OpenFAST）；生体力学 V&V（FEBio）。

- https://ross.readthedocs.io/ — https://github.com/petrobras/ross ![](https://shvyac.github.io/b/petrobras/ross.svg)
- https://openfast.readthedocs.io/ — https://github.com/OpenFAST/openfast ![](https://shvyac.github.io/b/OpenFAST/openfast.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)
