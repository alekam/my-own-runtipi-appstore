
# CoolerControl

CoolerControl is an open-source application for monitoring and controlling supported cooling devices on Linux. It features a system daemon with a built-in Web UI, an optional desktop app, and a comprehensive REST API.

**New in 5.0**: see [What's New in CoolerControl 5.0](https://gitlab.com/coolercontrol/coolercontrol/-/blob/main/.gitlab/release-notes/5.0.0.md).

## Features[](#features)

- System daemon with built-in Web UI and optional desktop application
- Auto-detection of hwmon/sysfs, liquidctl, NVIDIA, and AMD GPU devices
- GPU fan control for most NVIDIA and AMD GPUs
- Customizable `Profiles` (Fixed, Graph, Mix, Overlay) applied to any fan or pump
- `Functions` for hysteresis, thresholds, directionality, and response-time control
- System-wide `Modes` to switch all device settings at once
- `Custom Sensors` from files or combinations of existing sensors
- `Dashboards` and `Alerts` for monitoring and anomaly detection
- Headless and remote access support
- Reapplies settings after sleep

## Documentation[](#documentation)

The full documentation lives at [docs.coolercontrol.org](https://docs.coolercontrol.org).

- 🚀 [Getting Started](https://docs.coolercontrol.org/getting-started.html) install and first-time setup
- 🧰 [Hardware Support](https://docs.coolercontrol.org/hardware-support.html) motherboards, USB AIOs and fan hubs, NVIDIA and AMD GPUs, laptops, HDDs
- 🧙 [Cooling Configuration](https://docs.coolercontrol.org/config-basic/controls.html) controls, profiles, functions, dashboards, and alerts
- 🎯 [Advanced Configuration](https://docs.coolercontrol.org/config-advanced/profile-control-flow.html) control flow, custom sensors, mix and overlay profiles, modes, tags, stress tests, and calibration
- 👨🏻‍🔧 [Daemon Configuration](https://docs.coolercontrol.org/daemon/config-files.html) headless servers, remote access, TLS, reverse proxies, and startup
- 🦾 [Plugins & Automation](https://docs.coolercontrol.org/automation/plugins.html) plugins, scripting, and power profile sync
- 👨‍💻 [Development](https://docs.coolercontrol.org/development/rest.html) REST API, gRPC API, Prometheus metrics, and plugin development
- ❓ [FAQ](https://docs.coolercontrol.org/wiki/faq.html)

