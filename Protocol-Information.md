# Information

Reading the door's state, hardware and statistics.

Generated from `schemas/asyncapi.json`. See **[Protocol-Reference](Protocol-Reference)** for
every command, and **[Protocol](Protocol)** for what a real door does
with them.

---

### GET_DOOR_BATTERY

Charge, whether a battery is fitted, and whether mains is connected. Reports 0% when no battery is present rather than omitting the field.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_DOOR_BATTERY"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_DOOR_BATTERY",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_DOOR_BATTERY"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `batteryPercent` | integer (percent) 0–100 | — | Battery charge. Reported as 0 when no battery is fitted. In percent. |
| `batteryPresent` | `"true"` \| `"false"` | — | Whether a battery is fitted - a string, while `batteryPercent` beside it is an int. |
| `acPresent` | `"true"` \| `"false"` | — | Whether mains power is connected. A string, as `batteryPresent` is. |

```json
{
  "CMD": "GET_DOOR_BATTERY",
  "success": "true",
  "dir": "d2p",
  "msgID": "15",
  "batteryPercent": 100,
  "batteryPresent": "true",
  "acPresent": "true"
}
```

---

### GET_DOOR_OPEN_STATS

Lifetime counters: completed cycles, and times the flap reversed on an obstruction.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_DOOR_OPEN_STATS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_DOOR_OPEN_STATS",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_DOOR_OPEN_STATS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `totalOpenCycles` | integer (cycles) 0–2147483647 | — | Completed open/close cycles since the counter was last cleared. |
| `totalAutoRetracts` | integer (retractions) 0–2147483647 | — | Times the door reversed on meeting an obstruction. In retractions. |

```json
{
  "CMD": "GET_DOOR_OPEN_STATS",
  "success": "true",
  "dir": "d2p",
  "msgID": "16",
  "totalOpenCycles": 0,
  "totalAutoRetracts": 0
}
```

---

### GET_DOOR_STATUS

Where the flap is in its travel. The same value arrives unprompted whenever it changes, so a client that only polls this is doing work the door already does for it.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_DOOR_STATUS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_DOOR_STATUS",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_DOOR_STATUS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `door_status` | `"DOOR_CLOSED"` \| `"DOOR_CLOSING"` \| `"DOOR_CLOSING_MID_OPEN"` \| `"DOOR_CLOSING_TOP_OPEN"` \| `"DOOR_HOLDING"` \| `"DOOR_IDLE"` \| `"DOOR_KEEPUP"` \| `"DOOR_POWEROFF"` \| `"DOOR_RISING"` \| `"DOOR_SLOWING"` | — | How far through its travel the flap is. Arrives both as a reply and **unsolicited**, with no `msgID`; route both to one handler. |

```json
{
  "CMD": "GET_DOOR_STATUS",
  "success": "true",
  "dir": "d2p",
  "msgID": "17",
  "door_status": "DOOR_CLOSED"
}
```

---

### GET_HOLD_TIME

How long the door stays open before closing itself, in centiseconds.

Tags: `read`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_HOLD_TIME"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_HOLD_TIME",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_HOLD_TIME"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `holdTime` | integer (centiseconds) 0–90000 | — | How long the door stays open, in **centiseconds** - 1500 is 15 seconds. `GET_SETTINGS` reports the same value under `holdOpenTime`. |

```json
{
  "CMD": "GET_HOLD_TIME",
  "success": "true",
  "dir": "d2p",
  "msgID": "18",
  "holdTime": 200
}
```

---

### GET_HW_INFO

Firmware and hardware versions, delivered as five separate integers rather than a version string.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_HW_INFO"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_HW_INFO",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_HW_INFO"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `fwInfo` | object | — | Firmware and hardware versions, as five separate integers (`fw_maj`, `fw_min`, `fw_pat`, `ver`, `rev`). |
| `fwInfo.fw_maj` | integer | — | Firmware major version. |
| `fwInfo.fw_min` | integer | — | Firmware minor version. |
| `fwInfo.fw_pat` | integer | — | Firmware patch version. |
| `fwInfo.ver` | integer | — | Hardware version. |
| `fwInfo.rev` | integer | — | Hardware revision. |

```json
{
  "CMD": "GET_HW_INFO",
  "success": "true",
  "dir": "d2p",
  "msgID": "19",
  "fwInfo": {
    "fw_maj": 1,
    "fw_min": 2,
    "fw_pat": 3,
    "ver": 1,
    "rev": 1
  }
}
```

---

### GET_POWER

Whether the unit is powered - in practice whether the motor is live. With it off the door refuses to move. Answers `power_state` as the string `"true"`/`"false"`, where `GET_SENSORS` answers with ints.

Tags: `read`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_POWER"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_POWER",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_POWER"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `power_state` | `0` \| `1` | — | Main power. Same int/string split as `inside`. |

```json
{
  "CMD": "GET_POWER",
  "success": "true",
  "dir": "d2p",
  "msgID": "21",
  "power_state": "true"
}
```

---

### GET_SENSORS

Whether each proximity sensor is switched on. This reports the *enables*, not whether a pet is standing at one.

Tags: `read`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_SENSORS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_SENSORS",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_SENSORS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `inside` | `0` \| `1` | — | Inside sensor enable, as an int at the top level of a reply. Inside a `settings` object the same value is the string `"true"`. |
| `outside` | `0` \| `1` | — | Outside sensor enable. Same int/string split as `inside`. |

```json
{
  "CMD": "GET_SENSORS",
  "success": "true",
  "dir": "d2p",
  "msgID": "24",
  "inside": 1,
  "outside": 1
}
```

---

### GET_SENSOR_TRIGGER_VOLTAGE

The threshold used to keep noticing a collar once the door is awake.

Tags: `read`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_SENSOR_TRIGGER_VOLTAGE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_SENSOR_TRIGGER_VOLTAGE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_SENSOR_TRIGGER_VOLTAGE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `sensorTriggerVoltage` | integer (millivolts) | — | The stored collar threshold, in millivolts. This is the **getter's** name; the setter takes `voltage`. |

```json
{
  "CMD": "GET_SENSOR_TRIGGER_VOLTAGE",
  "success": "true",
  "dir": "d2p",
  "msgID": "25",
  "sensorTriggerVoltage": 2000
}
```

---

### GET_SETTINGS

Every configurable value in one call - power, both sensors, schedules on/off, the safety lock, command lockout, auto-retract, timezone, hold time and both trigger voltages. Cheaper than the individual getters and the only way to read several of them, since their dedicated GET_ commands do not exist.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_SETTINGS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_SETTINGS",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_SETTINGS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `settings` | object | — | The whole settings object. Note the spellings differ from the top level: the flags here are `"true"`/`"false"` **strings** where a top-level reply uses the ints `1`/`0`, and `holdOpenTime` is this object's name for `holdTime`. |
| `settings.power_state` | `"true"` \| `"false"` | — | Whether the door has power to its motor. Off means every open command is refused and the flap is down. |
| `settings.inside` | `"true"` \| `"false"` | — | Whether the indoor sensor may open the door. |
| `settings.outside` | `"true"` \| `"false"` | — | Whether the outdoor sensor may open the door. |
| `settings.timersEnabled` | `"true"` \| `"false"` | — | Whether the schedules are in force. The door's name for this is `timersEnabled`. |
| `settings.outsideSensorSafetyLock` | `"true"` \| `"false"` | — | Whether the outdoor sensor is ignored while the door is closed, so a pet outside cannot let itself in. |
| `settings.allowCmdLockout` | `"true"` \| `"false"` | — | Whether the door refuses remote open commands. The name reads backwards: `true` means commands ARE locked out. |
| `settings.doorOptions` | integer | — | A **bitfield**, not a flag. Bit 1 (`2`) is auto-retract on obstruction; the other bits are unidentified. Test the bit - never read this by truthiness. |
| `settings.tz` | string | — | A POSIX TZ string: a standard-time abbreviation and offset, optionally followed by a daylight abbreviation and the rule for when it applies. |
| `settings.holdOpenTime` | integer (centiseconds) 0–90000 | — | This object's name for `holdTime`: how long the door stays open, in **centiseconds**. |
| `settings.sensorTriggerVoltage` | integer (millivolts) 0–2147483647 | — | Collar detection threshold while the door is awake. In millivolts. |
| `settings.sleepSensorTriggerVoltage` | integer (millivolts) 0–2147483647 | — | Collar detection threshold while the door is asleep. In millivolts. |

```json
{
  "CMD": "GET_SETTINGS",
  "success": "true",
  "dir": "d2p",
  "msgID": "26",
  "settings": {
    "power_state": "true",
    "inside": "true",
    "outside": "true",
    "timersEnabled": "true",
    "outsideSensorSafetyLock": "false",
    "allowCmdLockout": "false",
    "doorOptions": 2,
    "tz": "EST5EDT,M3.2.0,M11.1.0",
    "holdOpenTime": 200,
    "sensorTriggerVoltage": 2000,
    "sleepSensorTriggerVoltage": 2000
  }
}
```

---

### GET_SLEEP_SENSOR_TRIGGER_VOLTAGE

The threshold used to notice a collar while the door is closed, as distinct from the one used once it is awake.

Tags: `read`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_SLEEP_SENSOR_TRIGGER_VOLTAGE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_SLEEP_SENSOR_TRIGGER_VOLTAGE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_SLEEP_SENSOR_TRIGGER_VOLTAGE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `sleepSensorTriggerVoltage` | integer (millivolts) | — | Sleep-mode collar threshold, in millivolts. Same getter/setter name split: the setter takes `voltage`. |

```json
{
  "CMD": "GET_SLEEP_SENSOR_TRIGGER_VOLTAGE",
  "success": "true",
  "dir": "d2p",
  "msgID": "27",
  "sleepSensorTriggerVoltage": 2000
}
```

---

### GET_TIME

The door's own clock. Read-only, and the only way to confirm a schedule will fire when you expect it to.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_TIME"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_TIME",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_TIME"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `time` | string | — | The door's clock as a C `asctime` string, in its own timezone and with no offset. **Read-only** - there is no way to set it. |

```json
{
  "CMD": "GET_TIME",
  "success": "true",
  "dir": "d2p",
  "msgID": "28",
  "time": "Mon Aug 31 10:54:28 2026"
}
```

---

### GET_TIMERS_ENABLED

Whether **scheduling** is in force - the read side of `ENABLE_TIMERS`/`DISABLE_TIMERS`. This is a different thing from the sensor enables `GET_SENSORS` reports and from the unit power in `GET_POWER`. Answers `timersEnabled` as the string `"true"`/`"false"`.

Tags: `read`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_TIMERS_ENABLED"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_TIMERS_ENABLED",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_TIMERS_ENABLED"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `timersEnabled` | `0` \| `1` | — | Whether schedules are applied - the vendor app calls this *timers*. Same int/string split as `inside`. |

```json
{
  "CMD": "GET_TIMERS_ENABLED",
  "success": "true",
  "dir": "d2p",
  "msgID": "29",
  "timersEnabled": "true"
}
```

---

### GET_TIMEZONE

The zone the door evaluates schedules against. A door in the wrong zone opens on the wrong schedule with nothing else to show for it.

Tags: `read`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_TIMEZONE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_TIMEZONE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_TIMEZONE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `tz` | string | — | A POSIX TZ string: a standard-time abbreviation and offset, optionally followed by a daylight abbreviation and the rule for when it applies. |

```json
{
  "CMD": "GET_TIMEZONE",
  "success": "true",
  "dir": "d2p",
  "msgID": "30",
  "tz": "EST5EDT,M3.2.0,M11.1.0"
}
```

---

### HAS_REMOTE_ID

Whether a remote control is paired. Answers under `has_id`, not the camelCase spelling the rest of the protocol would suggest.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"HAS_REMOTE_ID"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "HAS_REMOTE_ID",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"HAS_REMOTE_ID"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `has_id` | `"true"` \| `"false"` | — | Whether a remote ID is paired. The field is spelled `has_id`. |

```json
{
  "CMD": "HAS_REMOTE_ID",
  "success": "true",
  "dir": "d2p",
  "msgID": "31",
  "has_id": "true"
}
```

---

### HAS_REMOTE_KEY

Whether a remote key is paired. Answers under `has_key`.

Tags: `read`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"HAS_REMOTE_KEY"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "HAS_REMOTE_KEY",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"HAS_REMOTE_KEY"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `has_key` | `"true"` \| `"false"` | — | Whether a remote key is paired. The field is `has_key`. |

```json
{
  "CMD": "HAS_REMOTE_KEY",
  "success": "true",
  "dir": "d2p",
  "msgID": "32",
  "has_key": "true"
}
```
