# godot-opcua

Industrial **OPC UA (IEC 62541)** connectivity for **Godot 4.3 and newer**, implemented as a C++ GDExtension on top of the [open62541](https://www.open62541.org/) library.

Connect Godot to PLCs, SCADA systems, industrial controllers and simulation servers to build digital twins, robotics and machine visualisation, and real-time HMI applications.

## Features

- **OPC UA client** with anonymous or username/password authentication.
- **Subscriptions and monitored items** for event-driven data change notifications, with a configurable publishing interval, sampling interval and deadband per tag.
- **Multiple subscribers per tag.** Register as many `Callable`s as you like on one tag; a single server-side monitored item fans out to all of them.
- **Synchronous read, write and method calls**, including batch reads and optional type hints for writes.
- **Value cache** with pull-style access (`get_tag_value`, `get_changed_tags_since`) alongside callbacks.
- **Address space browsing** and **server/endpoint discovery**.
- **`OpcUaNodeId` resource** for numeric and string node IDs, with a compact tag-name format (`ns2|s=Axis1.Speed`).
- **Single-threaded by design.** All OPC UA traffic is processed when you call `iterate()` from `_process()`. Callbacks fire on the main thread, so there are no mutexes, no deferred queues and no cross-thread Godot calls.
- **Reconnect-friendly.** `disconnect_server()` keeps your subscription configuration and callables, and `replay_subscriptions()` restores everything after a reconnect.

## Quick start

```gdscript
extends Node

var client := GodotOpcUa.new()

func _ready() -> void:
    if client.connect_to_server("opc.tcp://192.168.0.10:4840") != OK:
        push_error("OPC UA connection failed")
        return

    var sub := client.create_subscription(100.0)               # 100 ms publish interval
    var node := OpcUaNodeId.parse("ns2|s=Axis1.Speed")
    client.subscribe(sub, node, _on_speed, 50.0, 0.0)          # 50 ms sampling, no deadband

func _process(_delta: float) -> void:
    client.iterate(1)                                           # drives all OPC UA I/O

func _on_speed(entry: Dictionary) -> void:
    print(entry.value, " good=", entry.quality_good)
```

See **[GETTING_STARTED.md](GETTING_STARTED.md)** for installation, a complete connection manager with reconnect logic, and a full walkthrough.

## API overview

### `GodotOpcUa` (RefCounted)

| Area | Methods |
|---|---|
| Connection | `connect_to_server(url)`, `connect_with_credentials(url, username, password)`, `disconnect_server()` |
| Network driver | `iterate(timeout_ms)`, `replay_subscriptions()` |
| Read / write | `read_node(node_id)`, `read_nodes(node_ids)`, `read_node_data_type(node_id_string)`, `write_node(node_id, value, type_hint)`, `call_ua_method(object_id, method_id, input_args, input_types)` |
| Subscriptions | `create_subscription(interval_ms)`, `delete_subscription(handle)`, `subscribe(handle, node_id, callable, sampling_ms, deadband)`, `unsubscribe(node_id, callable)`, `clear_subscriptions()` |
| Value cache | `get_tag_value(tag)`, `get_tag_entry(tag)`, `get_all_tag_entries()`, `get_changed_tags_since(tick_ms)` |
| Browsing | `browse_server()`, `browse_children(node_id)` |
| Discovery | `discover_servers(discovery_url)`, `get_endpoints(url)` |

`GodotOpcUa.DataType` provides type hints for writes and method calls: `AUTO`, `BOOLEAN`, `SBYTE`, `BYTE`, `INT16`, `UINT16`, `INT32`, `UINT32`, `INT64`, `UINT64`, `FLOAT`, `DOUBLE`, `STRING` and `DATETIME`. With `AUTO`, the extension reads the node's data type from the server and caches it.

Subscription callbacks have the signature `func(entry: Dictionary) -> void`. Each entry contains `value`, `timestamp_ms`, `quality`, `quality_good` and `tick`.

### `OpcUaNodeId` (Resource)

```gdscript
var a := OpcUaNodeId.numeric(1, 1001)                 # ns=1;i=1001
var b := OpcUaNodeId.from_string_id(2, "Axis1.Speed") # ns=2;s=Axis1.Speed
var c := OpcUaNodeId.parse("ns2|s=Axis1.Speed")       # tag-name form
print(c.to_tag_name())                                # "ns2|s=Axis1.Speed"
```

Node IDs are numeric and string identifiers. GUID and ByteString identifiers returned by browsing are not supported.

## Limitations

- **No encryption in the default build.** The bundled open62541 amalgamation is configured without encryption, so connections use the `None` security policy. Username/password authentication is available, but credentials are not protected on the wire. Use only on trusted networks, or build open62541 with encryption yourself.
- **You drive the client.** Nothing is processed unless `iterate()` is called regularly, and reconnect logic lives in your GDScript.
- **Synchronous calls block.** Reads, writes, method calls, browsing and discovery block the calling thread until the server responds. Avoid calling them every frame against slow servers.
- **Client only.** There is no OPC UA server functionality.

## Building

Install Python, SCons and a C/C++ toolchain for the target platform. From this
directory, run:

```sh
scons
scons target=template_release
```

The project version is recorded in [VERSION](VERSION). It is included in
release archives; the native library does not expose it at runtime.

The first invocation downloads godot-cpp `godot-4.3-stable` and the open62541
`v1.5.4` amalgamation into `thirdparty/`. Subsequent builds reuse those files,
including any existing local copies. If only one of `open62541.c` and
`open62541.h` is present, restore its matching file or remove the remaining
file to download the pair again. An incomplete `thirdparty/godot-cpp`
directory must be removed or repaired manually.

The downloaded open62541 header is configured for automatic platform
detection and **without encryption**, matching the existing local
configuration. Encrypted OPC UA connections require a separately configured
open62541 build and its crypto dependencies.

Build output goes to `bin/`, matching the paths in `godot_opcua.gdextension`.
For example:

```sh
scons platform=windows arch=x86_64 target=template_debug
scons platform=android arch=arm64 target=template_release android_api_level=21
scons platform=ios arch=arm64 target=template_release
scons platform=ios arch=arm64 ios_simulator=yes target=template_release
```

Android builds need the Android NDK configured for godot-cpp, using
`ANDROID_NDK_ROOT` or `ANDROID_HOME`. iOS builds require macOS and Xcode.
They create an xcframework from the available device and simulator slices;
use `xcframework=no` to skip packaging. Rebuild all slices after source
changes to avoid packaging stale slices. The iOS extension also requires the
matching godot-cpp static library referenced by the `.gdextension` file.

The GitHub Actions release-build workflow uploads a separate `bin/` artifact
for each platform and architecture. Its iOS artifact contains the device
slice only; build simulator slices locally when they are needed. The workflow
caches the godot-cpp library per build configuration and runner image; the
extension itself is rebuilt on every run.

## Releasing

Set [VERSION](VERSION) to a semantic version such as `0.1.0` or
`1.0.0-rc.1` and commit it. Run the publish workflow for that commit and
select **Publish a GitHub Release**; after the build succeeds, GitHub creates
the corresponding `v`-prefixed tag and release. Alternatively, push a tag
matching the version in the tagged commit. A mismatched tag fails the
workflow. Prerelease versions create prereleases. Existing tags must point
to the commit being built.

## Credits

Built on [open62541](https://www.open62541.org/) (MPL 2.0) and [godot-cpp](https://github.com/godotengine/godot-cpp) (MIT).
