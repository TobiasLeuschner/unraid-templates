# Unraid templates for FiloQ

Docker templates for [Unraid](https://unraid.net) Community Applications.

| App | Image | Template |
| --- | --- | --- |
| [FiloQ Spoolman](https://github.com/TobiasLeuschner/FiloQ-Spoolman) | `ghcr.io/tobiasleuschner/filoq-spoolman:latest` | [filoq-spoolman.xml](templates/filoq-spoolman.xml) |

## Install

Search for **FiloQ Spoolman** in the Apps tab of Unraid.

On first start, open the web UI and create the owner account. Whoever opens a new instance first claims it, so do this before you make the port reachable for others. Printer integrations such as Moonraker, OctoPrint and Home Assistant need an API key, which you create in the web UI under Account.

Data is kept in `/mnt/user/appdata/filoq-spoolman`.

## Support

Open an issue in [FiloQ Spoolman](https://github.com/TobiasLeuschner/FiloQ-Spoolman/issues).

## License

MIT, see [LICENSE](LICENSE).
