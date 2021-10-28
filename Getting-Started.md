# Building Hermes

- Do I need to build Hermes? No. -> Docker containers.
- List the basic dependencies
- CMake & Spack
  - We don't repeat ourselves
  - See INSTALL.txt

# Deploying Hermes

- Configuring Hermes
  - [Details](./Hermes-Configuration)
- The role of MPI
- Adapters
- HDF5 Hermes VFD
- Native Hermes
  - Daemon mode

# Using Hermes

- [IOR](https://github.com/hpc/ior) - our sample app.
- In this case, adapters (POSIX, MPI-IO) are the way to go
  - HDF5 Hermes VFD is an option, but only for sequential and requires a small code change
