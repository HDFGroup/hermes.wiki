# Frequently Asked Questions

- [What is the minimum version for GCC?](#what-is-the-minimum-version-for-GCC)
- [Spack installation fails. What should I do?](#spack-installation-fails-what-should-I-do)
- [Does Spack install HDF5 VFD for Hermes?](#does-spack-install-hdf5-vfd-for-hermes)
- [Will Google OR-Tools version 8.0 or above work?](#will-google-or-tools-version-80-or-above-work)
- [Can I run Hermes on Mac?](#can-i-run-hermes-on-mac)
- [Does Hermes run on Linux only?](#does-hermes-run-on-linux-only)
- [Can I run Hermes on Chameleon JupyterLab Server?](#can-i-run-hermes-on-chameleon-jupyterlab-server)
- [Why do I get `mercury->fatal` error when I use `rpc_protocol = "ofi+verbs";` in configuration file?](#why-do-i-get-mercury-fatal-error-when-i-use-rpc_protocol--ofiverbs-in-configuration-file)
- [Why does CTest fail for Test #39 hermes_mpiio_adapter_test2_async?](#why-does-ctest-fail-for-test-39-hermes_mpiio_adapter_test2_async)
- [Why does MPI Adapter fail to compile?](#why-does-mpi-adapter-fail-to-compile)

## What is the minimum version for GCC?

 GCC 11. Hermes requires C++17 features that are only available since GCC 7.3. C++17 support is enabled by default in GCC 11; it can be explicitly selected in earlier versions with the `-std=c++17` command-line flag or `-std=gnu++17` to enable GNU extensions as well. See [C++17 Support in GCC](https://gcc.gnu.org/projects/cxx-status.html#cxx17) for the details. Use `spack install gcc` first if your system has GCC 4. It will install GCC 12.2.0 by default. Then, run `spack compiler find` to use the newly installed gcc.

## Spack installation fails. What should I do?
  
  If Python throws `AttributeError: 'NoneType' object has no attribute 'version'` during spack installation, 

  1. try add `-d` option for `spack -d install hermes`.
  2. try to remove these two packages:
     * mochi-spack-packages/packages/flamestore
     * mochi-spack-packages/packages/py-mochi-tmci
  3. try `spack install or-tools  ^abseil-cpp@20200225.2` if OR-Tools installation fails.
     * gcc-11.2 can't build abseil-cpp@20200225.2.

## Does Spack install HDF5 VFD for Hermes?
  
  Yes. To build it with Spack, use `$spack install hermes+vfd`. 

  To use the latest 1.13 development version of HDF5, add `^hdf5@develop-1.13` (e.g., `$spack install hermes+vfd ^hdf5@develop-1.13`).

## Will Google OR-Tools version 8.0 or above work for the old (< 0.8) Hermes?

  No. See [why](https://github.com/HDFGroup/hermes/issues/323). The `gortools` Spack package is a special package that runs a [custom Makefile](https://github.com/google/or-tools/blob/v7.7/makefiles/Makefile.third_party.unix.mk). The package is not part of the official Spack, either.

## Can I run Hermes on Mac?

  No. macOS lacks several system calls that Hermes components use:

  * fopen64 / fseeko64
  * O_DIRECT / O_TMPFILE
  * gethostbyname_r
  * _STAT_VER

## Does Hermes run on Linux only?

  Yes. Hermes uses the fixed `/proc` code:
```
inline std::string GetFilenameFromFD(int fd) {
  char proclnk[kMaxPathLen];
  char filename[kMaxPathLen];
  snprintf(proclnk, kMaxPathLen, "/proc/self/fd/%d", fd);
  size_t r = readlink(proclnk, filename, kMaxPathLen);
  filename[r] = '\0';
  return filename;
}
```

## Can I run Hermes on Chameleon JupyterLab Server?

  No. Installation with Spack will fail due to gortools, which occupies too much disk space or resource. 
Unfortunately, there's no `pip` or `conda` package for Hermes that works with the `pip` installation of gortools.
Here's a typical output from Chameleon JupyterLab command line shell:
```
==> Installing gortools-7.7-hh4xx3x44bwbljgawm3lg7idkdh2lw6i
==> No binary for gortools-7.7-hh4xx3x44bwbljgawm3lg7idkdh2lw6i found: installing from source
==> Fetching https://github.com/google/or-tools/archive/v7.7.tar.gz
==> No patches needed for gortools
==> gortools: Executing phase: 'install'
./spack/share/spack/setup-env.sh: line 194: 18880 Killed                  spack install gortools@7.7
```

## Why do I get `mercury->fatal` error when I use `rpc_protocol = "ofi+verbs";` in configuration file?

 Such error occurs when `libfabric` is not compiled with `verbs` support. Try `spack install hermes ^libfabric fabrics=rxm,sockets,tcp,udp,verbs`.

## Why does CTest fail for Test #39 hermes_mpiio_adapter_test2_async?

  We don't know yet. It fails randomly 1 out of 10.

## Why does MPI Adapter fail to compile?

  The MPI-IO adapter only supports MPICH. 
Use `spack install mpi ^mpich` to install mpi.
Load it with `spack load mpi`.
