# Building Hermes

- Do I need to build Hermes? No. -> Docker containers.
- List the basic dependencies
- CMake & Spack
  - We don't repeat ourselves
  - See INSTALL.txt

# Deploying Resources

Hermes is an *application extension*. Storage resources are deployed under
Hermes control by

1. Configuring Hermes for your system *and* application
   - [Details](./Hermes-Configuration)
2. Making your application "Hermes-aware"

An application can be made aware of Hermes in at three different ways:

- Through Hermes *adapters*, `LD_PRELOAD`-able shared libraries which intercept
  common I/O middleware calls such as UNIX STDIO, POSIX, and MPI-IO
- Through an HDF5 virtual file driver (VFD)
- By directly targeting the Hermes native API

These options represent different use cases and trade-offs, for example, with
respect to expected performance gains and required code change.


## The role of MPI

## Hermes Daemon Mode

# Using Hermes

- [IOR](https://github.com/hpc/ior) - our sample app.
- In this case, adapters (POSIX, MPI-IO) are the way to go
  - HDF5 Hermes VFD is an option, but only for sequential and requires a small code change
