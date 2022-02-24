The HDF5 file format describes how HDF5 data structures and dataset raw data are mapped to a linear format address space and the HDF5 library implements that bidirectional mapping in terms of an API. However, the HDF5 format specifications do not indicate how the format address space is mapped onto storage.

Since early versions of HDF5 it became apparent that users want the ability to map the format address space onto different types of storage (a single file, multiple files, local memory, global memory, network distributed global memory, a network protocol, etc.) with various types of maps. Therefore, a **Virtual File Layer** API is being implemented which will allow application teams or departments to design and implement their own mapping between the HDF5 format address space and storage, with each mapping being a separate **file driver** (possibly written in terms of other file drivers).

Here providing Hermes VFD (Virtual File Driver), the HDF5 application can take advantage of deep, distributed storage hierarchies by using Hermes buffering system. To map between the HDF5 format address space and Hermes space, Hermes VFD achieves: 1. Leverage Metadata/data of VFL for better performance; 2. Providing hierarchical buffering system to HDF5 users without interception (no LD_PRELOAD); 3. The capability to build *.h5 file at file close time as user intended.

## Mapping in Hermes VFD
[[/images/Hermes_VFD.png|Hermes VFD Paged Mapping]]

We use paged mapping to map between the HDF5 format address space and Hermes space. The user can choose desired page size in the provided API `H5Pset_fapl_hermes(hid_t fapl_id, hbool_t persistence, size_t page_size)`. The contiguous address is mapped to multiple pages. The page number is calculated by address/page_size. Such that the first and last page may not be fully occupied by useful data. The page number is used as blob name in Hermes system. In this paged size mapping method, each blob is of the same size.

## How to use Hermes buffering system by HDF5 application
If the HDF5 application would like to use Hermes buffering system, they can simply add the API `H5Pset_fapl_hermes(hid_t fapl_id, hbool_t persistence, size_t page_size)`. The first parameter `fapl_id` is the output of `H5Pcreate(H5P_FILE_ACCESS)`. The second parameter `persistence` indicates user's intention of generated .h5 file or not. The third parameter `page_size` is the size of each page/blob used in Hermes system. 

### Split metadata and data
HDF5 provides the capability to split data and metadata by the API `H5Pset_fapl_split`, and different VFD can be used for metadata and data. For example, metadata and data can use different page size for performance optimization, or metadata uses core VFD and data uses Hermes VFD. 

### Performance evaluation by [hdf5-iotest](https://github.com/jya-kmu/hdf5-iotest/tree/hermes-vfd)
We show the performance results of [hdf5-iotest](https://github.com/jya-kmu/hdf5-iotest/tree/hermes-vfd) with different VFDs and configurations. We used Hermes **SCRATCH** mode in the test, which means all data is written to and read from Hermes buffering system, without touching parallel file system(PFS). All of the results greatly outperform the baseline execution time of 21,024 seconds by PFS shown in the first figure. Hermes buffering system consists of RAM and NVMe SSD in this result. If we zoom into this figure and focus on the right side, which presents the second figure. Comparing the performance between different combinations of page size for metadata and data, and with different VFDs, it shows that using core VFD for metadata achieves better performance in our tests. The experiment is done on the IIT cluster Ares.

[[/images/VFD_perf.png|Hermes VFD Performance (with baseline) of hdf5-iotest]]
[[/images/VFD_perf2.png|Hermes VFD Performance of hdf5-iotest]]

### Pluggable Hermes VFD
[Hermes VFD](https://github.com/HDFGroup/hermes/tree/master/adapter/vfd) is built as a plugin library that is external to HDF5.

### How to use Hermes VFD in hdf5-iotest
It provides the [steps](https://github.com/HDFGroup/hermes/tree/master/benchmarks/HermesVFD) to setup hdf5-iotest with Hermes.


