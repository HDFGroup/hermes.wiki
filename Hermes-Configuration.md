A sample configuration can be found [here](https://github.com/HDFGroup/hermes/blob/master/test/data/hermes_server.yaml).
You can test it with `ctest -V -I 8,8`.

We also provide Hermes configurations we use with a few systems to which you
might have access:

- [Ares (IIT)](https://github.com/HDFGroup/hermes/blob/master/test/data/ares.yaml)
- [Frontera (TACC)](https://github.com/HDFGroup/hermes/tree/master/test/data) (Coming soon.)

Bear in mind that a suitable Hermes configuration also depends on
applications' I/O workload and not just the configuration of the
underlying machine.
