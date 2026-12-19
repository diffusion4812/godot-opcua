# Getting Started with godot-opcua

This guide takes you from installation to live OPC UA data in a Godot scene.

## 1. Install

1. Copy the `addons/godot_opcua/` folder into your project's `addons/` directory (or install from the Asset Library).
2. Restart the editor. `GodotOpcUa` and `OpcUaNodeId` are now available as classes. No plugin needs enabling.

Requires Godot 4.3 or newer.

## 2. Find a server to test against

You need an OPC UA server. Any of these works:

- A PLC or controller with OPC UA enabled (typically `opc.tcp://<ip>:4840`).
- A simulation server such as Prosys Simulation Server, or an open62541 / Eclipse Milo / FreeOpcUa demo server.

Use a UA client such as UaExpert to find the **node IDs** you want. Write them down in the form `ns<N>|i=<number>` or `ns<N>|s=<name>`. For example, `ns=2;s=Axis1.Speed` becomes `ns2|s=Axis1.Speed`.

## 3. Connect and read a value

```gdscript
extends Node

var opc := GodotOpcUa.new()

func _ready() -> void:
    var err := opc.connect_to_server("opc.tcp://localhost:4840")
    if err != OK:
        push_error("Connect failed: %s" % error_string(err))
        return

    var node := OpcUaNodeId.parse("ns2|s=Axis1.Speed")
    print("Speed = ", opc.read_node(node))
```

For a server that requires a login, use `connect_with_credentials(url, user, password)`.

## 4. Subscribe to live data

Subscriptions push changes to you instead of you polling. Create a subscription once, then attach tags and callbacks:

```gdscript
var sub := -1

func _ready() -> void:
    opc.connect_to_server("opc.tcp://localhost:4840")
    sub = opc.create_subscription(100.0)   # server publishes every 100 ms

    opc.subscribe(sub, OpcUaNodeId.parse("ns2|s=Axis1.Speed"),
                  _on_speed, 50.0, 0.0)    # sample every 50 ms, no deadband
    opc.subscribe(sub, OpcUaNodeId.parse("ns2|s=Axis1.Enabled"),
                  _on_enabled, 250.0, 0.0)

func _process(_delta: float) -> void:
    opc.iterate(1)   # REQUIRED: this is what delivers callbacks

func _on_speed(entry: Dictionary) -> void:
    $SpeedLabel.text = "%.1f rpm" % entry.value

func _on_enabled(entry: Dictionary) -> void:
    $Indicator.modulate = Color.GREEN if entry.value else Color.GRAY
```

**`iterate()` is essential.** The extension has no background thread. Subscription callbacks, publish responses and keep-alives are all processed inside `iterate()`, on the main thread, so you can touch nodes directly from your callbacks.

Each callback receives a Dictionary:

| Key | Meaning |
|---|---|
| `value` | The new value as a Godot Variant |
| `timestamp_ms` | Source/server timestamp |
| `quality` | Raw OPC UA status code |
| `quality_good` | `true` if the status is Good |
| `tick` | Local `Time.get_ticks_msec()` when received |

More than one callable can subscribe to the same tag. Only one monitored item is created on the server.

Prefer polling the latest value in `_process`? Use the cache:

```gdscript
var v = opc.get_tag_value("ns2|s=Axis1.Speed")           # NIL until first update
var changed = opc.get_changed_tags_since(last_tick)      # only newer entries
```

## 5. Write values and call methods

```gdscript
opc.write_node(OpcUaNodeId.parse("ns2|s=Axis1.SpeedSetpoint"), 1200.0)
```

With the default type hint (`DATATYPE_AUTO`), the extension reads the node's data type from the server. If a write is rejected because of a type mismatch, say which type you want, for example `GodotOpcUa.DATATYPE_FLOAT`:

```gdscript
opc.write_node(node, 1200.0, GodotOpcUa.DATATYPE_FLOAT)
```

`write_node` returns `true` on success.

Calling a server method:

```gdscript
var result := opc.call_ua_method(object_id, method_id, [42], [GodotOpcUa.DATATYPE_INT32])
```

## 6. Handle disconnects (recommended pattern)

The extension does not reconnect by itself. A small manager keeps your game robust when a network cable gets pulled:

```gdscript
extends Node

const URL := "opc.tcp://192.168.0.10:4840"
const RETRY_SECONDS := 3.0

var opc := GodotOpcUa.new()
var connected := false
var _retry_timer := 0.0

func _ready() -> void:
    var sub := opc.create_subscription(100.0)       # safe before connecting
    opc.subscribe(sub, OpcUaNodeId.parse("ns2|s=Axis1.Speed"), _on_speed, 50.0, 0.0)
    _try_connect()

func _try_connect() -> void:
    if opc.connect_to_server(URL) == OK:
        opc.replay_subscriptions()                  # rebuild server-side state
        connected = true
    else:
        connected = false

func _process(delta: float) -> void:
    if connected:
        if opc.iterate(1) != OK:                    # connection lost
            opc.disconnect_server()                 # keeps subscriptions + callables
            connected = false
            _retry_timer = RETRY_SECONDS
    else:
        _retry_timer -= delta
        if _retry_timer <= 0.0:
            _retry_timer = RETRY_SECONDS
            _try_connect()

func _on_speed(entry: Dictionary) -> void:
    print(entry.value)
```

Subscriptions and callables can be registered before the first connection. `replay_subscriptions()` creates them on the server.

## 7. Browse the server

```gdscript
var tree := opc.browse_server()                              # recursive (limited depth)
var kids := opc.browse_children(OpcUaNodeId.numeric(0, 85))  # Objects folder
```

Useful for building tag pickers or debugging. Use `get_endpoints(url)` and `discover_servers(discovery_url)` to find servers and their security settings.

## Tips and troubleshooting

| Symptom | Likely cause |
|---|---|
| Callbacks never fire | `iterate()` isn't being called every frame, or the connection failed |
| `connect_to_server` fails | Wrong URL or port, firewall, or the server only offers encrypted endpoints (see below) |
| Writes fail | Node isn't writable, or the value type doesn't match; pass a `type_hint` |
| `quality_good` is false | The server reports Bad/Uncertain status, which is usually a PLC or driver problem |
| Frame hitches | A blocking call (read, write, browse) is hitting a slow server; subscribe instead of polling |
| Subscription IDs look wrong | Subscription handles are local integers (> 0), not server IDs |

**Security note:** the default build supports the `None` security policy only and does not encrypt traffic. Servers that require signed or encrypted sessions can't be used with it. Use this on trusted networks, or rebuild with an encrypted open62541 configuration (see the README).

Tag names always use the same form everywhere (`ns2|s=Axis1.Speed`). `OpcUaNodeId.to_tag_name()` produces it from any node ID.
