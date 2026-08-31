# Protocol reference

Every one of the 42 commands the door implements, generated from
`schemas/asyncapi.json` - which is itself generated from the code, so
this cannot drift from what the simulator speaks.

This is the *reference*. **[Protocol](Protocol)** is the *explanation*:
why the door behaves as it does, which commands accept a value and
quietly discard it, and what silence means.

> A reply that never arrives is a **dropped request**, not an answer.
> Never read silence as success or as failure - reissue the request.

## [Door motion](Protocol-Door-Motion)

Moving the flap, and the status the door pushes while it moves.

| Command | What it does |
| --- | --- |
| [`CLOSE`](Protocol-Door-Motion#close) | Close the flap. A pet detected on the way down retracts it again when auto-retract is on. |
| [`OPEN`](Protocol-Door-Motion#open) | Open the flap and let it close again on its own timer. The door answers immediately with the state it has entered, not the state it will reach - expect a sequence of unsolicited status pushes as it travels. |
| [`OPEN_AND_HOLD`](Protocol-Door-Motion#open_and_hold) | Open the flap and hold it open until something closes it. Unlike OPEN, no timer will bring it down. |

## [Settings](Protocol-Settings)

The switches and values that configure the door.

| Command | What it does |
| --- | --- |
| [`DISABLE_AUTORETRACT`](Protocol-Settings#disable_autoretract) | Let the flap close against an obstruction. Answers with the whole settings object. |
| [`DISABLE_CMD_LOCKOUT`](Protocol-Settings#disable_cmd_lockout) | Let a pet lingering in the doorway hold the door open past its timer. |
| [`DISABLE_INSIDE`](Protocol-Settings#disable_inside) | Stop the indoor sensor opening the door. A pet already waiting there stays shut in until it is switched back on. |
| [`DISABLE_OUTSIDE`](Protocol-Settings#disable_outside) | Stop the outdoor sensor opening the door, shutting a pet out until it is switched back on. |
| [`DISABLE_OUTSIDE_SENSOR_SAFETY_LOCK`](Protocol-Settings#disable_outside_sensor_safety_lock) | Let the schedule govern the outdoor sensor again, so a pet outside its window is not let in. |
| [`DISABLE_TIMERS`](Protocol-Settings#disable_timers) | Ignore the stored schedules entirely; the sensors then work at any hour of any day. |
| [`ENABLE_AUTORETRACT`](Protocol-Settings#enable_autoretract) | Reopen the flap if it meets something on the way down. Answers with the whole settings object rather than the one field. |
| [`ENABLE_CMD_LOCKOUT`](Protocol-Settings#enable_cmd_lockout) | Stop the door holding itself open for a pet lingering nearby; it closes on its timer regardless. The vendor app spells this as turning *allow pet to keep door open* off. |
| [`ENABLE_INSIDE`](Protocol-Settings#enable_inside) | Let the indoor sensor open the door for a pet wanting out. A pet already waiting there is admitted as soon as this takes effect. |
| [`ENABLE_OUTSIDE`](Protocol-Settings#enable_outside) | Let the outdoor sensor open the door for a pet wanting in, subject to the schedule unless the safety lock overrides it. |
| [`ENABLE_OUTSIDE_SENSOR_SAFETY_LOCK`](Protocol-Settings#enable_outside_sensor_safety_lock) | Always allow a pet in, whatever the schedule says. The vendor app calls this *always allow pet entry inside override timers*. Despite the wire name it grants entry rather than denying it. |
| [`ENABLE_TIMERS`](Protocol-Settings#enable_timers) | Apply the stored schedules. The vendor app calls this *timers*. With it off the sensors work around the clock. |
| [`POWER_OFF`](Protocol-Settings#power_off) | Switch the door off. An open flap closes, and the door stops responding to pets until it is switched back on. |
| [`POWER_ON`](Protocol-Settings#power_on) | Switch the door on so it responds to its sensors and schedules again. The flap is not moved by this. |
| [`SET_HOLD_TIME`](Protocol-Settings#set_hold_time) | Set how long the door stays open before closing itself. Sent in centiseconds; GET_SETTINGS reports the same value as `holdOpenTime`. |
| [`SET_SENSOR_TRIGGER_VOLTAGE`](Protocol-Settings#set_sensor_trigger_voltage) | Set how strong a collar signal must be to count as a pet. Raising it makes the door less eager; lowering it catches a weak collar. |
| [`SET_SLEEP_SENSOR_TRIGGER_VOLTAGE`](Protocol-Settings#set_sleep_sensor_trigger_voltage) | Set how strong a collar signal must be to wake a closed door. Takes `voltage`, while its getter answers `sleepSensorTriggerVoltage`. |
| [`SET_TIMEZONE`](Protocol-Settings#set_timezone) | Set the zone schedules are evaluated against. Takes a POSIX rule, which is also what every reader answers with. |

## [Information](Protocol-Information)

Reading the door's state, hardware and statistics.

| Command | What it does |
| --- | --- |
| [`GET_DOOR_BATTERY`](Protocol-Information#get_door_battery) | Charge, whether a battery is fitted, and whether mains is connected. Reports 0% when no battery is present rather than omitting the field. |
| [`GET_DOOR_OPEN_STATS`](Protocol-Information#get_door_open_stats) | Lifetime counters: completed cycles, and times the flap reversed on an obstruction. |
| [`GET_DOOR_STATUS`](Protocol-Information#get_door_status) | Where the flap is in its travel. The same value arrives unprompted whenever it changes, so a client that only polls this is doing work the door already does for it. |
| [`GET_HOLD_TIME`](Protocol-Information#get_hold_time) | How long the door stays open before closing itself, in centiseconds. |
| [`GET_HW_INFO`](Protocol-Information#get_hw_info) | Firmware and hardware versions, delivered as five separate integers rather than a version string. |
| [`GET_POWER`](Protocol-Information#get_power) | Whether the unit is powered - in practice whether the motor is live. With it off the door refuses to move. Answers `power_state` as the string `"true"`/`"false"`, where `GET_SENSORS` answers with ints. |
| [`GET_SENSORS`](Protocol-Information#get_sensors) | Whether each proximity sensor is switched on. This reports the *enables*, not whether a pet is standing at one. |
| [`GET_SENSOR_TRIGGER_VOLTAGE`](Protocol-Information#get_sensor_trigger_voltage) | The threshold used to keep noticing a collar once the door is awake. |
| [`GET_SETTINGS`](Protocol-Information#get_settings) | Every configurable value in one call - power, both sensors, schedules on/off, the safety lock, command lockout, auto-retract, timezone, hold time and both trigger voltages. Cheaper than the individual getters and the only way to read several of them, since their dedicated GET_ commands do not exist. |
| [`GET_SLEEP_SENSOR_TRIGGER_VOLTAGE`](Protocol-Information#get_sleep_sensor_trigger_voltage) | The threshold used to notice a collar while the door is closed, as distinct from the one used once it is awake. |
| [`GET_TIME`](Protocol-Information#get_time) | The door's own clock. Read-only, and the only way to confirm a schedule will fire when you expect it to. |
| [`GET_TIMERS_ENABLED`](Protocol-Information#get_timers_enabled) | Whether **scheduling** is in force - the read side of `ENABLE_TIMERS`/`DISABLE_TIMERS`. This is a different thing from the sensor enables `GET_SENSORS` reports and from the unit power in `GET_POWER`. Answers `timersEnabled` as the string `"true"`/`"false"`. |
| [`GET_TIMEZONE`](Protocol-Information#get_timezone) | The zone the door evaluates schedules against. A door in the wrong zone opens on the wrong schedule with nothing else to show for it. |
| [`HAS_REMOTE_ID`](Protocol-Information#has_remote_id) | Whether a remote control is paired. Answers under `has_id`, not the camelCase spelling the rest of the protocol would suggest. |
| [`HAS_REMOTE_KEY`](Protocol-Information#has_remote_key) | Whether a remote key is paired. Answers under `has_key`. |

## [Schedules](Protocol-Schedules)

Reading and writing the schedule slots.

| Command | What it does |
| --- | --- |
| [`DELETE_SCHEDULE`](Protocol-Schedules#delete_schedule) | Empty one schedule slot. There is no bulk clear; delete each slot GET_SCHEDULE_LIST reports. |
| [`GET_SCHEDULE`](Protocol-Schedules#get_schedule) | One stored schedule: which days it covers, the window within those days, and which sensors it governs. |
| [`GET_SCHEDULE_LIST`](Protocol-Schedules#get_schedule_list) | Which schedule slots are populated. Returns slot numbers, not the schedules - read each one with GET_SCHEDULE. |
| [`SET_SCHEDULE`](Protocol-Schedules#set_schedule) | Create or replace one schedule slot. The slot number goes beside the schedule object, not only inside it. |

## [Notifications](Protocol-Notifications)

Which events the door announces.

| Command | What it does |
| --- | --- |
| [`GET_NOTIFICATIONS`](Protocol-Notifications#get_notifications) | Which of the five notification switches are on. The notifications themselves are delivered by the vendor's service, not on this connection. |
| [`SET_NOTIFICATIONS`](Protocol-Notifications#set_notifications) | Turn notification switches on or off. The flags must be JSON booleans: a nested object of strings is answered with success and silently discarded, so read the values back. |
