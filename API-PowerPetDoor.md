# PowerPetDoor

The high-level interface: cached state, properties, async control
methods, callbacks. Prefer this over [PowerPetDoorClient](API-PowerPetDoorClient) unless you need the
protocol itself.

<a id="module-powerpetdoor.door"></a>

High-level Power Pet Door interface.

This module provides a Pythonic facade over the low-level PowerPetDoorClient,
offering cached state, type-safe enums, and simple async methods.

Example usage:

```python
from powerpetdoor import PowerPetDoor, DoorStatus

async def main():
    door = PowerPetDoor("192.168.1.100")
    await door.connect()

    print(f"Door is {door.status.name}")
    print(f"Battery: {door.battery_percent}%")

    if door.is_closed:
        await door.open()

    await door.set_hold_time(15)
    await door.disconnect()
```

### powerpetdoor.door.REFRESH_STEP_SETTINGS *: Final* *= 'settings'*

The step of [`PowerPetDoor.refresh()`](#powerpetdoor.door.PowerPetDoor.refresh) that reads `GET_SETTINGS` and
`GET_NOTIFICATIONS`. Named because it is the one a consumer usually
cares about: it carries the power flag, the sensor enables and the hold
time, so a consumer serving a stale copy of it misreports the door.

### powerpetdoor.door.REFRESH_STEPS *: Final* *= ('status', 'settings', 'battery', 'stats', 'hardware_info')*

Every step [`PowerPetDoor.refresh()`](#powerpetdoor.door.PowerPetDoor.refresh) runs, in the order it gathers
them, and the vocabulary its return value is drawn from. Exported so a
caller can test for a step by name instead of spelling the string.

### *class* powerpetdoor.door.DoorStatus(\*values)

Bases: [`Enum`](https://docs.python.org/3/library/enum.html#enum.Enum)

Door operational states.

#### IDLE *= 'DOOR_IDLE'*

#### CLOSED *= 'DOOR_CLOSED'*

#### RISING *= 'DOOR_RISING'*

#### SLOWING *= 'DOOR_SLOWING'*

#### HOLDING *= 'DOOR_HOLDING'*

#### KEEPUP *= 'DOOR_KEEPUP'*

#### CLOSING *= 'DOOR_CLOSING'*

The door has begun closing and the flap is still up. Measured as the
first of the three closing states a real door reports.

#### CLOSING_TOP_OPEN *= 'DOOR_CLOSING_TOP_OPEN'*

#### CLOSING_MID_OPEN *= 'DOOR_CLOSING_MID_OPEN'*

#### POWEROFF *= 'DOOR_POWEROFF'*

The unit is switched off - what the door answers while
`power_state` is false. The flap is down and the motor will not
run, so this counts as closed.

#### UNKNOWN *= 'UNKNOWN'*

Status string not recognized (e.g. newer firmware); the door is in
an indeterminate state - neither is_open nor is_closed is True.

#### *classmethod* from_string(value)

Convert a string status to enum.

Unrecognized status strings map to [`UNKNOWN`](#powerpetdoor.door.DoorStatus.UNKNOWN) with a warning
logged - never silently claim a possibly-open door is closed.

* **Parameters:**
  **value** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- The status string the device sent.
* **Return type:**
  [*DoorStatus*](#powerpetdoor.door.DoorStatus)

### *class* powerpetdoor.door.NotificationSettings(inside_on=False, inside_off=False, outside_on=False, outside_off=False, low_battery=False)

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Door notification configuration.

* **Parameters:**
  * **inside_on** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **inside_off** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **outside_on** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **outside_off** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **low_battery** ([*bool*](https://docs.python.org/3/library/functions.html#bool))

#### inside_on *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= False*

#### inside_off *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= False*

#### outside_on *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= False*

#### outside_off *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= False*

#### low_battery *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= False*

### *class* powerpetdoor.door.BatteryInfo(percent=100, present=True, ac_present=True)

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Battery status information.

* **Parameters:**
  * **percent** ([*int*](https://docs.python.org/3/library/functions.html#int))
  * **present** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **ac_present** ([*bool*](https://docs.python.org/3/library/functions.html#bool))

#### percent *: [int](https://docs.python.org/3/library/functions.html#int)* *= 100*

#### present *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= True*

#### ac_present *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= True*

#### *property* charging *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the battery is charging (AC present and not full).

#### *property* discharging *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the battery is discharging (no AC and battery present).

### *class* powerpetdoor.door.ScheduleTime(hour=0, minute=0)

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

A time of day for scheduling.

* **Parameters:**
  * **hour** ([*int*](https://docs.python.org/3/library/functions.html#int))
  * **minute** ([*int*](https://docs.python.org/3/library/functions.html#int))

#### hour *: [int](https://docs.python.org/3/library/functions.html#int)* *= 0*

#### minute *: [int](https://docs.python.org/3/library/functions.html#int)* *= 0*

#### to_dict()

Convert to protocol dict format.

* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [int](https://docs.python.org/3/library/functions.html#int)]

#### *classmethod* from_dict(data, name='time')

Create from protocol dict.

Everything here comes off the wire and is untrusted: a device that
answers `in_start_time: 5` (or `null`, or a list) must produce a
`ValueError` the caller can handle, not an `AttributeError` out
of a documented coroutine.

* **Parameters:**
  * **data** ([*object*](https://docs.python.org/3/library/functions.html#object)) -- The `{hour, min}` mapping from the device.
  * **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- Field name used in error messages.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) -- If the value is not a valid `{hour, min}` mapping.
* **Return type:**
  [*ScheduleTime*](#powerpetdoor.door.ScheduleTime)

### *class* powerpetdoor.door.Schedule(index=0, enabled=True, days_of_week=<factory>, inside=False, outside=False, start=<factory>, end=<factory>)

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

A door schedule entry.

Each schedule entry controls ONE sensor (inside or outside) for specific
days and a time window. The inside and outside fields indicate which
sensor this entry applies to.

Protocol format:
: - daysOfWeek: list of 7 ints [Sun, Mon, Tue, Wed, Thu, Fri, Sat]
  - inside/outside: bool flags for which sensor
  - Time fields use prefix (in/out) + StartTime/EndTime

* **Parameters:**
  * **index** ([*int*](https://docs.python.org/3/library/functions.html#int))
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **days_of_week** ([*list*](https://docs.python.org/3/library/stdtypes.html#list) *[*[*bool*](https://docs.python.org/3/library/functions.html#bool) *]*)
  * **inside** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **outside** ([*bool*](https://docs.python.org/3/library/functions.html#bool))
  * **start** ([*ScheduleTime*](#powerpetdoor.door.ScheduleTime))
  * **end** ([*ScheduleTime*](#powerpetdoor.door.ScheduleTime))

#### index *: [int](https://docs.python.org/3/library/functions.html#int)* *= 0*

#### enabled *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= True*

#### days_of_week *: [list](https://docs.python.org/3/library/stdtypes.html#list)[[bool](https://docs.python.org/3/library/functions.html#bool)]*

#### inside *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= False*

#### outside *: [bool](https://docs.python.org/3/library/functions.html#bool)* *= False*

#### start *: [ScheduleTime](#powerpetdoor.door.ScheduleTime)*

#### end *: [ScheduleTime](#powerpetdoor.door.ScheduleTime)*

#### to_dict()

Serialize for the wire, client-to-device.

This builds the `SET_SCHEDULE` payload the library **sends**, so
every field's spelling comes from
`SCHEDULE_WIRE_TO_DEVICE` — the single
marked place those choices live. Notably `enabled` goes out as a
JSON boolean, *not* the `"1"`/`"0"` string the simulator
replies with: the simulator emits the *device->client* direction,
so the two are not twins and are not required to agree.

Parsers on both sides stay liberal regardless
(`coerce_schedule_flag` and `schedule_entry_content_key` both
go through `make_bool`), so `true`/`"1"`/`1` are read
identically whichever direction they arrive from.

* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any)]

#### window_is_empty()

Whether this entry, AS THIS LIBRARY WOULD SEND IT, never fires.

The end is normalised first, so this answers the useful question -
"if I write this, will it do anything?" - rather than the literal
one. The two differ for **every window ending at 00:00**, not just
`00:00-00:00`: a door literally holding `20:00-00:00` is gating
that sensor off right now, because its engine compares
`start <= now < end` and an end of 0 is never past a start of
1200. This reports False for all of them, because *sending* one
rewrites the end to `24:00` and it becomes a real window.

So for a schedule you have just READ from a door, False here does
not mean "this is doing something" - it means "this would do
something if you saved it back". Re-saving is what makes the door
agree.

See `powerpetdoor.schedule.schedule_window_is_empty()`. Worth
asking, because a window that can never fire and one that is switched
off look identical in a listing but only one of them is deliberate.

* **Return type:**
  [bool](https://docs.python.org/3/library/functions.html#bool)

#### validate_for_send()

Raise if this entry could never fire on a real door.

Applied when SENDING only. A door asked for a window that ends before
it begins accepts it, echoes it back unchanged, and then silently
never acts on it - so nothing downstream catches the mistake, and the
user is left with a schedule that reads correctly and does nothing.

The end is normalised first, so `22:00-00:00` passes (it goes out
as `22:00-24:00`) while `23:00-01:00` is refused: the device
cannot express a window running into the next day at all, and the
caller has to spell it as two entries.

`<=`, not `<`: a window whose end EQUALS its start is empty too -
`09:00-09:00` leaves the sensor disabled - and it is the worst
of the three to let through, because
the door takes it and simply stops permitting the sensor with nothing
anywhere to say why.

* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) -- If the window covers no time.
* **Return type:**
  None

#### *classmethod* from_dict(data)

Create from protocol dict.

Every field here comes off the wire and is untrusted. Each is
validated through the shared coercion helpers in
`powerpetdoor.schedule` - the same ones the simulator's
parser uses - so a malformed device reply raises a `ValueError`
naming the offending field instead of a `TypeError` /
`AttributeError` escaping a documented public coroutine (or being
swallowed by listener isolation, silently freezing the cached
schedule list).

* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) -- If the payload is not a schedule-shaped mapping, or
      a field is not coercible / out of its protocol range.
* **Parameters:**
  **data** ([*object*](https://docs.python.org/3/library/functions.html#object))
* **Return type:**
  [*Schedule*](#powerpetdoor.door.Schedule)

### *class* powerpetdoor.door.PowerPetDoor(host, port=3000, , keepalive=30.0, timeout=10.0, reconnect=5.0, loop=None)

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

High-level interface to a Power Pet Door.

Provides a Pythonic API for controlling and monitoring a Power Pet Door,
with cached state updated via callbacks and simple async methods.

### Example

door = PowerPetDoor("192.168.1.100")
await door.connect()

# Read state via properties
print(door.status)
print(door.battery_percent)

# Control via async methods
await door.open()
await door.set_power(True)

await door.disconnect()

#### WARNING
**Commands issued while disconnected are queued, not refused, and
they execute on the next connection.** This is a *physical* door.
`open()`/`close()`/`toggle()`/`cycle()` are
fire-and-forget: with no transport there is nothing to write to,
so the message sits in the client's priority queue until a
connection appears - and then the door opens, unattended, for a
request the caller was told nothing about. Measured against a real
device emulation: `open()` returned in 0.000 s during a
reconnect window and the door latched open 4.0 s later.

This is deliberate (`PowerPetDoorClient` flushes
its queue on connect), and it is what makes a command survive a
transient drop. Check [`connected`](#powerpetdoor.door.PowerPetDoor.connected) first if you need "refuse
when offline" instead:

```python
if not door.connected:
    raise ConnectionError("door is offline")
await door.open()
```

The awaited setters have the same semantics: they wait
[`default_timeout`](#powerpetdoor.door.PowerPetDoor.default_timeout) and then raise `TimeoutError` with a
message saying the command is still queued. See "Behaviour while
disconnected" in `docs/door.md`.

* **Parameters:**
  * **host** ([*str*](https://docs.python.org/3/library/stdtypes.html#str))
  * **port** ([*int*](https://docs.python.org/3/library/functions.html#int))
  * **keepalive** ([*float*](https://docs.python.org/3/library/functions.html#float))
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float))
  * **reconnect** ([*float*](https://docs.python.org/3/library/functions.html#float))
  * **loop** ([*asyncio.AbstractEventLoop*](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.AbstractEventLoop) *|* *None*)

#### *property* connected *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the door is currently connected.

#### *property* host *: [str](https://docs.python.org/3/library/stdtypes.html#str)*

The door's IP address or hostname.

#### *property* port *: [int](https://docs.python.org/3/library/functions.html#int)*

The door's TCP port.

#### *property* default_timeout *: [float](https://docs.python.org/3/library/functions.html#float)*

Default timeout for commands, based on client retry configuration.

This is the client's effective_timeout (cfg_timeout \* MAX_FAILED_MSG),
which represents the maximum time the client will attempt to get a
response before dropping the message.

#### *property* latency *: [float](https://docs.python.org/3/library/functions.html#float) | [None](https://docs.python.org/3/library/constants.html#None)*

Network latency to the door in seconds.

This is determined from the round-trip time of ping/pong messages.
Returns None if no ping has been received yet (e.g., before connection
or if keepalive is disabled).

#### *async* connect(, timeout=None)

Connect to the door and fetch initial state.

Waits (event-driven, no polling) for the connection to establish
and performs an initial refresh() so cached properties are valid
when this returns. May be called again after disconnect().

Idempotent: calling connect() while already connected is a no-op,
so a defensive re-connect cannot open a second socket to the
single-connection device and orphan the live one.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for the connection to establish.
  Defaults to default_timeout.
* **Raises:**
  [**ConnectionError**](https://docs.python.org/3/library/exceptions.html#ConnectionError) -- If the connection is not established within
      the timeout. The client is fully shut down first (no
      background reconnect keeps running), so connect() may
      safely be retried.
* **Return type:**
  None

#### *async* disconnect()

Disconnect from the door and stop automatic reconnection.

Async lifecycle handlers still in flight (e.g. the `on_disconnect`
this call itself triggers) are awaited, then cancelled if they
overrun `default_timeout`, so nothing outlives this call.

Idempotent: safe to call multiple times, and before connect().

* **Return type:**
  None

#### *property* status *: [DoorStatus](#powerpetdoor.door.DoorStatus)*

Current door status.

#### *property* is_open *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the door is open or opening.

#### *property* is_closed *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the door is fully closed.

#### *property* is_closing *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the door is currently closing.

#### *property* position *: [int](https://docs.python.org/3/library/functions.html#int)*

Door position as percentage (0=closed, 100=fully open).

The table lives in `DOOR_POSITIONS`,
shared with the simulator's `position` script condition. Note
that `DOOR_CLOSING` is 100: the motor has started but the flap
has not moved, so the door is still fully open.

#### *async* open()

Open the door and keep it open until [`close()`](#powerpetdoor.door.PowerPetDoor.close) is called.

Sends `OPEN_AND_HOLD`, which parks the door in
[`DoorStatus.KEEPUP`](#powerpetdoor.door.DoorStatus.KEEPUP). "Open" means the door is open and stays
open: the hold timer does not apply, and only an explicit
[`close()`](#powerpetdoor.door.PowerPetDoor.close) (or the door's own button) brings it down. For the
timed open that closes itself, see [`cycle()`](#powerpetdoor.door.PowerPetDoor.cycle).

* **Return type:**
  None

#### *async* close()

Close the door.

* **Return type:**
  None

#### *async* toggle()

Toggle the door - open if closed, close if open.

Opening goes through [`open()`](#powerpetdoor.door.PowerPetDoor.open), so a toggled-open door stays
open until it is toggled back.

**Does nothing mid-travel**, in either direction. This used to test
[`is_open`](#powerpetdoor.door.PowerPetDoor.is_open), which is deliberately wider than "open" - it covers
`RISING` and `SLOWING` too, so that a consumer rendering a cover
entity sees a door that is on its way up as open rather than closed.
Toggling read that as "open, so close it" and reversed a door that
was still rising. Nothing but an obstruction is known to interrupt a
real door in motion, so a toggle mid-travel is a no-op.

* **Return type:**
  None

#### *async* cycle()

Run a full door cycle: open, hold for `hold_time`, close.

Sends `OPEN`, the timed open - the same thing a pet triggering a
sensor gets. The door rises, sits in [`DoorStatus.HOLDING`](#powerpetdoor.door.DoorStatus.HOLDING) for
the configured hold time, then closes itself. Use [`open()`](#powerpetdoor.door.PowerPetDoor.open) for
an open that stays open.

* **Return type:**
  None

#### *property* inside_sensor *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the inside sensor is enabled.

#### *async* set_inside_sensor(enabled, , timeout=None)

Enable or disable the inside sensor.

* **Parameters:**
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- Whether to enable the sensor.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* outside_sensor *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the outside sensor is enabled.

#### *async* set_outside_sensor(enabled, , timeout=None)

Enable or disable the outside sensor.

* **Parameters:**
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- Whether to enable the sensor.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* power *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the door is powered on.

#### *async* set_power(enabled, , timeout=None)

Turn door power on or off.

* **Parameters:**
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- Whether to enable power.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* auto *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether automatic scheduling is enabled.

#### *async* set_auto(enabled, , timeout=None)

Enable or disable automatic scheduling.

* **Parameters:**
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- Whether to enable auto mode.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* safety_lock *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether outside sensor safety lock is enabled.

#### *async* set_safety_lock(enabled, , timeout=None)

Enable or disable outside sensor safety lock.

* **Parameters:**
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- Whether to enable safety lock.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* autoretract *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether auto-retract on obstruction is enabled.

#### *async* set_autoretract(enabled, , timeout=None)

Enable or disable auto-retract on obstruction.

* **Parameters:**
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- Whether to enable auto-retract.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* pet_proximity_keep_open *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether door stays open when pet is in proximity.

Note: This is the inverse of 'command lockout' in the protocol.

#### *async* set_pet_proximity_keep_open(enabled, , timeout=None)

Enable or disable keeping door open when pet is in proximity.

Note: This uses inverted logic - enabling this feature disables
command lockout in the protocol.

* **Parameters:**
  * **enabled** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) -- Whether to enable pet proximity keep-open.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* hold_time *: [float](https://docs.python.org/3/library/functions.html#float)*

Time in seconds the door stays open after sensor trigger.

#### *async* set_hold_time(seconds, , timeout=None)

Set the hold-open time in seconds.

* **Parameters:**
  * **seconds** ([*float*](https://docs.python.org/3/library/functions.html#float)) -- Hold time in seconds.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* timezone *: [str](https://docs.python.org/3/library/stdtypes.html#str)*

The door's timezone (POSIX format).

#### *async* set_timezone(tz, , timeout=None)

Set the door's timezone, from either spelling.

The wire carries **POSIX only** - `EST5EDT,M3.2.0,M11.1.0` - in
both directions, and the door refuses anything else. An IANA name
is what a caller actually has, though: Home Assistant holds
`America/New_York`, not a DST rule. Converting is this layer's
job, so a caller passing either gets the same result and neither
has to know what the wire wants.

* **Parameters:**
  * **tz** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) -- A POSIX TZ string, or an IANA name to convert.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) -- If `tz` is neither a POSIX TZ string nor an IANA
      name that can be converted to one. Raised here rather than
      letting the door refuse it, so the caller learns which of
      the two it got wrong.
* **Return type:**
  None

#### *property* sensor_trigger_voltage *: [int](https://docs.python.org/3/library/functions.html#int)*

Capacitive sensor trigger threshold, in millivolts.

Read out of `GET_SETTINGS`; a typical unit reports 2000.

#### *async* set_sensor_trigger_voltage(millivolts, , timeout=None)

Set the sensor trigger threshold.

* **Parameters:**
  * **millivolts** ([*int*](https://docs.python.org/3/library/functions.html#int)) -- The new threshold. Settable and read back
    (2000 -> 1500 -> 2000).
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* sleep_sensor_trigger_voltage *: [int](https://docs.python.org/3/library/functions.html#int)*

Sensor trigger threshold used in the door's sleep state, in mV.

#### *async* set_sleep_sensor_trigger_voltage(millivolts, , timeout=None)

Set the sleep-state sensor trigger threshold.

* **Parameters:**
  * **millivolts** ([*int*](https://docs.python.org/3/library/functions.html#int)) -- The new threshold. Settable and read back
    (2000 -> 1800 -> 2000).
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* has_remote_id *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the door has a remote ID paired.

Populated by [`refresh_remote_info()`](#powerpetdoor.door.PowerPetDoor.refresh_remote_info); it is not part of
`GET_SETTINGS`, so it stays at its default until that runs.

#### *property* has_remote_key *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether the door has a remote key paired.

#### *async* refresh_remote_info(, timeout=None)

Query whether a remote ID and remote key are paired.

Deliberately not part of [`refresh()`](#powerpetdoor.door.PowerPetDoor.refresh): it is static pairing
information, not live state, and two extra round trips on every
reconnect buy nothing.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for each response. Defaults to
  default_timeout.
* **Return type:**
  None

#### *property* device_time *: [str](https://docs.python.org/3/library/stdtypes.html#str)*

The door's own wall clock, as it last reported it.

The raw `asctime` string the device sends, in *its* configured
timezone, or `""` before [`refresh_time()`](#powerpetdoor.door.PowerPetDoor.refresh_time) has run. Kept as
the device spelled it: it is a snapshot, not a live clock, and the
door was observed to answer a stale frame occasionally.

Use [`refresh_time()`](#powerpetdoor.door.PowerPetDoor.refresh_time) to fetch and parse a fresh one.

#### *async* refresh_time(, timeout=None)

Read the door's own wall clock.

Schedules are evaluated against this clock, so it is the only way
to check that a door will fire a schedule when you expect it to -
a door whose timezone or clock is wrong opens on the wrong
schedule with nothing else to show for it.

Deliberately not part of [`refresh()`](#powerpetdoor.door.PowerPetDoor.refresh): it is a diagnostic, and
it goes stale the moment it arrives.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for the response. Defaults to
  default_timeout.
* **Returns:**
  The reported time as an **aware**
  [`datetime`](https://docs.python.org/3/library/datetime.html#datetime.datetime), converted to this machine's local
  timezone, or None if the string was unparseable - in which
  case [`device_time`](#powerpetdoor.door.PowerPetDoor.device_time) still holds it verbatim.

  The device sends a bare `asctime()` string with no offset,
  so the reading is interpreted in [`timezone`](#powerpetdoor.door.PowerPetDoor.timezone) - the
  door's own - and then converted. Being aware is what makes it
  usable: comparing a naive value against `datetime.now(tz)`
  raises, and against `datetime.now()` it is silently wrong
  unless the caller happens to share the door's timezone.

  To see the face value the door reported, either read
  [`device_time`](#powerpetdoor.door.PowerPetDoor.device_time), which is untouched, or convert back with
  `result.astimezone(resolve_tzinfo(door.timezone))`. Note
  `resolve_tzinfo` and not `ZoneInfo`: [`timezone`](#powerpetdoor.door.PowerPetDoor.timezone) holds
  the POSIX string the door reports, which `ZoneInfo` cannot
  take.

  Falls back to a naive value only when [`timezone`](#powerpetdoor.door.PowerPetDoor.timezone) has not
  been read yet (call [`refresh_settings()`](#powerpetdoor.door.PowerPetDoor.refresh_settings) first) or does
  not resolve.
* **Return type:**
  [*datetime*](https://docs.python.org/3/library/datetime.html#datetime.datetime) | None

#### *property* battery_percent *: [int](https://docs.python.org/3/library/functions.html#int)*

Battery percentage (0-100).

#### *property* battery_present *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether a battery is present.

#### *property* ac_present *: [bool](https://docs.python.org/3/library/functions.html#bool)*

Whether AC power is connected.

#### *property* battery *: [BatteryInfo](#powerpetdoor.door.BatteryInfo)*

Full battery information.

#### *property* firmware_version *: [str](https://docs.python.org/3/library/stdtypes.html#str)*

Firmware version string.

#### *property* hardware_version *: [str](https://docs.python.org/3/library/stdtypes.html#str)*

Hardware version string.

#### *property* hardware_info *: [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [Any](https://docs.python.org/3/library/typing.html#typing.Any)]*

Full hardware information dict.

#### *property* total_open_cycles *: [int](https://docs.python.org/3/library/functions.html#int)*

Total number of door open cycles.

#### *property* total_auto_retracts *: [int](https://docs.python.org/3/library/functions.html#int)*

Total number of automatic retractions.

#### *property* notifications *: [NotificationSettings](#powerpetdoor.door.NotificationSettings)*

Current notification settings.

#### *async* set_notifications(, inside_on=None, inside_off=None, outside_on=None, outside_off=None, low_battery=None, timeout=None)

Update notification settings.

Only specified settings are changed; others remain unchanged.

* **Parameters:**
  * **inside_on** ([*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None*) -- Notify when inside sensor triggers.
  * **inside_off** ([*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None*) -- Notify when inside sensor deactivates.
  * **outside_on** ([*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None*) -- Notify when outside sensor triggers.
  * **outside_off** ([*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None*) -- Notify when outside sensor deactivates.
  * **low_battery** ([*bool*](https://docs.python.org/3/library/functions.html#bool) *|* *None*) -- Notify on low battery.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *property* schedules *: [list](https://docs.python.org/3/library/stdtypes.html#list)[[Schedule](#powerpetdoor.door.Schedule)]*

Current list of schedules.

#### *async* get_schedule(index, , timeout=None)

Fetch a specific schedule by index.

* **Parameters:**
  * **index** ([*int*](https://docs.python.org/3/library/functions.html#int)) -- Schedule index (0-based).
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  [*Schedule*](#powerpetdoor.door.Schedule)

#### *async* set_schedule(schedule, , timeout=None)

Create or update a schedule.

* **Parameters:**
  * **schedule** ([*Schedule*](#powerpetdoor.door.Schedule)) -- The schedule to set.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) -- If the window ends before it begins. The device would
      accept such an entry and never act on it, so it is refused
      here rather than written and quietly ignored.
* **Return type:**
  None

#### *async* delete_schedule(index, , timeout=None)

Delete a schedule by index.

* **Parameters:**
  * **index** ([*int*](https://docs.python.org/3/library/functions.html#int)) -- Schedule index to delete.
  * **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *async* refresh_schedules(, timeout=None)

Refresh and return the schedule list.

This performs a two-step fetch matching the real device behavior:
1. Get list of schedule indices
2. Fetch each schedule individually

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  [list](https://docs.python.org/3/library/stdtypes.html#list)[[*Schedule*](#powerpetdoor.door.Schedule)]

#### on_status_change(callback)

Register a callback for door status changes.

* **Parameters:**
  **callback** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*DoorStatus*](#powerpetdoor.door.DoorStatus) *]* *,* *None* *]*)
* **Return type:**
  None

#### on_settings_change(callback)

Register a callback for settings changes.

* **Parameters:**
  **callback** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any) *]* *]* *,* *None* *]*)
* **Return type:**
  None

#### on_connect(callback)

Register a callback for when the door connects.

* **Parameters:**
  **callback** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* *None* *]*)
* **Return type:**
  None

#### on_disconnect(callback)

Register a callback for when the door disconnects.

* **Parameters:**
  **callback** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* *None* *]*)
* **Return type:**
  None

#### on_schedule_change(callback)

Register a callback for schedule changes.

The callback receives the updated list of schedules whenever
a schedule is added, updated, or deleted.

* **Parameters:**
  **callback** ([*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[*[*list*](https://docs.python.org/3/library/stdtypes.html#list) *[*[*Schedule*](#powerpetdoor.door.Schedule) *]* *]* *,* *None* *]*)
* **Return type:**
  None

#### *async* refresh(, timeout=None)

Refresh all cached state from the door.

Individual step failures are logged and do not abort the rest;
properties whose refresh failed keep their previous cached value.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for each response. Defaults to default_timeout.
* **Returns:**
  The names of the steps that did not land, drawn from
  [`REFRESH_STEPS`](#powerpetdoor.door.REFRESH_STEPS) and in that order. Empty when the whole
  cache is current, which is the only way a caller can know.

  Not every step is equally load-bearing, which is why this
  names them rather than returning a bool: `hardware_info` is
  static and a dropped read of it costs nothing, while
  `settings` carries the power flag that decides whether a
  consumer shows the door as working at all.
* **Return type:**
  [list](https://docs.python.org/3/library/stdtypes.html#list)[[str](https://docs.python.org/3/library/stdtypes.html#str)]

#### *async* refresh_status(, timeout=None)

Refresh and return the door status.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  [*DoorStatus*](#powerpetdoor.door.DoorStatus)

#### *async* refresh_settings(, timeout=None)

Refresh all settings from the door.

Individual step failures are logged and do not abort the other
step; settings whose refresh failed keep their cached value.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for each response. Defaults to default_timeout.
* **Returns:**
  The names of the commands that did not land - empty when both
  did. `GET_SETTINGS` and `GET_NOTIFICATIONS` are separate
  commands and fail separately, so the two are named rather than
  collapsed: losing the first leaves the power flag and the
  sensor enables stale, losing the second leaves only the five
  notification toggles stale.
* **Return type:**
  [list](https://docs.python.org/3/library/stdtypes.html#list)[[str](https://docs.python.org/3/library/stdtypes.html#str)]

#### *async* refresh_battery(, timeout=None)

Refresh and return battery info.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  [*BatteryInfo*](#powerpetdoor.door.BatteryInfo)

#### *async* refresh_stats(, timeout=None)

Refresh door statistics.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  None

#### *async* refresh_hardware_info(, timeout=None)

Refresh and return hardware info.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/library/functions.html#float) *|* *None*) -- Seconds to wait for response. Defaults to default_timeout.
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)[[str](https://docs.python.org/3/library/stdtypes.html#str), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any)]
