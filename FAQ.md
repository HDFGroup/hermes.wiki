# Frequently Asked Questions

- [What is the minimum version for GCC?](#what-is-the-minmu-version-for-GCC)

## What is the minimum version for GCC?

 Hermes requires C++17 features. C++17 features are available since GCC 5. This mode is the default in GCC 11; it can be explicitly selected with the -std=c++17 command-line flag, or -std=gnu++17 to enable GNU extensions as well. See [C++17 Support in GCC](https://gcc.gnu.org/projects/cxx-status.html#cxx17) for the details.