# Power Pet Door

A Python library for High Tech Pet's WiFi-enabled Power Pet Door,
and a full simulator of one.

> **This wiki is generated.** It is rendered from the documentation in
> the repository on every release and pushed from Gitea. Edits made
> here are overwritten - change `docs/` in the repository instead.

## Pages

- **[Operation](Operation)** — What the door actually does, and why
- **[Protocol](Protocol)** — The wire protocol
- **[Door-Interface](Door-Interface)** — PowerPetDoor: the high-level interface
- **[Client-Interface](Client-Interface)** — PowerPetDoorClient: the protocol client
- **[Simulator](Simulator)** — The door simulator and its CLI
- **[Scripting](Scripting)** — The simulator's YAML scripting language
- **[Development](Development)** — How the codebase fits together
- **[Translations](Translations)** — The i18n catalogue
- **[Changelog](Changelog)** — Release history
- **[Protocol-Reference](Protocol-Reference)** — Every command, with its fields and a worked example
- **[Protocol-Door-Motion](Protocol-Door-Motion)** — Moving the flap, and the status the door pushes while it moves
- **[Protocol-Settings](Protocol-Settings)** — The switches and values that configure the door
- **[Protocol-Information](Protocol-Information)** — Reading the door's state, hardware and statistics
- **[Protocol-Schedules](Protocol-Schedules)** — Reading and writing the schedule slots
- **[Protocol-Notifications](Protocol-Notifications)** — Which events the door announces
- **[API-PowerPetDoor](API-PowerPetDoor)** — Generated API reference for PowerPetDoor
- **[API-PowerPetDoorClient](API-PowerPetDoorClient)** — Generated API reference for PowerPetDoorClient

## Machine-readable specifications

Published alongside the source, generated from the same tables the
runtime reads:

- `schemas/script.schema.json` — JSON Schema for the scripting language
- `schemas/state.schema.json` — JSON Schema for state documents
- `schemas/asyncapi.json` — AsyncAPI 3.0 for the wire protocol,
  rendered as **[Protocol-Reference](Protocol-Reference)**
