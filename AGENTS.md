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

## Documentation and releases

Keep the example in [README.md](README.md) and the unreleased section in [CHANGELOG.md](CHANGELOG.md) current. Stage the changed guides, then follow the [index refresh instructions](https://github.com/ressl/.github/blob/9b3abcb83ca5d36ce42f20208f8bea1dc4857e49/project-checks/README.md) to update `llms.txt`. Preserve its curated introduction.

Use a [Semantic Versioning](https://semver.org/) tag such as `v1.2.3` or `v1.2.3-rc.1` for new releases. Attach any packaged files to the draft before publication. Publishing a release starts the source inventory and signed checksum workflow. Run **Release verification** manually to preview the inventory and checksums without publishing. Leave releases to the maintainer.
