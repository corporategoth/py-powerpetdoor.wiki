# Settings

The switches and values that configure the door.

Generated from `schemas/asyncapi.json`. See **[Protocol-Reference](Protocol-Reference)** for
every command, and **[Protocol](Protocol)** for what a real door does
with them.

---

### DISABLE_AUTORETRACT

Let the flap close against an obstruction. Answers with the whole settings object.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"DISABLE_AUTORETRACT"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "DISABLE_AUTORETRACT",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DISABLE_AUTORETRACT"` | yes | The command being answered. |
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
  "CMD": "DISABLE_AUTORETRACT",
  "success": "true",
  "dir": "d2p",
  "msgID": "3",
  "settings": {
    "power_state": "true",
    "inside": "true",
    "outside": "true",
    "timersEnabled": "true",
    "outsideSensorSafetyLock": "false",
    "allowCmdLockout": "false",
    "doorOptions": 0,
    "tz": "EST5EDT,M3.2.0,M11.1.0",
    "holdOpenTime": 200,
    "sensorTriggerVoltage": 2000,
    "sleepSensorTriggerVoltage": 2000
  }
}
```

---

### DISABLE_CMD_LOCKOUT

Let a pet lingering in the doorway hold the door open past its timer.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"DISABLE_CMD_LOCKOUT"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "DISABLE_CMD_LOCKOUT",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DISABLE_CMD_LOCKOUT"` | yes | The command being answered. |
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
  "CMD": "DISABLE_CMD_LOCKOUT",
  "success": "true",
  "dir": "d2p",
  "msgID": "4",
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

### DISABLE_INSIDE

Stop the indoor sensor opening the door. A pet already waiting there stays shut in until it is switched back on.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"DISABLE_INSIDE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "DISABLE_INSIDE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DISABLE_INSIDE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `inside` | `0` \| `1` | — | Inside sensor enable, as an int at the top level of a reply. Inside a `settings` object the same value is the string `"true"`. |

```json
{
  "CMD": "DISABLE_INSIDE",
  "success": "true",
  "dir": "d2p",
  "msgID": "5",
  "inside": 0
}
```

---

### DISABLE_OUTSIDE

Stop the outdoor sensor opening the door, shutting a pet out until it is switched back on.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"DISABLE_OUTSIDE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "DISABLE_OUTSIDE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DISABLE_OUTSIDE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `outside` | `0` \| `1` | — | Outside sensor enable. Same int/string split as `inside`. |

```json
{
  "CMD": "DISABLE_OUTSIDE",
  "success": "true",
  "dir": "d2p",
  "msgID": "6",
  "outside": 0
}
```

---

### DISABLE_OUTSIDE_SENSOR_SAFETY_LOCK

Let the schedule govern the outdoor sensor again, so a pet outside its window is not let in.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"DISABLE_OUTSIDE_SENSOR_SAFETY_LOCK"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "DISABLE_OUTSIDE_SENSOR_SAFETY_LOCK",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DISABLE_OUTSIDE_SENSOR_SAFETY_LOCK"` | yes | The command being answered. |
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
  "CMD": "DISABLE_OUTSIDE_SENSOR_SAFETY_LOCK",
  "success": "true",
  "dir": "d2p",
  "msgID": "7",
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

### DISABLE_TIMERS

Ignore the stored schedules entirely; the sensors then work at any hour of any day.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"DISABLE_TIMERS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "DISABLE_TIMERS",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DISABLE_TIMERS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `timersEnabled` | `0` \| `1` | — | Whether schedules are applied - the vendor app calls this *timers*. Same int/string split as `inside`. |

```json
{
  "CMD": "DISABLE_TIMERS",
  "success": "true",
  "dir": "d2p",
  "msgID": "8",
  "timersEnabled": "false"
}
```

---

### ENABLE_AUTORETRACT

Reopen the flap if it meets something on the way down. Answers with the whole settings object rather than the one field.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"ENABLE_AUTORETRACT"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "ENABLE_AUTORETRACT",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"ENABLE_AUTORETRACT"` | yes | The command being answered. |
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
  "CMD": "ENABLE_AUTORETRACT",
  "success": "true",
  "dir": "d2p",
  "msgID": "9",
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

### ENABLE_CMD_LOCKOUT

Stop the door holding itself open for a pet lingering nearby; it closes on its timer regardless. The vendor app spells this as turning *allow pet to keep door open* off.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"ENABLE_CMD_LOCKOUT"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "ENABLE_CMD_LOCKOUT",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"ENABLE_CMD_LOCKOUT"` | yes | The command being answered. |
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
  "CMD": "ENABLE_CMD_LOCKOUT",
  "success": "true",
  "dir": "d2p",
  "msgID": "10",
  "settings": {
    "power_state": "true",
    "inside": "true",
    "outside": "true",
    "timersEnabled": "true",
    "outsideSensorSafetyLock": "false",
    "allowCmdLockout": "true",
    "doorOptions": 2,
    "tz": "EST5EDT,M3.2.0,M11.1.0",
    "holdOpenTime": 200,
    "sensorTriggerVoltage": 2000,
    "sleepSensorTriggerVoltage": 2000
  }
}
```

---

### ENABLE_INSIDE

Let the indoor sensor open the door for a pet wanting out. A pet already waiting there is admitted as soon as this takes effect.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"ENABLE_INSIDE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "ENABLE_INSIDE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"ENABLE_INSIDE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `inside` | `0` \| `1` | — | Inside sensor enable, as an int at the top level of a reply. Inside a `settings` object the same value is the string `"true"`. |

```json
{
  "CMD": "ENABLE_INSIDE",
  "success": "true",
  "dir": "d2p",
  "msgID": "11",
  "inside": 1
}
```

---

### ENABLE_OUTSIDE

Let the outdoor sensor open the door for a pet wanting in, subject to the schedule unless the safety lock overrides it.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"ENABLE_OUTSIDE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "ENABLE_OUTSIDE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"ENABLE_OUTSIDE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `outside` | `0` \| `1` | — | Outside sensor enable. Same int/string split as `inside`. |

```json
{
  "CMD": "ENABLE_OUTSIDE",
  "success": "true",
  "dir": "d2p",
  "msgID": "12",
  "outside": 1
}
```

---

### ENABLE_OUTSIDE_SENSOR_SAFETY_LOCK

Always allow a pet in, whatever the schedule says. The vendor app calls this *always allow pet entry inside override timers*. Despite the wire name it grants entry rather than denying it.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"ENABLE_OUTSIDE_SENSOR_SAFETY_LOCK"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "ENABLE_OUTSIDE_SENSOR_SAFETY_LOCK",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"ENABLE_OUTSIDE_SENSOR_SAFETY_LOCK"` | yes | The command being answered. |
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
  "CMD": "ENABLE_OUTSIDE_SENSOR_SAFETY_LOCK",
  "success": "true",
  "dir": "d2p",
  "msgID": "13",
  "settings": {
    "power_state": "true",
    "inside": "true",
    "outside": "true",
    "timersEnabled": "true",
    "outsideSensorSafetyLock": "true",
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

### ENABLE_TIMERS

Apply the stored schedules. The vendor app calls this *timers*. With it off the sensors work around the clock.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"ENABLE_TIMERS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "ENABLE_TIMERS",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"ENABLE_TIMERS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `timersEnabled` | `0` \| `1` | — | Whether schedules are applied - the vendor app calls this *timers*. Same int/string split as `inside`. |

```json
{
  "CMD": "ENABLE_TIMERS",
  "success": "true",
  "dir": "d2p",
  "msgID": "14",
  "timersEnabled": "true"
}
```

---

### POWER_OFF

Switch the door off. An open flap closes, and the door stops responding to pets until it is switched back on.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"POWER_OFF"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "POWER_OFF",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"POWER_OFF"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `power_state` | `0` \| `1` | — | Main power. Same int/string split as `inside`. |

```json
{
  "CMD": "POWER_OFF",
  "success": "true",
  "dir": "d2p",
  "msgID": "35",
  "power_state": "false"
}
```

---

### POWER_ON

Switch the door on so it responds to its sensors and schedules again. The flap is not moved by this.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"POWER_ON"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "POWER_ON",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"POWER_ON"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `power_state` | `0` \| `1` | — | Main power. Same int/string split as `inside`. |

```json
{
  "CMD": "POWER_ON",
  "success": "true",
  "dir": "d2p",
  "msgID": "36",
  "power_state": "true"
}
```

---

### SET_HOLD_TIME

Set how long the door stays open before closing itself. Sent in centiseconds; GET_SETTINGS reports the same value as `holdOpenTime`.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"SET_HOLD_TIME"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `holdTime` | integer (centiseconds) 0–90000 | yes | How long the door stays open, in **centiseconds** - 1500 is 15 seconds. `GET_SETTINGS` reports the same value under `holdOpenTime`. |

```json
{
  "config": "SET_HOLD_TIME",
  "msgId": "1",
  "dir": "p2d",
  "holdTime": 1500
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"SET_HOLD_TIME"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `holdTime` | integer (centiseconds) 0–90000 | — | How long the door stays open, in **centiseconds** - 1500 is 15 seconds. `GET_SETTINGS` reports the same value under `holdOpenTime`. |

```json
{
  "CMD": "SET_HOLD_TIME",
  "success": "true",
  "dir": "d2p",
  "msgID": "37",
  "holdTime": 1500
}
```

---

### SET_SENSOR_TRIGGER_VOLTAGE

Set how strong a collar signal must be to count as a pet. Raising it makes the door less eager; lowering it catches a weak collar.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"SET_SENSOR_TRIGGER_VOLTAGE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `voltage` | integer (millivolts) 0–2147483647 | yes | Collar detection threshold; a typical unit ships at 2000. Stored as a signed 32-bit value, so larger numbers saturate at the maximum. A value of 0 is answered with success and leaves the stored value unchanged, so read it back to confirm. The reply reports it as `sensorTriggerVoltage`. In millivolts. |

```json
{
  "config": "SET_SENSOR_TRIGGER_VOLTAGE",
  "msgId": "1",
  "dir": "p2d",
  "voltage": 1500
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"SET_SENSOR_TRIGGER_VOLTAGE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `sensorTriggerVoltage` | integer (millivolts) | — | The stored collar threshold, in millivolts. This is the **getter's** name; the setter takes `voltage`. |

```json
{
  "CMD": "SET_SENSOR_TRIGGER_VOLTAGE",
  "success": "true",
  "dir": "d2p",
  "msgID": "40",
  "sensorTriggerVoltage": 1500
}
```

---

### SET_SLEEP_SENSOR_TRIGGER_VOLTAGE

Set how strong a collar signal must be to wake a closed door. Takes `voltage`, while its getter answers `sleepSensorTriggerVoltage`.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"SET_SLEEP_SENSOR_TRIGGER_VOLTAGE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `voltage` | integer (millivolts) 0–2147483647 | yes | Collar detection threshold; a typical unit ships at 2000. Stored as a signed 32-bit value, so larger numbers saturate at the maximum. A value of 0 is answered with success and leaves the stored value unchanged, so read it back to confirm. The reply reports it as `sensorTriggerVoltage`. In millivolts. |

```json
{
  "config": "SET_SLEEP_SENSOR_TRIGGER_VOLTAGE",
  "msgId": "1",
  "dir": "p2d",
  "voltage": 1500
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"SET_SLEEP_SENSOR_TRIGGER_VOLTAGE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `sleepSensorTriggerVoltage` | integer (millivolts) | — | Sleep-mode collar threshold, in millivolts. Same getter/setter name split: the setter takes `voltage`. |

```json
{
  "CMD": "SET_SLEEP_SENSOR_TRIGGER_VOLTAGE",
  "success": "true",
  "dir": "d2p",
  "msgID": "41",
  "sleepSensorTriggerVoltage": 1500
}
```

---

### SET_TIMEZONE

Set the zone schedules are evaluated against. Takes a POSIX rule, which is also what every reader answers with.

Tags: `write`, `also-in-GET_SETTINGS`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"SET_TIMEZONE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `tz` | string | yes | A POSIX TZ string: a standard-time abbreviation and offset, optionally followed by a daylight abbreviation and the rule for when it applies. |

```json
{
  "config": "SET_TIMEZONE",
  "msgId": "1",
  "dir": "p2d",
  "tz": "GMT0BST,M3.5.0/1,M10.5.0"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"SET_TIMEZONE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `tz` | string | — | A POSIX TZ string: a standard-time abbreviation and offset, optionally followed by a daylight abbreviation and the rule for when it applies. |

```json
{
  "CMD": "SET_TIMEZONE",
  "success": "true",
  "dir": "d2p",
  "msgID": "42",
  "tz": "GMT0BST,M3.5.0/1,M10.5.0"
}
```
