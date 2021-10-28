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

**TODO:** Document the default values.

For parameters that have units, the unit is usually indicated in the parameter
name.

### Resource Limits

| Parameter                              | Description                                                                        | Default |
|----------------------------------------|------------------------------------------------------------------------------------|---------|
| `max_buckets_per_node`                 | The maximum number of buckets that can be created per node.                        | 16      |
| `max_vbuckets_per_node`                | The maximum number of virtual buckets that can be created per node.                | 8       |
| `system_view_state_update_interval_ms` | The interval in milliseconds at which Hermes updates the global system view state. | 100     |

Setting `system_view_state_update_interval_ms` value too small will create
substantial synchronization overhead. Setting this value too large will give
nodes a false sense of available resources, and, for example, lead to
poorly-informed data placement decisions.

### Data Placement

`default_placement_policy` is the default data placement policy. Valid string
values include `"Random"`, `"RoundRobin"`, and `"MinimizeIoTime"`.
For example:
```
default_placement_policy = "MinimizeIoTime";
```

If the default data placement policy is `"RoundRobin"`, Hermes can be
instructed, via the `default_rr_split` parameter, to split blobs into a random
number of smaller blobs. Use a value of `1` (true) to enable this behavior,
and `0` (false) to disable. For example:
```
default_rr_split = 0;
```

### Buffer Organizer

`num_buffer_organizer_retries` is the number of times the buffer organizer will
attempt to place a blob from swap space into the hierarchy before giving up.
```
num_buffer_organizer_retries = 3;
```

`buffer_organizer_num_threads` is the positive number of threads used in the
background organization of internal Hermes buffers.
```
buffer_organizer_num_threads = 4;
```

### Devices

`num_devices` is the number of buffering tiers available. For example, RAM,
NVMe, burst buffer, and parallel file system would be 4 tiers, e.g.,
```
num_devices = 4;
```

Devices are characterized by the following parameters:
1. `bandwidths_mbps` - the Maximum theoretical bandwidth in MiB/sec (as
                       advertised by the manufacturer)
2. `latencies_us` - the Latency  in microseconds (as advertised by the
                    manufacturer)
3. `capacities_mb` - the maximum buffering capacity in MiB
4. `block_sizes_kb` - the size of the smallest available buffer in KiB.

The values must be lists of length `num_devices`, and the device order is
assumed to be consistent between the lists. For example, for 4 devices the
values might be the following:
```
bandwidths_mbps = {6000, 300, 150, 70};
latencies_us = {15, 250000, 500000, 1000000};
capacities_mb = {50, 50, 50, 50};
block_sizes_kb = {4, 4, 4, 4};
```

**Recommendation:** In general, `block_size_kb` should be the page size of your
system for byte-addressable storage or the block size of the storage device for
block addressable storage.

`mount_points` is a list of length `num_devices` of device mount points.
RAM should be the empty string. For block devices, this is the directory
where Hermes will create buffering files. For object storage or cloud targets,
this will be a URL. For example:
```
mount_points = {"", "./", "./", "./"};
```

`is_shared_device` is a list of length `num_devices` indicating if
a given device is shared among nodes, value `1`, (e.g., burst buffers), or
value `0`, if it is node-local (e.g., local NVMe). For example:
```
is_shared_device = {0, 0, 0, 1};
```

`swap_mount` is the mount point of a PFS or object store for swap space, in
the event that Hermes buffering capacity is exhausted.
```

swap_mount = "./";
```

### Buffer Management

For each device, we must choose buffer granularities, i.e., how the available
buffering capacity is split into pools of fixed-size buffers. A slab is a set of
buffers of a given size and is measured in multiples of the device block size.
Typically, there are multiple slabs per device.

`num_slabs` is a list of size `num_devices` and lists the number of slabs per
device. For example:
```
num_slabs = {4, 4, 4, 4};
```

For each device and slab, the list `slab_unit_sizes` contains the buffer size
for that slab, specified as a multiple of the device's block size,
`block_sizes_kb`. `slab_unit_sizes` is a list of lists. The length of the outer
list is `num_devices`, the length of the slab sizes for an individual device is
the value of `num_slabs` for that device. For example:
```
slab_unit_sizes = {
  {1, 4, 16, 32},
  {1, 4, 16, 32},
  {1, 4, 16, 32},
  {1, 4, 16, 32},
};
```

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
