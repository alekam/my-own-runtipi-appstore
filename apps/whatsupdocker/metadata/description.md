
# What's Up Docker? (WUD)


[**📖 Documentation**](https://getwud.app/) • [**🚀 Quick Start**](https://getwud.app/docs/quickstart/) • [**⚙️ Configuration**](https://getwud.app/docs/configuration/) • [**🔔 Triggers**](https://getwud.app/docs/configuration/triggers/) • [**📦 Registries**](https://getwud.app/docs/configuration/registries/) • [**🛠️ Contributing**](https://github.com/getwud/wud/blob/main/CONTRIBUTING.md) • [**💬 Issues & Support**](https://github.com/getwud/wud/issues)


---

[![WUD Web Dashboard UI](https://github.com/getwud/wud/raw/main/website/docs/assets/ui.png)](https://github.com/getwud/wud/blob/main/website/docs/assets/ui.png)

## 💡 About WUD

**WUD (What's Up Docker?)** is a lightweight, proactive container update monitoring and automation tool. It continuously scans your container environments, detects image updates across public and private registries, performs semantic version analysis, and alerts you via your favorite notification channels—or triggers automatic container updates seamlessly.

---

## ✨ Features

- 🔍 **Multi-Orchestrator Engine**  
    Monitor standalone Docker daemons, remote Docker engines over TLS, Docker Compose setups, **Docker Swarm clusters**, native **Kubernetes clusters** (Deployments, StatefulSets, DaemonSets, CronJobs), or **HashiCorp Nomad** clusters.
- 📦 **Multi-Registry Integration**  
    Zero-config & authenticated support for **Docker Hub**, **GitHub Container Registry (GHCR)**, **AWS ECR**, **Google GCR/GAR**, **Azure ACR**, **Quay**, **GitLab**, **Gitea**, **Forgejo**, **Codeberg**, **LinuxServer (LSCR)**, and any custom/self-hosted OCI registry.
- 🔔 **30+ Notification & Automation Triggers**  
    Discord, Matrix, Mattermost, Zulip, XMPP, Telegram, Slack, Signal, WhatsApp, Bark, Prowl, Home Assistant, Gotify, Ntfy, Pushover, Apprise, Webhooks, Kafka, AMQP/RabbitMQ, NATS, Opsgenie, PagerDuty, Uptime Kuma, GitHub Actions, GitLab CI, SMTP email, shell scripts, and native Docker / Compose / Nomad auto-updaters.
- 🔄 **Automated Container Updates**  
    Automatically pull new images and recreate containers on demand (Docker, Docker Compose, Nomad).
- ⚡ **Registry Webhooks**: [Registry push notifications](https://github.com/getwud/wud/blob/main/website/docs/configuration/registries/webhooks.md), including GitLab Self-Managed, immediately check matching watched images while preserving existing labels and trigger policies.
- 🔎 **Central Digest Configuration**: [Enable digest watching for selected Docker containers](https://github.com/getwud/wud/blob/main/website/docs/configuration/watchers/README.md#central-digest-configuration) by name with `CONTAINERDIGESTS`, while preserving container label precedence.
- 🔎 **Central Tag Filters**: [Configure tag filters for selected Docker containers](https://github.com/getwud/wud/blob/main/website/docs/configuration/watchers/README.md#central-tag-filters) by name with `CONTAINERTAGS`.
- 🏷️ **SemVer & Tag Filtering**  
    Flexible versioning strategies: target `semver` (major, minor, patch), match custom regular expressions, pin versions, or define include/exclude tag rules.
- 🖥️ **Interactive Web UI & REST API**  
    Clean, responsive web dashboard to inspect container statuses, trigger manual update checks, and query data via a full-featured REST API.
- 📊 **Prometheus & Grafana Ready**  
    Built-in Prometheus `/metrics` endpoint and pre-built Grafana dashboards for observability.
- 🔒 **Enterprise-Grade Authentication & RBAC**  
    Role-Based Access Control (`admin`, `rw`, `ro`), database-backed user management, personal API tokens, and single sign-on with **OpenID Connect (OIDC)** (Keycloak, Authentik, Authelia, etc.) or local accounts.

