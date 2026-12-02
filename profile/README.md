# Open C4 Drivers

Open-source drivers for Control4, in one place.

**[Browse the drivers →](https://openc4drivers.github.io/registry/)**

Every driver listed here lives in its author's own GitHub repository. The registry reads their releases, shows each driver's README and bundled documentation, and links to the author's `.c4z` download.

| Repository | |
|---|---|
| [registry](https://github.com/openc4drivers/registry) | The list of driver repositories and the site. [Add a driver](https://github.com/openc4drivers/registry/issues/new?template=add-driver.yml) by opening an issue. |
| [actions](https://github.com/openc4drivers/actions) | GitHub Actions that package, check and release a driver, and tell the registry about each new version. |
| [example-driver](https://github.com/openc4drivers/example-driver) | A minimal driver that publishes with those actions. Copy its workflows to start. |

## Publishing your driver

1. Put your driver's source in a public GitHub repository and attach the `.c4z` to a GitHub release.
2. Open an [Add a driver](https://github.com/openc4drivers/registry/issues/new?template=add-driver.yml) issue. A check runs on your latest release and replies.
3. After that, new releases appear on the site on their own, within minutes if you use [`openc4drivers/actions/publish`](https://github.com/openc4drivers/actions).

Not affiliated with or endorsed by Snap One or Control4.
