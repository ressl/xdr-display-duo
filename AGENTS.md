# Working on XDR Display Duo

Start with [the architecture](docs/ARCHITECTURE.md). Shared CoreAudio code is in
`src/common/`. The CLI is in `src/xdr-volume/`, the helper app in `app/` and the
per-user launch definitions in `launchd/`. The German [operations manual](docs/BETRIEB.md)
covers the installed system.

## Checks on macOS

- Use `make check` for the hardware-free checks. `make` builds the command-line tools. `make app` builds the helper.
- Review changes to `install.sh` and `uninstall.sh` independently of the build. Installing changes the user's audio configuration.
- Real-device tests require the two displays. The volume test changes audible output. Use it only in an agreed hardware test session.

Explain whether an observation came from a fixture, a local build or physical displays.
