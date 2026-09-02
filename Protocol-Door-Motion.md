# Door motion

Moving the flap, and the status the door pushes while it moves.

Generated from `schemas/asyncapi.json`. See **[Protocol-Reference](Protocol-Reference)** for
every command, and **[Protocol](Protocol)** for what a real door does
with them.

---

### CLOSE

Close the flap. A pet detected on the way down retracts it again when auto-retract is on.

Tags: `write`, `door-motion`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cmd` | `"CLOSE"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "cmd": "CLOSE",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"CLOSE"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `door_status` | `"DOOR_CLOSED"` \| `"DOOR_CLOSING"` \| `"DOOR_CLOSING_MID_OPEN"` \| `"DOOR_CLOSING_TOP_OPEN"` \| `"DOOR_HOLDING"` \| `"DOOR_IDLE"` \| `"DOOR_KEEPUP"` \| `"DOOR_POWEROFF"` \| `"DOOR_RISING"` \| `"DOOR_SLOWING"` | — | How far through its travel the flap is. Arrives both as a reply and **unsolicited**, with no `msgID`; route both to one handler. |

```json
{
  "CMD": "CLOSE",
  "success": "true",
  "dir": "d2p",
  "msgID": "1",
  "door_status": "DOOR_CLOSED"
}
```

---

### OPEN

Open the flap and let it close again on its own timer. The door answers immediately with the state it has entered, not the state it will reach - expect a sequence of unsolicited status pushes as it travels.

Tags: `write`, `door-motion`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cmd` | `"OPEN"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "cmd": "OPEN",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"OPEN"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `door_status` | `"DOOR_CLOSED"` \| `"DOOR_CLOSING"` \| `"DOOR_CLOSING_MID_OPEN"` \| `"DOOR_CLOSING_TOP_OPEN"` \| `"DOOR_HOLDING"` \| `"DOOR_IDLE"` \| `"DOOR_KEEPUP"` \| `"DOOR_POWEROFF"` \| `"DOOR_RISING"` \| `"DOOR_SLOWING"` | — | How far through its travel the flap is. Arrives both as a reply and **unsolicited**, with no `msgID`; route both to one handler. |

```json
{
  "CMD": "DOOR_STATUS",
  "door_status": "DOOR_RISING",
  "success": "true",
  "dir": "d2p"
}
```

---

### OPEN_AND_HOLD

Open the flap and hold it open until something closes it. Unlike OPEN, no timer will bring it down.

Tags: `write`, `door-motion`

**Request**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cmd` | `"OPEN_AND_HOLD"` | yes | Names the command. Door motion uses `cmd`; everything else uses `config`. |
| `msgId` | string | — | Correlation token, echoed back as `msgID` - note the capital D. Any value will do; match the reply back to the request that used it. |
| `dir` | `"p2d"` | — | Phone to door. Optional - the door answers a request without it - but every client observed sends it, and it is the counterpart of the `d2p` on every reply. |

```json
{
  "cmd": "OPEN_AND_HOLD",
  "msgId": "1",
  "dir": "p2d"
}
```

**Reply**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"OPEN_AND_HOLD"` | yes | The command being answered. |
| `success` | `"true"` \| `"false"` | yes | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — | Door to phone; the only direction a reply travels. |
| `msgID` | string | — | The `msgId` from the request, echoed back - note the capital D. Absent on an unsolicited push. |
| `door_status` | `"DOOR_CLOSED"` \| `"DOOR_CLOSING"` \| `"DOOR_CLOSING_MID_OPEN"` \| `"DOOR_CLOSING_TOP_OPEN"` \| `"DOOR_HOLDING"` \| `"DOOR_IDLE"` \| `"DOOR_KEEPUP"` \| `"DOOR_POWEROFF"` \| `"DOOR_RISING"` \| `"DOOR_SLOWING"` | — | How far through its travel the flap is. Arrives both as a reply and **unsolicited**, with no `msgID`; route both to one handler. |

```json
{
  "CMD": "DOOR_STATUS",
  "door_status": "DOOR_RISING",
  "success": "true",
  "dir": "d2p"
}
```

---

### DOOR_STATUS (unsolicited)

The door reports its own movement as it happens, without being asked - so a client that opens the flap sees it travel rather than having to poll. Carries no `msgID`, because it answers nothing. Route it to the same handler as a GET_DOOR_STATUS reply; the payload is identical.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `CMD` | `"DOOR_STATUS"` | — | Always DOOR_STATUS for an unsolicited push. |
| `door_status` | `"DOOR_CLOSED"` \| `"DOOR_CLOSING"` \| `"DOOR_CLOSING_MID_OPEN"` \| `"DOOR_CLOSING_TOP_OPEN"` \| `"DOOR_HOLDING"` \| `"DOOR_IDLE"` \| `"DOOR_KEEPUP"` \| `"DOOR_POWEROFF"` \| `"DOOR_RISING"` \| `"DOOR_SLOWING"` | — | How far through its travel the flap is. |
| `success` | `"true"` \| `"false"` | — | A string, not a boolean. Never read `"true"` as "the value took" - several commands are accepted and ignored. Read it back. |
| `dir` | `"d2p"` | — |  |
