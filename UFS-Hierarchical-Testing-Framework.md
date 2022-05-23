# UFS Hierarchical Testing Framework
The goals of the UFS hierarchical testing framework are to proved:

* A common infrastructure for testing physics developments that works across all temporal and spatial scales and facilitates as efficient R2O pipeline;
* Simple-to-complex, lower-res-to-higher-res testing;
* A framework for evidenced-based decision making;
* Streamlined testing to accelerate transfer of worth improvements into operations;
* The framework should be user-friendly and well-documented, and be feasible for the community (e.g. graduate students and researchers from universities).

In short, a hierarchical testing framework (**HTF**) is needed for R&D at both universities and partner agencies so that testing of innovations is relevant for potential future R2O. Also **the HTF can be used for parameters tuning, process studies, sanity checks of codes, and idealized testing.**

![htf](https://user-images.githubusercontent.com/30629225/169721353-e81e7107-59fb-478a-8093-96409a69607b.png)


Based on the goals listed above, we could consider a hierarchical testing framework like the one described above, with **the capabilities of turning on/off individual components/changing resolutions/modifying physical suites.** This will allow the developers/users to see which combinations work well (see examples below)

<img width="2111" alt="image" src="https://user-images.githubusercontent.com/30629225/169705463-f3914d14-7274-4140-ac91-7c43a08e9849.png">

# Proposed UFS HTF Capabilities (use UFS SRW app as an example):
* User-friendly for BOTH model development and production runs;
* Capability to test individual components(functions) within fv3atm (e.g. CCPP-SCM, UPP, stoch);
* Capability to create user customizations (e.g. Input parameter and source code modifications);
* Capability to integrate with a workflow engine or use its own workflow dependency generator (e.g. UFS SRW or MRW App);
* Provides user-friendly port of model to new machines (HPC, cloud system, Linux clusters and even personal laptops);
* HTF provides model component and coupled regression testing capabilities (future plan);
* Demo: [Example](https://github.com/clouden90/ufs-srweather-app/tree/ctest/test#ctest-for-hierarchical-testing-framework-htf)



# Summary of the available testing capabilities within the existing UFS components

Table:

| Apps          | build test (within ufs-weather model)          | unit test | integration test        | check encoding                              |
| ------------- |:-------------:       | :----------: |   :----------:              | :----------:                                |
| CCPP          |                   |   CCPP-SCM |            |   physics & framework       | 
| UFS_UTILS     |                   |       ctest (27)          |           |                                           |
| UPP           |                   |                 | Regression test          |                                           |
| FMS           |                   |                 | AM4 Regression test          |   Checks code for line lengths, tabs, and trailing whitespace                                        |
| fv3atm        |  -DAPP=ATM      |    | Regression test (85)   |                                           |
| mom6          |  -DAPP=NG-GODAS | mom6-examples   | Regression test (13)   |            code coverage                               |
| cice6         |  -DAPP=NG-GODAS | gx3 test case   | Regression test (13)  |                          code coverage                  |
| WW3         |  -DAPP=ATMW |    | Regression test (2)  |                                            |
| GOCART |  -DAPP=ATMAERO |    | Regression test (1)  |                         |
| stochastic_physics         |  -DAPP=ATM |  stoch_unit_tests  | Regression test  |                         |
| HYCOM         |  -DAPP=HAFS-ALL |  hycom-examples  | Regression test  |                         |

Excel sheet for UFS apps and components: [here](https://docs.google.com/spreadsheets/d/1oVGR35qiJvkjRcYSNxPMnK_8M0XtnY57/edit?usp=sharing&ouid=101609326917832572254&rtpof=true&sd=true)

Excel sheet for 129 RT cases: [here](https://docs.google.com/spreadsheets/d/15m9v5_veGaF-UwP7DEEB-lucQrNjidWudYcmaEcF7_E/edit?usp=sharing)

[Assessment of the testing requirements for the UFS model](https://docs.google.com/document/d/1UO-jblkB07vgBfguaSoA2NtNEpIwFijM/edit?usp=sharing&ouid=101609326917832572254&rtpof=true&sd=true)

The regression tests used to maintain software integrity as innovations are added. Currently there are totally 129 regression tests in ufs-weather-model repo, and [here](https://docs.google.com/spreadsheets/d/15m9v5_veGaF-UwP7DEEB-lucQrNjidWudYcmaEcF7_E/edit?usp=sharing) is the excel sheet to summarize all the 129 RT cases.

The operational requirement test (opnReqTest) addresses an aspect of the requirements new implementations should satisfy for operational usage, and uses the same testing framework used by the regression test. Currently the opnReqTest supports the following test cases: `thr`, `mpi`, `dcp`, `rst`, `bit`, and `dbg`. More details can be found [here](https://ufs-weather-model.readthedocs.io/en/latest/BuildingAndRunning.html#using-the-operational-requirement-test-script).

Currently the ufs-weather model repo (under tests/auto) contains a auto-RT script which allow one to run RT cases automatically on NOAA tier-1 machines. Also there is a CI automation script allows the code managers to check pull requests. 

Additionally, [the catalog of case studies for UFS Weather model](https://ufs-case-studies.readthedocs.io/en/develop/Intro.html) aims at facilitating the development and improvement of NOAA operational modeling systems by making available datasets and codes that allow researchers to configure and run the Unified Forecast System (UFS) for a number of cases that represent known biases of the NOAA operational Global Forecast System (GFS). Currently there are ~10 test cases that offer both global and regional domain configurations of the case studies to provide flexibility to users.


## CCPP
The Common Community Physics Package (CCPP) is designed to facilitate the implementation of physics innovations in state-of-the-art atmospheric models, the use of various models to develop physics, and the acceleration of transition of physics innovations to operational NOAA models. 

There are two distinct parts to the CCPP: a library of physical parameterizations ([CCPP-Physics](https://github.com/NCAR/ccpp-physics)) that conforms to selected standards, and an infrastructure ([CCPP-Framework](https://github.com/NCAR/ccpp-framework)) that enables connecting the physics to a host model. 

Currently, CCPP single-column model ([CCPP-SCM](https://github.com/NCAR/ccpp-scm)) can serve as the simplest example/unit test for using the CCPP and its framework in an atmospheric model. Several cases are included in the develop repository to serve as examples for users to create their own and for basic research:
* Tropical Warm Pool – International Cloud Experiment (TWP-ICE) (maritime deep convection)
* Atmospheric Radiation Measurement (ARM) Southern Great Plains (SGP) Sum- mer 1997 (continental deep convection)
* Atlantic Stratocumulus Transition EXperiment (ASTEX) (maritime stratocumulus- to-cumulus transition)
* Barbados Oceanographic and Meteorological EXperiment (BOMEX) (maritime shal- low convection)
* Large eddy simulation ARM Symbiotic Simulation and Observation (LASSO) for May 18, 2016 (continental shallow convection)
* UFS initial conditions for 38.1 N, 98.5 W (central Kansas) for 00Z on Oct. 3, 2016 with Noah variables on the C96 FV3 grid (single column ufs replay)

## UFS_UTILS
This [UFS_UTILS](https://github.com/ufs-community/UFS_UTILS) contains the utilities (under the sorc directory) that can be used to generate IC/BC/orography/surface climatology files for the UFS model.

Currently, the UFS_UTILS repo contains 27 ctests (unit tests) to cover most of the utilities.

## UPP
The Unified Post Processor ([UPP](https://github.com/NOAA-EMC/UPP/tree/develop)) software package is a software package designed to generate useful products from raw model output. Output from the UPP is in National Weather Service (NWS) and World Meteorological Organization (WMO) GRIB2 format and can be used directly by visualization, plotting, or verification packages, or for further downstream post-processing, e.g. statistical post-processing techniques.

Currently, UPP repo only contains a simple build test by using github action workflow, but it is possible to test the UPP by using the regression test cases within the ufs-weather-model.

## FMS
The Flexible Modeling System ([FMS](https://github.com/NOAA-GFDL/FMS)) is a software framework for supporting the efficient development, construction, execution, and scientific interpretation of atmospheric, oceanic, and climate system models.The FMS repository[hpc-stack](https://github.com/NOAA-EMC/hpc-stack) contains a CI workflow to check/build/run regression tests for the FMS repository.

The FMS submodule has been moved out of the ufs-weather-model repository, it is built as a library under hpc-stack and used as a prebuilt library in ufs-weather-model build system.

## fv3atm
This repository contains a driver and key subcomponents of the atmospheric component of the NOAA's [Unified Forecast System (UFS)](https://ufscommunity.org/) weather model.

fv3atm contains several subcomponents:
 - The Finite-Volume Cubed-Sphere (FV3) dynamical core, originally from the [Geophysical Fluid Dynamics Laboratory (https://www.gfdl.noaa.gov/).
 - The Common Community Physics Package (CCPP) supported by the[Developmental Testbed Center (DTC)](https://dtcenter.org/community-code/common-community-physics-package-ccpp),including:
   - [CCPP Framework](https://github.com/NCAR/ccpp-framework).
   - [CCPP Physics](https://github.com/NCAR/ccpp-physics)
 - wrapper code to call [UFS stochastic physics](https://stochastic-physics.readthedocs.io/en/latest/)
 - The io code handles netCDF I/O.
 - The Unified Post Processor ([UPP](https://github.com/NOAA-EMC/UPP/tree/develop)) handles inline post processing (e.g. nc to GRIB2).
 - The cpl coupler code connects the different components and allows them to communicate.

Currently, there is no "unit test" for fv3atm, but it is possible to test it by using the ATM standalone [regression tests](https://docs.google.com/spreadsheets/d/15m9v5_veGaF-UwP7DEEB-lucQrNjidWudYcmaEcF7_E/edit?usp=sharing) (`-DAPP=ATM`). There are ~85 ATM standalone cases within the current ufs-weather model with different configurations (e.g. grid resolutions, physical suites, regional/global domain ...etc).

## stochastic_physics
[stochastic_physics](https://github.com/noaa-psd/stochastic_physics.git) contains the stochastic physics pattern generator for the Unified Forecast System. Currently it have standalone unit test cases under `stochastic_physics/unit_tests.

## mom6
[mom6](https://github.com/NOAA-EMC/MOM6) is the ocean component of the UFS weather model. Several model test configurations (TCs) are supported, and are based on configurations in the [MOM6-examples](https://github.com/NOAA-GFDL/MOM6-examples/wiki) repository (e.g. [Unit testing of various model components](https://github.com/NOAA-GFDL/MOM6-examples/tree/dev/gfdl/ocean_only/unit_tests), A low-resolution version of the benchmark configuration, ...etc) More details can be found [here](https://github.com/NOAA-EMC/MOM6/tree/dev/emc/.testing). It is also possible to test mom6 using the NG-GODAS apps within the ufs-weather model (`-DAPP=NG-GODAS`).

## cice6
[cice6](https://github.com/NOAA-EMC/CICE/tree/emc/develop) is the sea-ice component of the UFS weather model. The cice6 (and [icepack](https://github.com/CICE-Consortium/Icepack)) has CI workflow to do automatic build/check/test (travis_suite) for the model. It is also possible to test cice6 using the NG-GODAS apps within the ufs-weather model (`-DAPP=NG-GODAS`).

cice6 contains [IcePack](https://github.com/CICE-Consortium/Icepack) (the column physics of the sea ice model CICE). It also has CI workflow to do automatic build/check/test (travis_suite) for the sea-ice thermodynamics (no motion) part.

## ww3
[ww3](https://github.com/NOAA-EMC/WW3/tree/d00e431a28a4225fdd8f8303e1c12b5a01e0d85e) WAVEWATCH III is a community wave modeling framework that includes the latest scientific advancements in the field of wind-wave modeling and dynamics. It has standalone regtests (under `regtests/bin/run_cmake_test`). I is also possible to test ww3 using the ATMW mode within the ufs-weather model (`-DAPP=ATMW`).

## GOCART
[GOCART](https://github.com/GEOS-ESM/GOCART/tree/main) is aa aerosol model including process library and framework interfaces (MAPL, NUOPC, and CCPP). Currently there is no standalone test case for GOCART, but it is possible to test GOCART using the ATM-GOCART mode within the ufs-weather model (`-DAPP=ATMAERO`).

## CMEPS
[CMEPS](https://github.com/NOAA-EMC/CMEPS) is NUOPC based Community Mediator for Earth Prediction Systems. Currently there is no standalone test case for CMEPS, but it is possible to test it using ufs coupled model regression tests.

## CDEPS
[CDEPS](https://github.com/NOAA-EMC/CDEPS/tree/develop) is a Community Data Models for Earth Prediction Systems. Currently there is no standalone test case for CDEPS, but it is possible to test it using ufs datm model regression tests (e.g. `-DAPP=NG-GODAS`).

## HYCOM
[HYCOM](https://github.com/HYCOM) is the ocean component for the Hurricane Analysis Forecast System (HAFS). Several model test configurations are supported, and configurations can be found in the [HYCOM-examples](https://github.com/HYCOM/HYCOM-examples) repository. It is also possible to test hycom using the HAFS apps with the datm model (`-DAPP=HAFS-ALL`, case: hafs_regional_datm_cdeps).