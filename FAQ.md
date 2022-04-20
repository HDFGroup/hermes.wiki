# Frequently Asked Questions

- [What is the minimum version for GCC?](#what-is-the-minimum-version-for-GCC)
- [Spack installation fails. What should I do?](#spack-installation-fails-what-should-I-do)
- [Does Spack install HDF5 VFD for Hermes?](#does-spack-install-hdf5-vfd-for-hermes)
- [Will Google OR-Tools version 8.0 or above work?](#will-google-or-tools-version-80-or-above-work)
- [Can I run Hermes on Mac?](#can-i-run-hermes-on-mac)
- [Can I run Hermes on Chameleon JupyterLab Server?](#can-i-run-hermes-on-chameleon-jupyterlab-server)
- [Why do I get `mercury->fatal` error when I use `rpc_protocol = "ofi+verbs";` in configuration file?](#why-do-i-get-mercury-fatal-error-when-i-use-rpc_protocol--ofiverbs-in-configuration-file)
- [Why doesn't VFD work with HDF5 applications written in C?](#why-doesnt-vfd-work-with-hdf5-applications-written-in-c)
- [Why does CTest fail for Test #39 hermes_mpiio_adapter_test2_async?](#why-does-ctest-fail-for-test-39-hermes_mpiio_adapter_test2_async)

## What is the minimum version for GCC?

 Hermes requires C++17 features that are only available since GCC 7.3. C++17 support is enabled by default in GCC 11; it can be explicitly selected in earlier versions with the -std=c++17 command-line flag, or -std=gnu++17 to enable GNU extensions as well. See [C++17 Support in GCC](https://gcc.gnu.org/projects/cxx-status.html#cxx17) for the details. Use `spack install gcc` first if your system has GCC 4. It will install GCC 11 by default. Then, run `spack compiler find` to use the newly installed gcc.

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

## Will Google OR-Tools version 8.0 or above work?

  No. See [why](https://github.com/HDFGroup/hermes/issues/323). The `gortools` Spack package is a special package that runs a [custom Makefile](https://github.com/google/or-tools/blob/v7.7/makefiles/Makefile.third_party.unix.mk). The package is not part of the official Spack, either.

## Can I run Hermes on Mac?

  No. macOS lacks several system calls that Hermes components use:

  * fopen64 / fseeko64
  * O_DIRECT / O_TMPFILE
  * gethostbyname_r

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

## Why doesn't VFD work with HDF5 applications written in C?

  We can't use `H5dont_atexit` because it must be the first HDF5 API call in the application. By the time we get to our VFD, it is too late. A temporary workaround is to set the environment variable `GLOG_minloglevel=2`. This will skip logging messages less severe than ERROR, and avoid the code paths that cause the reading of a deleted object. See issue [#385](https://github.com/HDFGroup/hermes/issues/385) for the details.

## Why does CTest fail for Test #39 hermes_mpiio_adapter_test2_async?

  We don't know yet. It fails randomly 1 out of 10.
