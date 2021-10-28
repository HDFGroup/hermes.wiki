A sample configuration can be found [here](https://github.com/HDFGroup/hermes/blob/master/test/data/hermes.conf).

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
name.

### Resource Limits

| Parameter                              | Description                                                                        |
|----------------------------------------|------------------------------------------------------------------------------------|
| `max_buckets_per_node`                 | The maximum number of buckets that can be created per node.                        |
| `max_vbuckets_per_node`                | The maximum number of virtual buckets that can be created per node.                |
| `system_view_state_update_interval_ms` | The interval in milliseconds at which Hermes updates the global system view state. |

Setting `system_view_state_update_interval_ms` value too small will create
substantial synchronization overhead. Setting this value too large will give
nodes a false sense of available resources, and, for example, lead to
poorly-informed data placement decisions.

### Defaults

```
max_buckets_per_node = 16;
max_vbuckets_per_node = 8;
system_view_state_update_interval_ms = 100;
```

### Data Placement

| Parameter                  | Description                                                                                                        | Default            |
|----------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------|
| `default_placement_policy` | The default data placement policy. Valid string values include `"Random"`, `"RoundRobin"`, and `"MinimizeIoTime"`. | `"MinimizeIoTime"` |
| `default_rr_split`         | If the default data placement policy is `"RoundRobin"`, instruct Hermes to split blobs into a random number of smaller blobs. Use a value of `1` (true) to enable this behavior, and `0` (false) to disable.  | 0 |

### Buffer Organizer

| Parameter                      | Description                                                                                                                | Default |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------|---------|
| `num_buffer_organizer_retries` | The number of times the buffer organizer will attempt to place a blob from swap space into the hierarchy before giving up. | 3       |
| `buffer_organizer_num_threads` | The positive number of threads used in the background organization of internal Hermes buffers.                             | 4       |

### Devices

| Parameter          | Description                                                                                                                                                                                                                         | Default                                 |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| `num_devices`      | The number of buffering tiers available. For example, RAM, NVMe, burst buffer, and parallel file system would be 4 tiers.                                                                                                           | 4                                       |
| `bandwidths_mbps`  | The Maximum theoretical bandwidth in MiB/sec (as advertised by the manufacturer) for each device                                                                                                                                    | `{6000.0, 300.0, 150.0, 70.0}`          |
| `latencies_us`     | The Latency in microseconds (as advertised by the manufacturer) for each device                                                                                                                                                     | `{15.0, 250000.0, 500000.0, 1000000.0}` |
| `capacities_mb`    | The maximum buffering capacity in MiB for each device                                                                                                                                                                               | `{50, 50, 50, 50}`                      |
| `block_sizes_kb`   | The size of the smallest available buffer in KiB for each device                                                                                                                                                                    | `{4, 4, 4, 4}`                          |
| `mount_points`     | The device mount point for each device. The RAM mount point should be the empty string. For block devices, this is the directory where Hermes will create buffering files. For object storage or cloud targets, this will be a URL. | `{"", "./", "./", "./"}`                |
| `is_shared_device` | A list of length `num_devices` indicating if a given device is shared among nodes, value `1`, (e.g., burst buffers), or value `0`, if it is node-local (e.g., local NVMe).                                                          | `{0, 0, 0, 1}`                          |
| `swap_mount`       | The mount point of a PFS or object store for swap space, in the event that Hermes buffering capacity is exhausted.                                                                                                                  | `"./"`                                  |

Note that the values must be lists of length `num_devices`, and the device order is
assumed to be consistent between the lists.

**Recommendation:** In general, `block_size_kb` should be the page size of your
system for byte-addressable storage or the block size of the storage device for
block addressable storage.

### Buffer Management

For each device, we must choose buffer granularities, i.e., how the available
buffering capacity is split into pools of fixed-size buffers. A slab is a set of
buffers of a given size and is measured in multiples of the device block size.
Typically, there are multiple slabs per device.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `num_slabs` | A list of size `num_devices` that lists the number of slabs per device. | `{4, 4, 4, 4}` |
| `slab_unit_sizes` | For each device and slab, the list `slab_unit_sizes` contains the buffer size for that slab, specified as a multiple of the device's block size, `block_sizes_kb`. `slab_unit_sizes` is a list of lists. The length of the outer list is `num_devices`, the length of the slab sizes for an individual device is the value of `num_slabs` for that device. | ```{{1, 4, 16, 32}, {1, 4, 16, 32}, {1, 4, 16, 32}, {1, 4, 16, 32}}``` |

Finally, we need to specify what portions of a device's buffering capacity should
be assigned to slabs of different buffer sizes. This is done through the
`desired_slab_percentages` list. This is again a list of lists with the same
structure as `slab_unit_sizes`. For each device and slab, the list
`desired_slab_percentages` contains the portion of that slab of total device
capacity. Portions must be non-negative and, for each device, their sum must be
equal to 1. For example:

```
desired_slab_percentages = {
  {0.25, 0.25, 0.25, 0.25},
  {0.25, 0.25, 0.25, 0.25},
  {0.25, 0.25, 0.25, 0.25},
  {0.25, 0.25, 0.25, 0.25},
};
```

### Hermes Memory Management

The following 4 values must add up to 1.

`buffer_pool_arena_percentage` is the percentage of Hermes memory to reserve for
RAM buffers. For example:
```
buffer_pool_arena_percentage = 0.85;
```

`metadata_arena_percentage` is the percentage of Hermes memory to reserve
for metadata. For example:
```
metadata_arena_percentage = 0.04;
```

`transfer_window_arena_percentage` is the percentage of Hermes memory to reserve
for data transfers between devices.
```
transfer_window_arena_percentage = 0.08;
```

`transient_arena_percentage` is the percentage of Hermes memory to reserve for
short term storage. For example:
```
transient_arena_percentage = 0.03;
```

### RPC Management

`rpc_server_base_name` is the base hostname for the RPC servers.
For example:
```
rpc_server_base_name = "localhost";
```

`rpc_server_suffix` is the RPC server name suffix. This is appended to the
base name plus host number.
```
rpc_server_suffix = "";
```

`rpc_protocol` is the RPC protocol to be used. Consult the documentation of the
specific RPC library! For example:
```
rpc_protocol = "ofi+sockets";
```

`rpc_domain` is the RPC domain name for verbs transport. Leave empty for TCP!
For example:
```
rpc_domain = "";
```

`rpc_port` is the desired RPC port number. For example:
```
rpc_port = 8080;
```

`buffer_organizer_port` is the desired RPC port number for the buffer organizer.
For example:
```
buffer_organizer_port = 8081;
```

`rpc_host_number_range` is an inclusive range of the first and last server
numbers. This is a convenience feature for generating long lists of server
names. For example, if your servers are called `server-1-40g`, `server-2-40g`,
`server-3-40g`, all the way to `server-100-40g`, then you would set
`rpc_server_base_name` to `"server"`, `rpc_server_suffix` to `"-40g"`, and
`rpc_host_number_range` to {1, 100}. For example:
```
rpc_host_number_range = {0, 0};
```

`rpc_num_threads` is the number of handler threads for each RPC server.
```
rpc_num_threads = 1;
```

`buffer_pool_shmem_name` is the shared memory prefix for the hermes shared
memory segment. A user name will be automatically appended.

```
buffer_pool_shmem_name = "/hermes_buffer_pool_";
```
