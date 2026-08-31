# PowerPetDoorClient

The low-level protocol client: connection lifecycle, keepalive,
reconnect, message framing and dispatch.

<a id="module-powerpetdoor.client"></a>

Power Pet Door client for network communication.

### powerpetdoor.client.MAX_FAILED_MSG *= 2*

Maximum retry attempts before dropping a message

### powerpetdoor.client.MAX_RECONNECT_DELAY *= 300.0*

Cap on the exponential reconnect backoff delay, in seconds

### powerpetdoor.client.RECONNECT_JITTER *= 0.25*

Maximum fraction of the backoff delay added as random jitter, so several
clients do not retry in lockstep against the single-connection device.

### *exception* powerpetdoor.client.CommandError(cmd, reason=None)

Bases: [`Exception`](https://docs.python.org/3/library/exceptions.html#Exception)

A device command failed or its response could not be processed.

Raised into futures returned by `send_message(..., notify=True)` when
the device reports failure (`success: "false"`), when a response is
missing its success field, or when a response payload is malformed.

* **Parameters:**
  * **cmd** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *|* *None*)
  * **reason** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *|* *None*)
* **Return type:**
  None

#### cmd

The command that failed, or None if the response omitted it.

#### reason

The failure reason reported by the device (or a local
description of the parse failure), or None if not provided.

### *class* powerpetdoor.client.ResponseHandlerRegistry

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Registry for client response handlers.

This provides a decorator-based system for mapping command responses
to their handler methods, eliminating the need for large if/elif chains.

#### *classmethod* handler(\*cmds)

Decorator to register a response handler for one or more commands.

* **Parameters:**
  **cmds** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- One or more command strings this handler processes

### Example

```python
@ResponseHandlerRegistry.handler(CMD_GET_POWER, CMD_POWER_ON, CMD_POWER_OFF)
def _handle_power(self, msg, future):
    ...
```

#### *classmethod* get(cmd)

Get the handler for a command, or None if not found.

`cmd` comes straight off the wire. Anything that is not a string
matches no handler - including the JSON containers that are not
usable dict keys at all, which would otherwise raise `TypeError:
unhashable type` out of `process_message` and turn one ~40-byte
frame into a full traceback in the host application's log.
A missing CMD (None) is normal: response envelopes may omit it.

* **Parameters:**
  **cmd** ([*object*](https://docs.python.org/3/library/functions.html#object))
* **Return type:**
  [*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) | None

### *class* powerpetdoor.client.PrioritizedMessage(priority, sequence, data)

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

A message with priority for the priority queue.

Lower priority values are processed first.
Sequence number ensures FIFO order within the same priority level.

* **Parameters:**
  * **priority** ([*int*](https://docs.python.org/3/library/functions.html#int))
  * **sequence** ([*int*](https://docs.python.org/3/library/functions.html#int))
  * **data** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any))

#### priority *: [int](https://docs.python.org/3/library/functions.html#int)*

#### sequence *: [int](https://docs.python.org/3/library/functions.html#int)*

#### data *: [Any](https://docs.python.org/3/library/typing.html#typing.Any)*

### powerpetdoor.client.find_end(s)

Find the end of a JSON object in a string.

Thin wrapper around `powerpetdoor.framing.find_frame_end()`, kept
for backwards compatibility. The scanner is string-aware (braces
inside JSON string values are ignored) and never raises.

* **Parameters:**
  **s** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- String potentially containing JSON object(s)
* **Returns:**
  Position after the closing brace of the first complete JSON object,
  or None if the string is empty, does not start with `{`, or
  contains no complete object.
* **Return type:**
  [int](https://docs.python.org/3/library/functions.html#int) | None

### powerpetdoor.client.make_bool(v)

Convert various types to boolean.

* **Parameters:**
  **v** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *|* [*int*](https://docs.python.org/3/library/functions.html#int) *|* [*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None*) -- Value to convert (string, int, bool, or None)
* **Returns:**
  True for "1", "true", "yes", "on", non-zero int, or True
  False for "0", "false", "no", "off", zero, or False
  None for unrecognized strings or None input
* **Return type:**
  [bool](https://docs.python.org/3/library/functions.html#bool) | None

### powerpetdoor.client.autoretract_from_door_options(value)

Read the auto-retract flag out of a `doorOptions` value.

`doorOptions` is an integer
**bitfield**, not the `"0"`/`"1"` flag this project documented for
years. `DISABLE_AUTORETRACT` leaves it at `0` and
`ENABLE_AUTORETRACT` leaves it at `2`, so auto-retract is
`DOOR_OPTION_AUTORETRACT` - **bit 1**.

Plain truthiness happens to give the right answer on that unit only
because `2` is truthy; it would misreport auto-retract as *on* the
moment any other (still unidentified) bit is set, which is why the
whole library reads this one field through here.

Liberal like every other reader in this module: a JSON boolean, or a
string that is a recognizable flag rather than a number, is answered by
[`make_bool()`](#powerpetdoor.client.make_bool) - a firmware that replies `true` there is answering
the question directly rather than handing over a bitfield.

* **Parameters:**
  **value** ([*object*](https://docs.python.org/3/library/functions.html#object)) -- The raw `doorOptions` value from the device.
* **Returns:**
  The auto-retract flag, or None if the value is not readable.
* **Return type:**
  [bool](https://docs.python.org/3/library/functions.html#bool) | None

### powerpetdoor.client.build_set_voltage_message(millivolts)

Build the message fields for either sensor-trigger-voltage setter.

Both
`SET_SENSOR_TRIGGER_VOLTAGE` and
`SET_SLEEP_SENSOR_TRIGGER_VOLTAGE` take their new value in a field
named `voltage` - **not** the `sensorTriggerVoltage` /
`sleepSensorTriggerVoltage` name their *getters* answer with, which
the device rejects. The reply then echoes the getter's field name.
That asymmetry is the entire wire shape of these two commands, so it
lives here rather than in a caller:

```python
client.send_message(
    envelope_for_command(CMD_SET_SENSOR_TRIGGER_VOLTAGE),
    CMD_SET_SENSOR_TRIGGER_VOLTAGE,
    notify=True, **build_set_voltage_message(1500),
)
```

* **Parameters:**
  **millivolts** ([*int*](https://docs.python.org/3/library/functions.html#int)) -- The trigger threshold. A typical unit ships at 2000 and
  accepted 1500/1800.
* **Returns:**
  `{"voltage": <millivolts>}`, ready to splat into
  [`PowerPetDoorClient.send_message()`](#powerpetdoor.client.PowerPetDoorClient.send_message).
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [int](https://docs.python.org/3/library/functions.html#int)]

### powerpetdoor.client.envelope_for_command(cmd)

Return the envelope key `cmd` must be sent under.

The two envelope keys are not
interchangeable: `{"cmd": "ENABLE_INSIDE"}` is answered
`success: "false"` and does nothing, while
`{"config": "ENABLE_INSIDE"}` succeeds. Only door motion is a
`cmd`; everything else - queries, `SET_*`, and the individual
setting commands - is a `config`.

This is the single place that decision is made, so a message-level
caller does not have to carry the table around:

```python
client.send_message(envelope_for_command(CMD_ENABLE_INSIDE), CMD_ENABLE_INSIDE)
```

* **Parameters:**
  **cmd** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- A `CMD_*` command name.
* **Returns:**
  `COMMAND` or
  `CONFIG`.
* **Return type:**
  [str](https://docs.python.org/3/library/stdtypes.html#str)

### powerpetdoor.client.build_set_hold_time_message(seconds)

Build the `SET_HOLD_TIME` message fields for a time in seconds.

The device counts the hold-open time in **centiseconds**, so the
seconds a caller thinks in have to be multiplied by 100 before they go
on the wire. That conversion is the whole wire shape of this command,
and it lives here so a message-level caller reaches it too:

```python
client.send_message(
    envelope_for_command(CMD_SET_HOLD_TIME), CMD_SET_HOLD_TIME,
    notify=True, **build_set_hold_time_message(2.0),
)
```

The unit is centiseconds: `holdOpenTime: 200` is a 2-second hold.

* **Parameters:**
  **seconds** ([*float*](https://docs.python.org/3/library/functions.html#float)) -- Hold-open time in seconds. Truncated, not rounded, to
  whole centiseconds, which is what every released version has
  sent.
* **Returns:**
  `{"holdTime": <centiseconds>}`, ready to splat into
  [`PowerPetDoorClient.send_message()`](#powerpetdoor.client.PowerPetDoorClient.send_message).
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [int](https://docs.python.org/3/library/functions.html#int)]

### powerpetdoor.client.build_set_notifications_message(, inside_on, inside_off, outside_on, outside_off, low_battery)

Build the `SET_NOTIFICATIONS` message fields.

The device requires a nested
`notifications` object carrying **all five** flags as **JSON
booleans**. Two failure modes were observed, and the second is the
dangerous one:

* flat top-level fields (any value type) -> `success: "false"`,
  nothing written;
* nested object whose values are *strings* -> the device replies with
  the current settings and **silently writes nothing**. It looks like
  success.

This is the single place that shape is built, so both the friendly
facade ([`powerpetdoor.door.PowerPetDoor.set_notifications()`](API-PowerPetDoor#powerpetdoor.door.PowerPetDoor.set_notifications)) and a
message-level caller get it right:

```python
client.send_message(
    CONFIG, CMD_SET_NOTIFICATIONS, notify=True,
    **build_set_notifications_message(
        inside_on=True, inside_off=False, outside_on=True,
        outside_off=False, low_battery=True,
    ),
)
```

There is no partial form: the device is given the complete set every
time, so a caller changing one flag must supply the other four (the
facade merges them from its cached
[`NotificationSettings`](API-PowerPetDoor#powerpetdoor.door.NotificationSettings)).

* **Returns:**
  `{"notifications": {<five flags>: bool}}`, ready to splat into
  [`PowerPetDoorClient.send_message()`](#powerpetdoor.client.PowerPetDoorClient.send_message).
* **Parameters:**
  * **inside_on** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **inside_off** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **outside_on** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **outside_off** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **low_battery** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [bool](https://docs.python.org/3/library/functions.html#bool)]]

### *class* powerpetdoor.client.PowerPetDoorClient(host, port, keepalive, timeout, reconnect, loop=None)

Bases: `Protocol`

Client for communicating with Power Pet Door devices.

This client handles the network protocol for Power Pet Door devices,
including connection management, message queuing with priorities,
keepalive/ping-pong, and callback-based event notification.

Thread safety: all methods except `stop()` and
`run_coroutine_threadsafe()` must be called from the event loop
thread. To drive the client from another thread, wrap calls in a
coroutine and submit it with `run_coroutine_threadsafe()`.

* **Parameters:**
  * **host** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- IP address or hostname of the Power Pet Door
  * **port** ([*int*](https://docs.python.org/3/library/functions.html#int)) -- TCP port number (typically 3000)
  * **keepalive** ([*float*](https://docs.python.org/3/library/functions.html#float)) -- Seconds between keepalive pings (0 to disable)
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float)) -- Seconds to wait for responses
  * **reconnect** ([*float*](https://docs.python.org/3/library/functions.html#float)) -- Base seconds to wait before reconnecting after a
    disconnect; consecutive failures back off exponentially with
    jitter, capped at MAX_RECONNECT_DELAY
  * **loop** -- Optional asyncio event loop. If not provided, the client
    latches onto the running loop at connect()/start() time; the
    blocking start() path creates a private loop only when no
    loop is running.

### Example

client = PowerPetDoorClient("192.168.1.100", 3000, 30.0, 10.0, 5.0)
client.add_listener("my_app", door_status_update=lambda s: print(f"Door: {s}"))
client.start()

#### door_status_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[str](https://docs.python.org/3/library/stdtypes.html#str)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### settings_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[dict](https://docs.python.org/3/library/stdtypes.html#dict)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### sensor_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[str](https://docs.python.org/3/library/stdtypes.html#str), [bool](https://docs.python.org/3/library/functions.html#bool) | [None](https://docs.python.org/3/library/constants.html#None)], [None](https://docs.python.org/3/library/constants.html#None)]]]*

#### notifications_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[str](https://docs.python.org/3/library/stdtypes.html#str), [bool](https://docs.python.org/3/library/functions.html#bool) | [None](https://docs.python.org/3/library/constants.html#None)], [None](https://docs.python.org/3/library/constants.html#None)]]]*

#### stats_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[str](https://docs.python.org/3/library/stdtypes.html#str), [int](https://docs.python.org/3/library/functions.html#int)], [None](https://docs.python.org/3/library/constants.html#None)]]]*

#### hw_info_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[dict](https://docs.python.org/3/library/stdtypes.html#dict)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### battery_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[dict](https://docs.python.org/3/library/stdtypes.html#dict)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### timezone_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[str](https://docs.python.org/3/library/stdtypes.html#str)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### time_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[str](https://docs.python.org/3/library/stdtypes.html#str)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### hold_time_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[int](https://docs.python.org/3/library/functions.html#int)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### sensor_trigger_voltage_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[int](https://docs.python.org/3/library/functions.html#int)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### sleep_sensor_trigger_voltage_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[int](https://docs.python.org/3/library/functions.html#int)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### remote_id_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[bool](https://docs.python.org/3/library/functions.html#bool)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### remote_key_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[bool](https://docs.python.org/3/library/functions.html#bool)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### schedule_update_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[dict](https://docs.python.org/3/library/stdtypes.html#dict)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### schedule_delete_listeners *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[int](https://docs.python.org/3/library/functions.html#int)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### on_connect *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[], [Awaitable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Awaitable)[[None](https://docs.python.org/3/library/constants.html#None)] | [None](https://docs.python.org/3/library/constants.html#None)]]*

#### on_disconnect *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[], [Awaitable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Awaitable)[[None](https://docs.python.org/3/library/constants.html#None)] | [None](https://docs.python.org/3/library/constants.html#None)]]*

#### on_ping *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[int](https://docs.python.org/3/library/functions.html#int)], [None](https://docs.python.org/3/library/constants.html#None)]]*

#### ensure_future(\*args, \*\*kwargs)

* **Parameters:**
  * **args** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any))
  * **kwargs** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any))

#### run_coroutine_threadsafe(coro)

* **Parameters:**
  **coro** ([*Coroutine*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Coroutine) *[*[*Any*](https://docs.python.org/3/library/typing.html#typing.Any) *,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any) *,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any) *]*)
* **Return type:**
  *Future*

#### add_handlers(name, on_connect=None, on_disconnect=None, on_ping=None)

Register connection lifecycle callbacks.

* **Parameters:**
  * **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- Unique identifier for this set of handlers
  * **on_connect** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*Awaitable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Awaitable) *[**None* *]*  *|* *None* *]*  *|* *None*) -- Called when connection is established (sync or async)
  * **on_disconnect** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*Awaitable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Awaitable) *[**None* *]*  *|* *None* *]*  *|* *None*) -- Called when connection is lost (sync or async)
  * **on_ping** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*int*](https://docs.python.org/3/library/functions.html#int) *]* *,* *None* *]*  *|* *None*) -- Called with latency in ms after successful ping
* **Return type:**
  None

#### del_handlers(name)

Remove connection lifecycle callbacks by name.

Safe for names that were never registered, or only partially
registered - it does not raise KeyError.

* **Parameters:**
  **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str))
* **Return type:**
  None

#### add_listener(name, door_status_update=None, settings_update=None, sensor_update=None, notifications_update=None, stats_update=None, hw_info_update=None, battery_update=None, timezone_update=None, time_update=None, hold_time_update=None, sensor_trigger_voltage_update=None, sleep_sensor_trigger_voltage_update=None, remote_id_update=None, remote_key_update=None, schedule_update=None, schedule_delete=None)

Register callbacks for device state updates.

* **Parameters:**
  * **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- Unique identifier for this listener
  * **door_status_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *]* *,* *None* *]*  *|* *None*) -- Called with door status string
  * **settings_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *]* *,* *None* *]*  *|* *None*) -- Called with full settings dict
  * **sensor_update** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* [*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* [*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None* *]* *,* *None* *]* *]*  *|* *None*) -- Dict mapping sensor field (or "\*" for all) to a
    callback invoked as `callback(field, value)` where value
    is the coerced boolean, or None if the device sent a value
    `make_bool` does not recognize. Test for None explicitly:
    `if value:` maps "unparseable" onto False, which for a
    safety lock fails in the permissive direction
  * **notifications_update** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* [*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* [*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None* *]* *,* *None* *]* *]*  *|* *None*) -- Dict mapping notification field (or "\*")
    to a callback invoked as `callback(field, value)`
  * **stats_update** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* [*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* [*int*](https://docs.python.org/3/library/functions.html#int) *]* *,* *None* *]* *]*  *|* *None*) -- Dict mapping stats field (or "\*") to a callback
    invoked as `callback(field, value)`
  * **hw_info_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *]* *,* *None* *]*  *|* *None*) -- Called with hardware info dict
  * **battery_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *]* *,* *None* *]*  *|* *None*) -- Called with battery status dict
  * **timezone_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *]* *,* *None* *]*  *|* *None*) -- Called with timezone string
  * **time_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *]* *,* *None* *]*  *|* *None*) -- Called with the door's wall-clock time as the raw
    `asctime` string it sends (see
    `TIME_FORMAT`)
  * **hold_time_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*int*](https://docs.python.org/3/library/functions.html#int) *]* *,* *None* *]*  *|* *None*) -- Called with hold time in **centiseconds**,
    the raw device value (`PowerPetDoor` divides by 100 to
    expose seconds)
  * **sensor_trigger_voltage_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*int*](https://docs.python.org/3/library/functions.html#int) *]* *,* *None* *]*  *|* *None*) -- Called with trigger voltage
  * **sleep_sensor_trigger_voltage_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*int*](https://docs.python.org/3/library/functions.html#int) *]* *,* *None* *]*  *|* *None*) -- Called with sleep trigger voltage
  * **remote_id_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*bool*](https://docs.python.org/3/library/functions.html#bool) *]* *,* *None* *]*  *|* *None*) -- Called with True if device has remote ID
  * **remote_key_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*bool*](https://docs.python.org/3/library/functions.html#bool) *]* *,* *None* *]*  *|* *None*) -- Called with True if device has remote key
  * **schedule_update** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *]* *,* *None* *]*  *|* *None*) -- Called with schedule dict when schedule is added/updated
  * **schedule_delete** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*int*](https://docs.python.org/3/library/functions.html#int) *]* *,* *None* *]*  *|* *None*) -- Called with schedule index when schedule is deleted
* **Return type:**
  None

#### del_listener(name)

Remove all listeners registered under a name.

Safely removes entries - does not raise KeyError if listener wasn't added.

* **Parameters:**
  **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str))
* **Return type:**
  None

#### start()

Start the client and initiate connection.

If no event loop was provided in the constructor and none is
running, a private loop is created and this call blocks until
stop() is called.

* **Return type:**
  None

#### stop()

Stop the client and close the connection (thread-safe).

Marshals the shutdown onto the event loop, so it may be called
from any thread; also stops a private loop created by start().
From the loop thread, shutdown() may be used directly instead.

* **Return type:**
  None

#### shutdown()

Shut down the client: stop reconnecting and close the connection.

Idempotent, and safe to call before connect(). After shutdown()
the client stays down - connect() becomes a no-op - until
reset_shutdown() (or start()) is called. Must be called from the
event loop thread; use stop() from other threads.

* **Return type:**
  None

#### *async* aclose(timeout=None)

Shut down and await outstanding async lifecycle handlers.

[`disconnect()`](#powerpetdoor.client.PowerPetDoorClient.disconnect) deliberately leaves async `on_connect`/
`on_disconnect` handlers running - an `on_disconnect` coroutine
must survive the teardown that triggered it - which means nothing
else ever awaits or cancels them. This is the clean teardown point
for an embedding application: the handlers are given `timeout`
seconds to finish, and whatever is still running is cancelled.

Cancelling `aclose()` itself does not weaken the guarantee: the
cancel step runs from a `finally`, so handlers are cancelled on
the way out rather than left running un-awaited. That is the
normal shutdown shape - an embedding application wrapping
`door.disconnect()` in its own deadline, or being unloaded by a
host framework that cancels the task.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for handlers; defaults to cfg_timeout.
* **Return type:**
  None

#### reset_shutdown()

Re-enable the client after shutdown()/stop() so it may connect again.

* **Return type:**
  None

#### *async* connect()

Establish connection to the device.

Idempotent: a call made while already connected, or while another
connect() is still in flight, is a no-op — the device accepts a
single connection, so a second socket would orphan the first and
hog the device's only slot.

On failure the error is logged and a reconnect attempt is scheduled
with backoff; this method only raises asyncio.CancelledError. That
includes failures `create_connection()` reports as something other
than OSError - an over-long IDNA label or a lone surrogate in the
host raises UnicodeEncodeError, and a port outside 0-65535 raises
OverflowError. No-op after shutdown()/stop().

* **Return type:**
  None

#### connection_made(transport)

asyncio callback for a successful connection.

`PowerPetDoorClient` is a public `asyncio.Protocol`, so it may
be handed to `create_connection()` directly. [`connect()`](#powerpetdoor.client.PowerPetDoorClient.connect)
does not do that - it wires a `_ConnectionAttempt` shim
instead, which knows its own transport.

* **Return type:**
  None

#### connection_lost(exc)

asyncio callback for connection lost (direct `Protocol` wiring).

This is the entry point for a client handed to
`create_connection()` directly. `_ConnectionAttempt` never
comes through here: it knows its own transport and calls
`_on_transport_lost()` after checking identity.

* **Return type:**
  None

#### *async* reconnect(delay)

Reconnect after a delay, unless the client has been shut down.

* **Return type:**
  None

#### disconnect()

Close connection and cleanup.

Safe to call at any time - including before connect() and multiple
times. Pending reconnect attempts and tracked background work are
cancelled, outstanding notify futures are failed with
ConnectionError (never cancelled, so callers can distinguish
disconnection from task cancellation), and on_disconnect handlers
fire only if a connection actually existed.

* **Return type:**
  None

#### handle_connect_failure()

Handler for if we fail to connect to the power pet door.

* **Return type:**
  None

#### *async* keepalive()

Ping once the link has been quiet for `cfg_keepalive` seconds.

An **idle** timer, not a heartbeat: `_write_message()`
reschedules it on every send, so a PING only goes out when nothing
else has. Traffic that is being answered already proves the
connection is alive, and - since
`_record_response_latency()` times those answers - already
reports latency too, so a ping on a busy link would be a frame
spent to learn nothing.

* **Return type:**
  None

#### *async* check_receipt(rawdata)

* **Return type:**
  None

#### enqueue_data(data, priority=3)

Enqueue a message with the given priority.

Lower priority values are processed first. Must be called from
the event loop thread (see class docstring).

* **Parameters:**
  **priority** ([*int*](https://docs.python.org/3/library/functions.html#int))
* **Return type:**
  None

#### *async* dequeue_data()

Send the next queued message, if the connection is idle.

* **Return type:**
  None

#### data_received(data)

asyncio callback for any data received from the power pet door.

All received bytes are untrusted. Non-ASCII bytes are escaped
rather than dropped, so a single bad byte corrupts only the frame
that contains it instead of desynchronizing the stream. The stream
is then framed by the shared scanner (`powerpetdoor.framing`):
garbage is discarded with a warning, malformed JSON frames are
logged and skipped, and exceeding the un-parsed buffer cap drops
the connection. This callback never raises on arbitrary input.

* **Return type:**
  None

#### *async* process_message(msg)

Process an incoming message from the device.

Uses the ResponseHandlerRegistry to dispatch to the appropriate
handler. All network data is untrusted: envelope fields are read
defensively, handler dispatch is isolated so a malformed payload
cannot kill the receive path, and a future paired with the message
is always completed (result or [`CommandError`](#powerpetdoor.client.CommandError)) rather than
left hanging.

* **Parameters:**
  **msg** -- The decoded message.
* **Return type:**
  None

#### send_message(type: [str](https://docs.python.org/3/library/stdtypes.html#str), arg: [str](https://docs.python.org/3/library/stdtypes.html#str), notify: [Literal](https://docs.python.org/3/library/typing.html#typing.Literal)[True], \*\*kwargs: [Any](https://docs.python.org/3/library/typing.html#typing.Any)) → Future

#### send_message(type: [str](https://docs.python.org/3/library/stdtypes.html#str), arg: [str](https://docs.python.org/3/library/stdtypes.html#str), notify: [Literal](https://docs.python.org/3/library/typing.html#typing.Literal)[False] = False, \*\*kwargs: [Any](https://docs.python.org/3/library/typing.html#typing.Any)) → [None](https://docs.python.org/3/library/constants.html#None)

Send a message to the Power Pet Door.

* **Parameters:**
  * **type** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- Message type (COMMAND, CONFIG, or PING)
  * **arg** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- Command or config name
  * **notify** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- If True, returns a Future that resolves with the response
  * **\*\*kwargs** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any)) -- Additional message parameters
* **Returns:**
  asyncio.Future if notify=True, otherwise None. The future
  resolves with the response payload, or raises CommandError
  (device-reported failure or malformed response), TimeoutError
  (message dropped after retries) or ConnectionError (connection
  lost before a response arrived).
* **Return type:**
  *Future* | None

#### *property* available *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the client is connected and available.

#### *property* host *: [str](https://docs.python.org/3/library/stdtypes.html#str)*

The configured host address.

#### *property* port *: [int](https://docs.python.org/3/library/functions.html#int)*

The configured port number.

#### *property* effective_timeout *: [float](https://docs.python.org/3/library/functions.html#float)*

Maximum time to wait for a command response including retries.

This is cfg_timeout \* MAX_FAILED_MSG, representing the total time
the client will try before dropping an unacknowledged message.
