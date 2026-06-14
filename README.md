# schedule

Manage systemd user timers and services from the command line.

A thin wrapper over `systemctl --user` for creating, listing, and inspecting
scheduled tasks as systemd timers (plus their backing oneshot services).

## Usage

```bash
schedule list                                   # List all user timers
schedule add backup --command "backup-collect" --on-calendar "*-*-* 02:00:00"
schedule status backup                          # Show a timer's status
schedule logs backup                            # Show the service logs
schedule remove backup                          # Remove a timer
```

Run `schedule add --help` for the full set of scheduling options.

## Install

```bash
uv tool install --editable .
```

## License

Copyright (C) 2026 Paul Payne. Licensed under the GNU AGPLv3 — see [LICENSE](LICENSE).
