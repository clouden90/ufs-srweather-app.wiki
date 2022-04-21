# Summary of the available testing capabilities within the UFS components:

| Apps          | build test (within ufs-weather model)          | unit test | integration test        | check encoding                              |
| ------------- |:-------------:       | :----------: |   :----------:              | :----------:                                |
| CCPP          |                   |   CCPP-SCM |            |   ccpp-physics & ccpp-framework       | 
| UPP           |                   |                 | Regression test          |                                           |
| fv3atm (atmos_cubed_sphere+ccpp+upp)        |  -DAPP=ATM      |    | Regression test   |                                           |
| mom6          |  -DAPP=NG-GODAS | mom6-examples   | Regression test   |            code coverage                               |
| cice6         |  -DAPP=NG-GODAS | gx3 test case   | Regression test  |                          code coverage                  |
| WW3         |  -DAPP=ATMW |    | Regression test  |                          code coverage                  |
| GOCART |  -DAPP=ATMAERO |    | Regression test  |                         |
| stochastic_physics         |  -DAPP=ATM |  stoch_unit_tests  | Regression test  |                         |
