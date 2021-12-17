A sample configuration can be found [here](https://github.com/HDFGroup/hermes/blob/master/test/data/hermes.conf).

We also provide Hermes configurations we use with a few systems to which you
might have access:

- [Ares (IIT)](https://github.com/HDFGroup/hermes/blob/master/test/data/ares.conf)
- [Frontera (TACC)](https://github.com/HDFGroup/hermes/tree/master/test/data)

Bear in mind that a suitable Hermes configuration also depends on
applications' I/O workload and not just the configuration of the 
underlying machine.

There is a single configuration file, but we have broken it up into sections for
legibility.  A Hermes configuration file consists of a set of parameter/value
assignments terminated by a semicolon `;` character:
```
parameter = value;
```

Most values are scalars, but there are a few list values among them.

The parameters can be supplied in any order as long as there is no
conflict due to parameter interdependencies. For example, if the length of
a list-valued parameter depends on the value of another parameter,
then this parameter must precede the list-valued parameter.

Hermes will attempt to use default values for any unspecified parameters
and return an error if the supplied configuration is inconsistent with
the defaults.

For parameters that have units, the unit is usually indicated in the parameter
name. Parameters that represent sizes in bytes have multiple versions with different
suffixes to simplify calculations (e.g., `capacities_bytes`, `capacities_kb`, `capacities_mb`,
and `capacities_gb`). Only one of these version may be specified in a given configuration file. If 2
or more are supplied, Hermes throws an error.

### Resource Limits

| Parameter                              | Description                                                                        |
|----------------------------------------|------------------------------------------------------------------------------------|
| `max_buckets_per_node`                 | The maximum number of buckets that can be created per node.                        |
| `max_vbuckets_per_node`                | The maximum number of virtual buckets that can be created per node.                |
| `system_view_state_update_interval_ms` | The interval in milliseconds at which Hermes updates the global system view state. |

#### Defaults
```
max_buckets_per_node = 16;
max_vbuckets_per_node = 8;
system_view_state_update_interval_ms = 100;
```

When using a Hermes adapter, such as POSIX or UNIX STDIO, files are mapped to
buckets, and `max_buckets_per_node` will limit the number of files that
can be mapped. In other words, setting this number to a value smaller than the
anticipated number of simultaneously opened files (in a node) is likely
to produce erroneous application behavior.

Setting `system_view_state_update_interval_ms` value too small will create
substantial synchronization overhead. Setting this value too large will give
nodes a false sense of available resources, and, for example, lead to
poorly-informed data placement decisions.

### Data Placement

| Parameter                  | Description                                                                                                                                                                                                  |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `default_placement_policy` | The default data placement policy. Valid string values include `"Random"`, `"RoundRobin"`, and `"MinimizeIoTime"`.                                                                                           |
| `default_rr_split`         | If the default data placement policy is `"RoundRobin"`, instruct Hermes to split blobs into a random number of smaller blobs. Use a value of `1` (true) to enable this behavior, and `0` (false) to disable. |

#### Defaults
```
default_placement_policy = "MinimizeIoTime";
default_rr_split = 0;
```

### Buffer Organizer

| Parameter                      | Description                                                                                                                |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| `num_buffer_organizer_retries` | The number of times the buffer organizer will attempt to place a blob from swap space into the hierarchy before giving up. |
| `buffer_organizer_num_threads` | The positive number of threads used in the background organization of internal Hermes buffers.                             |

#### Defaults
```
num_buffer_organizer_retries = 3;
buffer_organizer_num_threads = 4;
```

### Devices

| Parameter          | Description                                                                                                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `num_devices`      | The number of buffering tiers available. For example, RAM, NVMe, burst buffer, and parallel file system would be 4 tiers.                                                                                                           |
| `bandwidths_mbps`  | The Maximum theoretical bandwidth in MiB/sec (as advertised by the manufacturer) for each device                                                                                                                                    |
| `latencies_us`     | The Latency in microseconds (as advertised by the manufacturer) for each device                                                                                                                                                     |
| `capacities_bytes` | The maximum buffering capacity in bytes for each device
|
| `capacities_kb` | The maximum buffering capacity in KiB for each device
|
| `capacities_mb`    | The maximum buffering capacity in MiB for each device                                                                                                                                                                               |
| `capacities_gb` | The maximum buffering capacity in GiB for each device
|
| `block_sizes_bytes`   | The size of the smallest available buffer in bytes for each device                                                                                                                                                                    |
| `block_sizes_kb`   | The size of the smallest available buffer in KiB for each device                                                                                                                                                                    |
| `block_sizes_mb`   | The size of the smallest available buffer in MiB for each device                                                                                                                                                                    |
| `block_sizes_gb`   | The size of the smallest available buffer in GiB for each device                                                                                                                                                                    |
| `mount_points`     | The device mount point for each device. The RAM mount point should be the empty string. For block devices, this is the directory where Hermes will create buffering files. For object storage or cloud targets, this will be a URL. |
| `is_shared_device` | A list of length `num_devices` indicating if a given device is shared among nodes, value `1`, (e.g., burst buffers), or value `0`, if it is node-local (e.g., local NVMe).                                                          |
| `swap_mount`       | The mount point of a PFS or object store for swap space, in the event that Hermes buffering capacity is exhausted.                                                                                                                  |

Note that the values must be lists of length `num_devices`, and the device order is
assumed to be consistent between the lists.

#### Defaults
```
num_devices = 4;
bandwidths_mbps = {6000.0, 300.0, 150.0, 70.0};
latencies_us = {15.0, 250000.0, 500000.0, 1000000.0};
capacities_mb = {50, 50, 50, 50};
block_sizes_kb = {4, 4, 4, 4};
mount_points = {"", "./", "./", "./"};
is_shared_device = {0, 0, 0, 0};
swap_mount = "./";
```

**Recommendation:** In general, `block_size_kb` should be the page size of your
system for byte-addressable storage or the block size of the storage device for
block addressable storage.



### Buffer Management

For each device, we must choose buffer granularities, i.e., how the available
buffering capacity is split into pools of fixed-size buffers. A slab is a set of
buffers of a given size and is measured in multiples of the device block size.
Typically, there are multiple slabs per device.

| Parameter                  | Description                                                                                                                                                                                                                                                                                                                                                |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `num_slabs`                | A list of size `num_devices` that lists the number of slabs per device.                                                                                                                                                                                                                                                                                    |
| `slab_unit_sizes`          | For each device and slab, the list `slab_unit_sizes` contains the buffer size for that slab, specified as a multiple of the device's block size, `block_sizes_kb`. `slab_unit_sizes` is a list of lists. The length of the outer list is `num_devices`, the length of the slab sizes for an individual device is the value of `num_slabs` for that device. |
| `desired_slab_percentages` | For each device and slab, the list `desired_slab_percentages` contains the percentage of that slab of total device capacity. Portions must be non-negative and, for each device, their sum must be equal to 1.                                                                                                                                                |

#### Defaults
```
num_slabs = {4, 4, 4, 4};
slab_unit_sizes =  {
  {1, 4, 16, 32},
  {1, 4, 16, 32},
  {1, 4, 16, 32},
  {1, 4, 16, 32}
};
desired_slab_percentages = {
  {0.25, 0.25, 0.25, 0.25},
  {0.25, 0.25, 0.25, 0.25},
  {0.25, 0.25, 0.25, 0.25},
  {0.25, 0.25, 0.25, 0.25},
};
```

The number and sizing of slabs can be related to an application's I/O request
sizes. I/O profiling tools, such as [Darshan](https://www.mcs.anl.gov/research/projects/darshan/),
can be used to obtain a size vs. frequency distribution of I/O requests.
Using this distribution as the basis for determining the number and size
of slabs is a good starting point. 100% accuracy is not required.
We like coin-selection as a metaphor to describe the challenge.
Given a total amount (device buffering capacity), how should this amount be
broken down into pennies, nickels, quarters, etc., so that we can
"conveniently" express the prices (I/O access) of a basket of purchases
(total application I/O)?

### Hermes Memory Management

The following 4 values must add up to 1.

| Parameter                          | Description                                                                    |
|------------------------------------|--------------------------------------------------------------------------------|
| `buffer_pool_arena_percentage`     | The percentage of Hermes memory to reserve for RAM buffers.                    |
| `metadata_arena_percentage`        | The percentage of Hermes memory to reserve for metadata.                       |
| `transfer_window_arena_percentage` | The percentage of Hermes memory to reserve for data transfers between devices. |
| `transient_arena_percentage`       | The percentage of Hermes memory to reserve for short term storage.             |

#### Defaults
```
buffer_pool_arena_percentage = 0.85;
metadata_arena_percentage = 0.04;
transfer_window_arena_percentage = 0.08;
transient_arena_percentage = 0.03;
```

### RPC Management

| Parameter                | Description                                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `rpc_server_base_name`   | The base hostname for the RPC servers.                                                                                                                                                                                                                                                                                                                                                         |
| `rpc_server_suffix`      | The RPC server name suffix. This is appended to the base name plus host number.                                                                                                                                                                                                                                                                                                                |
| `rpc_protocol`           | The RPC protocol to be used. Consult the documentation of the specific RPC library!                                                                                                                                                                                                                                                                                                            |
| `rpc_domain`             | the RPC domain name for verbs transport. Leave empty for TCP!                                                                                                                                                                                                                                                                                                                                  |
| `rpc_port`               | The desired RPC port number.                                                                                                                                                                                                                                                                                                                                                                   |
| `buffer_organizer_port`  | The desired RPC port number for the buffer organizer.                                                                                                                                                                                                                                                                                                                                          |
| `rpc_host_number_range`  | A list of host numbers. Host names are constructed as "`rpc_server_base_name` + `host_number` + `rpc_server_suffix`." Each entry in the `rpc_host_number_range` list can be either a single number, or a range, which is 2 numbers separated by a hyphen (-). For example, the list `{1, 3-5, 7, 8-10}` will be expanded to `{1, 3, 4, 5, 7, 8, 9, 10}`. This can be the empty list `{}` if you are using `localhost` as the server name. |
| `rpc_num_threads`        | The number of handler threads for each RPC server.                                                                                                                                                                                                                                                                                                                                             |
| `buffer_pool_shmem_name` | The shared memory prefix for the hermes shared memory segment. A user name will be automatically appended.                                                                                                                                                                                                                                                                                     |

#### Defaults
```
rpc_server_base_name = "localhost";
rpc_server_suffix = "";
rpc_protocol = "ofi+sockets";
rpc_domain = "";
rpc_port = 8080;
buffer_organizer_port = 8081;
rpc_host_number_range = {};
rpc_num_threads = 1;
buffer_pool_shmem_name = "/hermes_buffer_pool_";
```
