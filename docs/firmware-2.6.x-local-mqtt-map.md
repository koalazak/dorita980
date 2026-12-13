# Local MQTT verb & topic map (extension notes for dorita980)

**Audience.** Maintainers and users of
[dorita980](https://github.com/koalazak/dorita980) / rest980 / local HA
Roomba integrations.

**Scope.** Observations from the author's own Wi‑Fi Roomba on a
**daredevil 2.6.x** production firmware, using only the documented
local MQTT-TLS port (**8883**) with the normal app credentials
(username `<BLID>` + robot password). No root, no cloud IAM, no per-device secrets
are required or disclosed.

**Why this exists.** dorita980 already documents the core local API
(`cmd` + `delta`, clean/dock/pause/…, preference deltas, reported-state fields
such as `cleanMissionStatus`). This note adds **firmware-2.6.x
corrections and extensions** that are easy to miss when reading the
library alone.

---

## Connection model (short)

| Item | Behavior on 2.6.x (local) |
|------|---------------------------|
| Transport | MQTT 3.1.1 over TLS on TCP **8883** |
| Auth | Username = `<BLID>`, password = robot password; no client certificate |
| Client ID | Must equal `<BLID>` (mismatch → CONNACK refused) |
| Concurrency | **One** local session slot (matches dorita980's "no multiple local clients" note) |
| Reported state | Robot pushes `state.reported` merges; clients typically subscribe broadly and merge locally |

dorita980 already implements this shape in `lib/v2/local.js`
(`publish('cmd'|'delta', …)`). The rows below are additive.

---

## Publish topics that matter

| Topic | Role on 2.6.x | Notes |
|-------|----------------|-------|
| `cmd` | **Primary command channel** | Envelope `{"command":"<verb>","time":<unix>,"initiator":"<string>"}` (+ optional args). Same topic dorita980 uses. |
| `delta` | Preference / state patches | Envelope `{"state":{…}}` as dorita980 uses for schedules and cleaning prefs. |
| `wifictl` | **Wi‑Fi / wireless control** | Accepts wifi-oriented deltas and gets (e.g. wifistat). **Not used by stock dorita980**, but live on this firmware. |
| `commands/wifi` | **Inert** on 2.6.x | Same payload that succeeds on `wifictl` produces **no** robot reaction on `commands/wifi`. Treat as a legacy / void topic for this generation. |

### Command envelope details

```json
{
  "command": "querydock",
  "time": 1700000000,
  "initiator": "localApp"
}
```

- **`initiator`** is **recorded**, not authorized. Values such as
  `localApp`, empty string, or arbitrary labels are accepted and
  echoed into `lastCommand`; they do not change privilege.
- Acceptance feedback is the reported field `lastCommand`
  (`{command, initiator, time}`). Schema membership in firmware
  enums ≠ live accept: verbs that need arguments are dropped when
  sent with no args (same pattern dorita980 users already see for
  room-clean payloads).

### Write authorization (practical)

On the local TLS bridge:

- **Subscribe:** unrestricted for filters the bridge forwards
  (clients can read the full `state.reported` tree they are given).
- **Publish:** effective authz is a **command / key whitelist**.
  Out-of-whitelist publishes are **inert** (no error topic), not
  NACKed.
- Retained messages are **not** replayed to new local sessions on
  this bridge (do not rely on MQTT retain for state sync; watch the
  live reported stream instead).

---

## Command verbs — relative to dorita980

### Already in dorita980 (baseline)

`start`, `clean`, `pause`, `stop`, `resume`, `dock`, `find`, `evac`,
`train`, plus room-clean via `start` + args; preference writes via
`delta`.

### Additional **no-arg** verbs observed to update `lastCommand`
(safe to probe; no map writes required)

| Verb | Notes |
|------|-------|
| `querydock` | Reliable no-arg accept; useful liveness / echo check |
| `sleep` / `wake` | Power-adjacent; use sparingly |
| `skip` | Mission skip |
| `spot` | Spot clean |
| `wallfollow` | Can change mission phase (motion) — treat like start/clean |
| `ui` | Accepted echo |
| `stopevac` / `ipdone` | Evac / dock-related |
| `provstart` / `provabort` / `provfail` / `provdone` | Provisioning-state verbs (echo); do not use casually on a configured robot |
| `softapconnect` / `bleconnect` | Soft-AP / BLE connect related echoes |
| `addrobotstart` / `addrobotdone` / `addrobotfail` / `addrobotabort` | Add-robot flow echoes |

### Schema-present but **arg-bearing** (no-arg publish dropped)

Examples present in firmware command tables but inert without a valid
payload: `waypoint_create` / `modify` / `delete`, `viewpoint`,
`translate` / `rotate`, `click_drive` / `click_look`, `patrol` /
`explore` / `sentry`, `drive_to_room`, `schedule_patrol` /
`schedule_privacy` / `schedule_sentry`, `override_low_battery`, stream /
audio / snapshot helpers, etc. These need real coordinates, room ids,
or schedule bodies — same discipline as dorita980's `cleanRoom`.

### Explicitly **not** local update triggers

Guessed verbs / delta keys such as `ota`, `update`, `checkUpdate`,
`firmwareUpdate`, … produced **zero** reaction on the local bridge.
"Check for update" remains an **app → cloud** hop; the device consumes
cloud feed topics that are **not** inbound-bridged on 8883.

---

## Useful reported (telemetry / config) keys

dorita980 already waits on many of these. Confirmed still present /
useful on 2.6.x:

| Key | Role |
|-----|------|
| `cleanMissionStatus` | Mission phase / cycle |
| `batPct`, `bin` | Battery / bin |
| `pose` | Pose when the firmware still reports it locally |
| `lastCommand` | Echo of last accepted `cmd` |
| `wifistat`, `netinfo`, `wlcfg` | Wireless / network reported config |
| `softwareVer`, `sku`, `cap`, … | Inventory / capability |
| `cleanSchedule` | Schedule (read via reported state; write via `delta`) |
| `deploymentState` | OTA deployment reported field (read-only from LAN) |

`wlcfg` network fields, when present, are **flat JSON strings**
(e.g. address / mask / gateway / DNS as strings — not nested
`{ip:…}` objects). Prefer **read** use for diagnostics; treating
`wlcfg` as a general-purpose write API is outside dorita980's
supported surface and is not recommended here.

### `wifictl` sketch (additive)

Examples that elicited wifi-status traffic on `wifictl` (illustrative
shapes; integrate only if you intentionally extend beyond dorita980):

```json
{"cmd":"delta","data":{"uap":0}}
```

```json
{"cmd":"get","data":"wifistat"}
```

Soft-AP toggles may be accepted by the bridge yet leave `uap` false
while the robot remains associated as a station — do not assume AP
mode is available during normal home-Wi‑Fi use.

---

## Suggested dorita980 doc deltas

1. Document topic `wifictl` vs inert `commands/wifi` for firmware ≥2.6.
2. List `querydock` (and optionally `spot` / `skip` / `sleep` / `wake`)
   as supported local verbs with the same envelope as `dock`.
3. State explicitly that `initiator` is informational.
4. Note that local clients cannot trigger OTA; WAN block remains the
   supported way to pin firmware for API stability (already in the
   dorita980 README advice section — this confirms the mechanism).

---

## Non-goals / scrub

This document intentionally omits device identifiers, credentials,
certificates, addressing details, and any privileged or
privileged-access material. It is API cartography for local
automation, not a security exploit advisory.

*Research on personally owned hardware. Firmware: daredevil 2.6.x,
`TSK=PRODUCTION`. Behavior on other families (blake, tri, v4/Matter)
may differ — please verify before relying on extended verbs.*
