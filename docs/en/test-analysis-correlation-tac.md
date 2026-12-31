# Test-Analysis Correlation (TAC)

[← Back to README](../../README.md)

Tools for correlating CAE results with physical tests — measurement data, experimental modal analysis, and model updating.

## Test & simulation data management

#### asammdf
Fast Python reader/writer/GUI for ASAM MDF/MF4 measurement files (automotive/aerospace rigs, CAN/LIN).

- https://github.com/danielhrisca/asammdf ![](https://shvyac.github.io/b/danielhrisca/asammdf.svg)
- https://asammdf.readthedocs.io/

#### MDSplus
Hierarchical experiment/simulation data trees; originated in fusion research, used broadly for correlating sim vs. test.

- https://mdsplus.org/
- https://github.com/MDSplus/mdsplus ![](https://shvyac.github.io/b/MDSplus/mdsplus.svg)

#### openMDM / odsbox
Eclipse ASAM ODS measurement data management (openMDM); Python ODS REST wrapper (odsbox).

- https://openmdm.org/
- https://github.com/peak-solution/odsbox ![](https://shvyac.github.io/b/peak-solution/odsbox.svg)

#### SciDataTool
Unified scientific field storage/postprocessing (time/space/frequency) for comparing sim vs. test signals.

- https://github.com/Eomys/SciDataTool ![](https://shvyac.github.io/b/Eomys/SciDataTool.svg)

## Experimental modal analysis (EMA / OMA)

#### pyEMA / sdypy-EMA / pyOMA2 / OpenModal
Modal parameter extraction from FRFs (LSCF/LSFD); SDyPy successor; output-only OMA (SSI/FDD); full-GUI EMA suite.

- https://github.com/ladisk/pyEMA ![](https://shvyac.github.io/b/ladisk/pyEMA.svg)
- https://github.com/sdypy/sdypy-EMA ![](https://shvyac.github.io/b/sdypy/sdypy-EMA.svg)
- https://github.com/dagghe/pyOMA2 ![](https://shvyac.github.io/b/dagghe/pyOMA2.svg)
- https://www.openmodal.com/ — https://github.com/openmodal/OpenModal ![](https://shvyac.github.io/b/openmodal/OpenModal.svg)

#### pyFRF / pyUFF
FRF estimators (H1/H2/Hv) from time signals; UFF Dataset 58/55/2411/2412 I/O for CAT ↔ CAE interchange.

- https://github.com/ladisk/pyFRF ![](https://shvyac.github.io/b/ladisk/pyFRF.svg)
- https://github.com/ladisk/pyuff ![](https://shvyac.github.io/b/ladisk/pyuff.svg)

## Correlation metrics & model updating

#### SDynPy / SMAC
Sandia structural dynamics Python (MAC/COMAC, FRF, curve-fitting); MATLAB modal curve-fitter (SMAC).

- https://sandialabs.github.io/sdynpy/ — https://github.com/sandialabs/sdynpy ![](https://shvyac.github.io/b/sandialabs/sdynpy.svg)
- https://github.com/sandialabs/SMAC ![](https://shvyac.github.io/b/sandialabs/SMAC.svg)

#### pyFBS
Frequency-Based Substructuring and Transfer Path Analysis — couple measured FRFs with FEA components.

- https://pyfbs.readthedocs.io/
- https://gitlab.com/pyFBS/pyFBS

#### Dakota / PyDynamic
Sandia optimization/UQ/model calibration toolkit; PTB/NPL dynamic measurement uncertainty propagation.

- https://dakota.sandia.gov/ — https://github.com/snl-dakota/dakota ![](https://shvyac.github.io/b/snl-dakota/dakota.svg)
- https://pydynamic.readthedocs.io/ — https://github.com/PTBresearch/PyDynamic ![](https://shvyac.github.io/b/PTBresearch/PyDynamic.svg)

## Domain-specific validation

#### ROSS / OpenFAST / FEBio
Rotordynamics FEM with measured-response comparison (ROSS); NLR (formerly NREL) wind-turbine aero-servo-elastic validation (OpenFAST); biomechanics V&V (FEBio).

- https://ross.readthedocs.io/ — https://github.com/petrobras/ross ![](https://shvyac.github.io/b/petrobras/ross.svg)
- https://openfast.readthedocs.io/ — https://github.com/OpenFAST/openfast ![](https://shvyac.github.io/b/OpenFAST/openfast.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)
