
# Linux Update Dashboard

A self-hosted web app for managing Linux and FreeBSD package updates across multiple servers. Connect over SSH, check for updates, and apply maintenance from one browser dashboard.

[Quick start](https://github.com/TheDuffman85/linux-update-dashboard#quick-start) · [Docker](https://github.com/TheDuffman85/linux-update-dashboard#docker) · [Configuration](https://github.com/TheDuffman85/linux-update-dashboard#environment-variables) · [API](https://github.com/TheDuffman85/linux-update-dashboard/blob/main/API.md) · [Scripts](https://github.com/TheDuffman85/linux-update-dashboard/blob/main/SCRIPTS.md) · [Development](https://github.com/TheDuffman85/linux-update-dashboard#development)

## Features

[](https://github.com/TheDuffman85/linux-update-dashboard#features)

- Check for updates across APT, DNF, YUM, Pacman, APK, pkg, Flatpak, Snap, deb-get, Docker, Podman, and [custom package managers](https://github.com/TheDuffman85/linux-update-dashboard#supported-package-managers). See security updates, installed packages, reboot requirements, and [distribution support](https://github.com/TheDuffman85/linux-update-dashboard#distribution-lifecycle-warnings).
- Group systems, filter by status, and [roll out upgrades in priority order](https://github.com/TheDuffman85/linux-update-dashboard#dashboard-groups-and-upgrade-all-priorities). Choose individual packages or monitor [read-only systems](https://github.com/TheDuffman85/linux-update-dashboard#read-only-systems).
- Review [repository changes](https://github.com/TheDuffman85/linux-update-dashboard#repository-sources), [restart affected services](https://github.com/TheDuffman85/linux-update-dashboard#service-restarts), and follow live command output and activity history.
- [Schedule maintenance](https://github.com/TheDuffman85/linux-update-dashboard#scheduling-and-upgrade-all-priorities), run [custom scripts](https://github.com/TheDuffman85/linux-update-dashboard#script-customization-and-sudoers), and send [notifications](https://github.com/TheDuffman85/linux-update-dashboard#notifications) via email, Gotify, MQTT, ntfy, Telegram, or webhooks.
- Reuse encrypted SSH credentials, verify host keys, and connect through ProxyJump. Manage [access](https://github.com/TheDuffman85/linux-update-dashboard#authentication-and-api) with local accounts, TOTP, passkeys, OpenID Connect, and API tokens.
- Choose from ten languages, customize branding and colors, and add [links to your other tools](https://github.com/TheDuffman85/linux-update-dashboard#custom-links).

