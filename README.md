# pi-extensions

[![pi-notify npm](https://img.shields.io/npm/v/@clang.engineer/pi-notify?label=pi-notify)](https://www.npmjs.com/package/@clang.engineer/pi-notify)
[![pi-workloop npm](https://img.shields.io/npm/v/@clang.engineer/pi-workloop?label=pi-workloop)](https://www.npmjs.com/package/@clang.engineer/pi-workloop)

Extensions for the [Pi coding agent](https://pi.dev/) that help you stay informed and keep multi-step work moving.

| Extension | Purpose |
|---|---|
| [pi-notify](packages/notify/README.md) | Completion and permission notifications, including desktop and tmux alerts. |
| [pi-workloop](packages/workloop/README.md) | Bounded automatic continuation for multi-step tasks. |

## Install

```sh
pi install npm:@clang.engineer/pi-notify
pi install npm:@clang.engineer/pi-workloop
```

## Usage

Notifications work through Pi lifecycle events. Configure notification backends and filters in the [notify guide](packages/notify/README.md).

Enable automatic continuation inside Pi:

```text
/workloop on
/workloop status
/workloop off
```

Workloop defaults to 10 continuations. Use it only within an approved task scope; cancellation does not undo changes. See the [workloop guide](packages/workloop/README.md) for limits and behavior.
