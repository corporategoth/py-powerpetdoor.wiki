# Schedules

Reading and writing the schedule slots.

Generated from `schemas/asyncapi.json`. See **[Protocol-Reference](Protocol-Reference)** for
every command, and **[Protocol](Protocol)** for what a real door does
with them.

---

### DELETE_SCHEDULE

Empty one schedule slot. There is no bulk clear; delete each slot GET_SCHEDULE_LIST reports.

Tags: `write`, `schedule`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"DELETE_SCHEDULE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `index` | integer 0–255 | yes | Schedule slot. `SET_SCHEDULE` needs it as a **sibling** of `schedule`, even though the schedule object carries one too. |

```json
{
  "config": "DELETE_SCHEDULE",
  "msgId": "1",
  "dir": "p2d",
  "index": 0
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DELETE_SCHEDULE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `index` | integer 0–255 | — | Schedule slot. `SET_SCHEDULE` needs it as a **sibling** of `schedule`, even though the schedule object carries one too. |

```json
{
  "CMD": "DELETE_SCHEDULE",
  "success": "true",
  "dir": "d2p",
  "msgID": "2",
  "index": 0
}
```

---

### GET_SCHEDULE

One stored schedule: which days it covers, the window within those days, and which sensors it governs.

Tags: `read`, `schedule`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_SCHEDULE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `index` | integer 0–255 | yes | Schedule slot. `SET_SCHEDULE` needs it as a **sibling** of `schedule`, even though the schedule object carries one too. |

```json
{
  "config": "GET_SCHEDULE",
  "msgId": "1",
  "dir": "p2d",
  "index": 0
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_SCHEDULE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `schedule` | object | — | One schedule. Times are `{"hour": h, "min": m}`; a window ending at its start is empty, not all-day. |
| `schedule.index` | integer 0–255 | — | Which slot this schedule occupies. `SET_SCHEDULE` needs it here **and** as a sibling of `schedule`. |
| `schedule.enabled` | `0` \| `1` | — | Whether this slot is in force. An int here, not a string. |
| `schedule.daysOfWeek` | array of integer, exactly 7 | — | Seven flags, **Sunday first**, `1` for a day the schedule applies. A legacy integer bitmask with bit 0 = Sunday is also accepted on input. |
| `schedule.inside` | `0` \| `1` | — | Whether this schedule governs the **indoor** sensor. Note this is not the `settings` flag of the same name. |
| `schedule.outside` | `0` \| `1` | — | Whether this schedule governs the **outdoor** sensor. Note this is not the `settings` flag of the same name. |
| `schedule.in_start_time` | object | — | When the indoor sensor's window opens. A window whose end equals its start is **empty**, not all-day. |
| `schedule.in_start_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.in_start_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.in_end_time` | object | — | When the indoor sensor's window closes. A window whose end equals its start is **empty**, not all-day. |
| `schedule.in_end_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.in_end_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.out_start_time` | object | — | When the outdoor sensor's window opens. A window whose end equals its start is **empty**, not all-day. |
| `schedule.out_start_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.out_start_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.out_end_time` | object | — | When the outdoor sensor's window closes. A window whose end equals its start is **empty**, not all-day. |
| `schedule.out_end_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.out_end_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |

```json
{
  "CMD": "GET_SCHEDULE",
  "success": "true",
  "dir": "d2p",
  "msgID": "22",
  "schedule": {
    "index": 0,
    "enabled": 1,
    "daysOfWeek": [
      0,
      1,
      1,
      1,
      1,
      1,
      0
    ],
    "inside": 1,
    "outside": 0,
    "in_start_time": {
      "hour": 8,
      "min": 30
    },
    "in_end_time": {
      "hour": 18,
      "min": 45
    },
    "out_start_time": {
      "hour": 0,
      "min": 0
    },
    "out_end_time": {
      "hour": 0,
      "min": 0
    }
  }
}
```

---

### GET_SCHEDULE_LIST

Which schedule slots are populated. Returns slot numbers, not the schedules - read each one with GET_SCHEDULE.

Tags: `read`, `schedule`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_SCHEDULE_LIST"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_SCHEDULE_LIST",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_SCHEDULE_LIST"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `schedules` | array of integer | — | In a `GET_SCHEDULE_LIST` reply, the **slot numbers** that are populated - not the schedules. Read each with `GET_SCHEDULE`. |
| `schedules[]` | integer 0–255 | — | A populated schedule slot. |

```json
{
  "CMD": "GET_SCHEDULE_LIST",
  "success": "true",
  "dir": "d2p",
  "msgID": "23",
  "schedules": [
    0
  ]
}
```

---

### SET_SCHEDULE

Create or replace one schedule slot. The slot number goes beside the schedule object, not only inside it.

Tags: `write`, `schedule`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"SET_SCHEDULE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `index` | integer 0–255 | yes | Schedule slot. `SET_SCHEDULE` needs it as a **sibling** of `schedule`, even though the schedule object carries one too. |
| `schedule` | object | yes | One schedule. Times are `{"hour": h, "min": m}`; a window ending at its start is empty, not all-day. |
| `schedule.index` | integer 0–255 | — | Which slot this schedule occupies. `SET_SCHEDULE` needs it here **and** as a sibling of `schedule`. |
| `schedule.enabled` | `0` \| `1` | — | Whether this slot is in force. An int here, not a string. |
| `schedule.daysOfWeek` | array of integer, exactly 7 | — | Seven flags, **Sunday first**, `1` for a day the schedule applies. A legacy integer bitmask with bit 0 = Sunday is also accepted on input. |
| `schedule.inside` | `0` \| `1` | — | Whether this schedule governs the **indoor** sensor. Note this is not the `settings` flag of the same name. |
| `schedule.outside` | `0` \| `1` | — | Whether this schedule governs the **outdoor** sensor. Note this is not the `settings` flag of the same name. |
| `schedule.in_start_time` | object | — | When the indoor sensor's window opens. A window whose end equals its start is **empty**, not all-day. |
| `schedule.in_start_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.in_start_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.in_end_time` | object | — | When the indoor sensor's window closes. A window whose end equals its start is **empty**, not all-day. |
| `schedule.in_end_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.in_end_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.out_start_time` | object | — | When the outdoor sensor's window opens. A window whose end equals its start is **empty**, not all-day. |
| `schedule.out_start_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.out_start_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.out_end_time` | object | — | When the outdoor sensor's window closes. A window whose end equals its start is **empty**, not all-day. |
| `schedule.out_end_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.out_end_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |

```json
{
  "config": "SET_SCHEDULE",
  "msgId": "1",
  "dir": "p2d",
  "index": 0,
  "schedule": {
    "index": 0,
    "enabled": 1,
    "daysOfWeek": [
      1,
      1,
      1,
      1,
      1,
      1,
      1
    ],
    "inside": 1,
    "outside": 0,
    "in_start_time": {
      "hour": 6,
      "min": 0
    },
    "in_end_time": {
      "hour": 22,
      "min": 0
    },
    "out_start_time": {
      "hour": 0,
      "min": 0
    },
    "out_end_time": {
      "hour": 0,
      "min": 0
    }
  }
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"SET_SCHEDULE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `schedule` | object | — | One schedule. Times are `{"hour": h, "min": m}`; a window ending at its start is empty, not all-day. |
| `schedule.index` | integer 0–255 | — | Which slot this schedule occupies. `SET_SCHEDULE` needs it here **and** as a sibling of `schedule`. |
| `schedule.enabled` | `0` \| `1` | — | Whether this slot is in force. An int here, not a string. |
| `schedule.daysOfWeek` | array of integer, exactly 7 | — | Seven flags, **Sunday first**, `1` for a day the schedule applies. A legacy integer bitmask with bit 0 = Sunday is also accepted on input. |
| `schedule.inside` | `0` \| `1` | — | Whether this schedule governs the **indoor** sensor. Note this is not the `settings` flag of the same name. |
| `schedule.outside` | `0` \| `1` | — | Whether this schedule governs the **outdoor** sensor. Note this is not the `settings` flag of the same name. |
| `schedule.in_start_time` | object | — | When the indoor sensor's window opens. A window whose end equals its start is **empty**, not all-day. |
| `schedule.in_start_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.in_start_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.in_end_time` | object | — | When the indoor sensor's window closes. A window whose end equals its start is **empty**, not all-day. |
| `schedule.in_end_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.in_end_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.out_start_time` | object | — | When the outdoor sensor's window opens. A window whose end equals its start is **empty**, not all-day. |
| `schedule.out_start_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.out_start_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |
| `schedule.out_end_time` | object | — | When the outdoor sensor's window closes. A window whose end equals its start is **empty**, not all-day. |
| `schedule.out_end_time.hour` | integer 0–24 | yes | Hour, 24-hour clock, in the door's own timezone. **24 is legal and means the end of the day** - a window of `20:00-24:00` reports the sensor enabled at 21:07. Hour 24 is only a time when the minute is `0`. |
| `schedule.out_end_time.min` | integer 0–59 | yes | Minute past the hour. Must be `0` when the hour is 24. |

```json
{
  "CMD": "SET_SCHEDULE",
  "success": "true",
  "dir": "d2p",
  "msgID": "39",
  "schedule": {
    "index": 0,
    "enabled": 1,
    "daysOfWeek": [
      1,
      1,
      1,
      1,
      1,
      1,
      1
    ],
    "inside": 1,
    "outside": 0,
    "in_start_time": {
      "hour": 6,
      "min": 0
    },
    "in_end_time": {
      "hour": 22,
      "min": 0
    },
    "out_start_time": {
      "hour": 0,
      "min": 0
    },
    "out_end_time": {
      "hour": 0,
      "min": 0
    }
  }
}
```
