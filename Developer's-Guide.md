# Customizing Data Placement Engine

  Data Placement Engine (DPE) is the heart of Hermes performance.
Developers may want to replace the default engine using different optimization algorithms.

## Codes for testing DPE

You can quickly check how DPE is tested.

* [test/dpe_optimization_test.cc](https://github.com/HDFGroup/hermes/blob/master/test/dpe_optimization_test.cc)

## Codes for calling Problem Solver

This is the code that you need to modify.

* [src/data_placement_engine.cc](https://github.com/HDFGroup/hermes/blob/master/src/data_placement_engine.cc)

