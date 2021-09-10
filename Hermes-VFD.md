The HDF5 file format describes how HDF5 data structures and dataset raw data are mapped to a linear format address space and the HDF5 library implements that bidirectional mapping in terms of an API. However, the HDF5 format specifications do not indicate how the format address space is mapped onto storage.

Since early versions of HDF5 it became apparent that users want the ability to map the format address space onto different types of storage (a single file, multiple files, local memory, global memory, network distributed global memory, a network protocol, etc.) with various types of maps. Therefore, a **Virtual File Layer** API is being implemented which will allow application teams or departments to design and implement their own mapping between the HDF5 format address space and storage, with each mapping being a separate **file driver** (possibly written in terms of other file drivers).

Here providing Hermes VFD, the HDF5 application can take advantage of deep, distributed storage hierarchies by using Hermes buffering system. To map between the HDF5 format address space and Hermes space, Hermes VFD achieves: 1. Leverage Metadata/data of VFL for better performance; 2. providing hierarchical buffering system to HDF5 users without interception (no LD_PROLOAD); 3. the capability to build .h5 file as user intended.

## Mapping in Hermes VFD
[[/images/Hermes_VFD.png|Hermes VFD Paged Mapping]]

We use paged mapping to map between the HDF5 format address space and Hermes space. The user can choose desired page size in the provided API `H5Pset_fapl_hermes(hid_t fapl_id, hbool_t persistence, size_t page_size)`. The contiguous address is mapped to multiple pages. The page number is calculated by address/page_size. Such that the first and last page may not be fully occupied by useful data. The page number is used as blob name in Hermes system. In this paged size mapping method, each blob is of the same size.

If the HDF5 applications would like to use Hermes buffering system, they can simply add the API `H5Pset_fapl_hermes(hid_t fapl_id, hbool_t persistence, size_t page_size)`. The first parameter `fapl_id` is the output of `H5Pcreate(H5P_FILE_ACCESS)`. The second parameter `persistence` indicates user's intention of generated .h5 file. The third parameter `page_size` is the size of each page/blob. 


