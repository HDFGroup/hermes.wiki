# Adding a new Heremes Adapter

  1. Create a new directory under the `adapter` directory.
 
# Customizing Data Placement Engine

  Data Placement Engine (DPE) is the heart of Hermes performance.
Developers may want to replace the default engine using different optimization algorithms.

## Codes for testing DPE

You can quickly check how DPE is tested.

* [test/dpe_optimization_test.cc](https://github.com/HDFGroup/hermes/blob/master/test/dpe_optimization_test.cc)

## Codes for calling Problem Solver

This is the code that you need to modify.

* [src/data_placement_engine.cc](https://github.com/HDFGroup/hermes/blob/master/src/data_placement_engine.cc)

If you look at the line 206 `Status result;` in MinimizeIoTimePlacement(), the default value of result is always `HERMES_SUCCESS` as defined in [src/hermes_status.h](https://github.com/HDFGroup/hermes/blob/master/src/hermes_status.h).

The goal is to assemble placement schema for BLOBs.
```
for (size_t i {0}; i < num_blobs; ++i) {
    PlacementSchema schema;
    // schema will have results from your problem solver.
    output.push_back(schema);
  }
```

### Steps for replacing OR-Tools-based Problem Solver

1. Replace the header file `#include "ortools/linear_solver/linear_solver.h"`.

