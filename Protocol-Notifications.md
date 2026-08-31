# Notifications

Which events the door announces.

Generated from `schemas/asyncapi.json`. See **[Protocol-Reference](Protocol-Reference)** for
every command, and **[Protocol](Protocol)** for what a real door does
with them.

---

### GET_NOTIFICATIONS

Which of the five notification switches are on. The notifications themselves are delivered by the vendor's service, not on this connection.

Tags: `read`, `notification`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"GET_NOTIFICATIONS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "config": "GET_NOTIFICATIONS",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"GET_NOTIFICATIONS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `notifications` | object | — | The five notification switches. On the way **in** they must be JSON booleans; a nested object of strings is accepted and silently ignored. On the way **out** they are `"true"`/`"false"` strings. |
| `notifications.sensorOnIndoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet arriving at the indoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOffIndoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet leaving the indoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOnOutdoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet arriving at the outdoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOffOutdoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet leaving the outdoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.lowBatteryNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces the battery running low. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |

```json
{
  "CMD": "GET_NOTIFICATIONS",
  "success": "true",
  "dir": "d2p",
  "msgID": "20",
  "notifications": {
    "sensorOffIndoorNotificationsEnabled": "false",
    "sensorOnIndoorNotificationsEnabled": "false",
    "lowBatteryNotificationsEnabled": "true",
    "sensorOffOutdoorNotificationsEnabled": "false",
    "sensorOnOutdoorNotificationsEnabled": "false"
  }
}
```

---

### SET_NOTIFICATIONS

Turn notification switches on or off. The flags must be JSON booleans: a nested object of strings is answered with success and silently discarded, so read the values back.

Tags: `write`, `notification`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | `"SET_NOTIFICATIONS"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |
| `notifications` | object | yes | The five notification switches. On the way **in** they must be JSON booleans; a nested object of strings is accepted and silently ignored. On the way **out** they are `"true"`/`"false"` strings. |
| `notifications.sensorOnIndoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet arriving at the indoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOffIndoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet leaving the indoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOnOutdoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet arriving at the outdoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOffOutdoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet leaving the outdoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.lowBatteryNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces the battery running low. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |

```json
{
  "config": "SET_NOTIFICATIONS",
  "msgId": "1",
  "dir": "p2d",
  "notifications": {
    "sensorOnIndoorNotificationsEnabled": true
  }
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"SET_NOTIFICATIONS"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `notifications` | object | — | The five notification switches. On the way **in** they must be JSON booleans; a nested object of strings is accepted and silently ignored. On the way **out** they are `"true"`/`"false"` strings. |
| `notifications.sensorOnIndoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet arriving at the indoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOffIndoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet leaving the indoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOnOutdoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet arriving at the outdoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.sensorOffOutdoorNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces a pet leaving the outdoor sensor. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |
| `notifications.lowBatteryNotificationsEnabled` | `"true"` \| `"false"` | — | Whether the door announces the battery running low. Reported as a string; `SET_NOTIFICATIONS` demands a JSON boolean on the way in. |

```json
{
  "CMD": "SET_NOTIFICATIONS",
  "notifications": {
    "sensorOffIndoorNotificationsEnabled": "false",
    "sensorOnIndoorNotificationsEnabled": "true",
    "lowBatteryNotificationsEnabled": "true",
    "sensorOffOutdoorNotificationsEnabled": "false",
    "sensorOnOutdoorNotificationsEnabled": "false"
  },
  "success": "true",
  "dir": "d2p"
}
```
