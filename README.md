<div align="center">

# Time Sense

> **Your agent glances at a wristwatch.**

[![Pi extension](https://shieldcn.dev/badge/pi-extension.svg?variant=secondary)](https://github.com/earendil-works/pi)
[![npm version](https://shieldcn.dev/npm/%40giladbarnea%2Fpi-time-sense.svg?variant=secondary)](https://www.npmjs.com/package/@giladbarnea/pi-time-sense)
[![CI tests](https://shieldcn.dev/github/ci/giladbarnea/pi-time-sense.svg?workflow=test.yml&branch=main&variant=secondary)](https://github.com/giladbarnea/pi-time-sense/actions/workflows/test.yml)
[![Pi 1.10 and 1.11](https://shieldcn.dev/badge/Pi-1.10_%7C_1.11.svg?variant=secondary)](https://github.com/earendil-works/pi)
[![TypeScript](https://shieldcn.dev/badge/typescript.svg?logo=typescript&variant=secondary)](https://www.typescriptlang.org/)
[![MIT license](https://shieldcn.dev/github/license/giladbarnea/pi-time-sense.svg?variant=secondary)](https://github.com/giladbarnea/pi-time-sense/blob/main/LICENSE)

Long-running agents lose track of time. Time Sense slips the current time into the conversation as the agent works, hidden from you and without waking it.

</div>

---

## Install

```sh
pi install npm:@giladbarnea/pi-time-sense
```

Pi 1.10 & 1.11 · zero config.

---

## What the agent sees

```text
<automatic-current-time-message>Tue 2026-12-08 18:47:12 GMT+2 (session +18m4s)</automatic-current-time-message> (Sent by Pi.)
```

- **Rides on activity:** at most once every 15 minutes, when you send a message or a tool call finishes. It never wakes an idle agent or starts a turn of its own.
- **Hidden from you:** the agent sees it; your transcript doesn't show it.
- **Cache-friendly:** each timestamp is appended at the end of the session, so the cached prompt prefix and the system prompt stay untouched.
- **One clock across forks:** elapsed time counts from the oldest session in the ancestry still on disk. Pi forks keep the clock and the cadence of the history they inherit; side chats keep the clock.

---

## Configure

Run `/time-sense` to change the interval; it applies at once. Or edit `~/.pi/agent/pi-time-sense.json`, then `/reload`:

```json
{
  "intervalMinutes": 5,
  "slashTimeSenseSettings": true
}
```

`slashTimeSenseSettings: false` hides the `/time-sense` command.

### Works well with

- [`@giladbarnea/pi-context-auto-heads-up`](https://github.com/giladbarnea/pi-context-auto-heads-up): the same kind of hidden note, for context instead of time: the agent hears when its window crosses 50%, 75% or 90%, by default.
- [`@giladbarnea/pi-simple-team`](https://github.com/giladbarnea/pi-simple-team): teammates are ordinary Pi sessions, so each gets the clock. A teammate forked with the main context counts from the main session's start.
- [`@giladbarnea/side`](https://github.com/giladbarnea/pi-side-chat): a side chat counts its time from the session you dispatched it from.
- [`@giladbarnea/pi-wake`](https://github.com/giladbarnea/pi-wake): Pi itself doesn't tell the agent the date or time; with the clock, it can set a wake `at` a real time, like tomorrow 09:00.

---

## Development

```sh
npm ci
npm run check
```
