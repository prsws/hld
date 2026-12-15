# Casa Delta Dashboard

A homelab status console that runs **inside OPNsense** as a native plugin.

The firewall is the lifeboat. It sits on UPS and outlasts every other box on the network, so the dashboard lives there too. When the hypervisors, containers and reverse proxy are all down, you can still open the firewall's web GUI and see what's up, what's down and how the firewall itself is doing.

This is live, at-a-glance status only. Alerting and history belong to a separate monitor (Uptime Kuma). This console doesn't try to replace it.

## Status

**Design phase.** This repository restarts the project using the **Elephant & Goldfish Model (EGM)**: brainstorm → draft → goldfish review → resolve, before any code. There's nothing to install yet.

## Principles

- **Works when nothing else does.** It depends only on the firewall itself: no other host, no cloud, no CDN.
- **A native OPNsense citizen.** It follows OPNsense's plugin layout and conventions, keeps its settings in the firewall configuration, and uses OPNsense's own users, groups and privileges for access.
- **Never break the router.** All development and testing happen on a test OPNsense VM. The production firewall only gets packaged releases that have already been verified there.
- **Small and lean.** No build toolchain on the firewall and no daemons the dashboard doesn't need.

## Stack

| Layer | Choice |
|---|---|
| Pages and API | PHP on OPNsense's MVC framework (Phalcon), with Volt templates |
| Background work | Python scripts run through OPNsense's `configd` |
| Platform | OPNsense 26.7 (FreeBSD), PHP 8.5, Python 3.13 |
| Tests | PHPUnit for PHP, pytest for Python, plus shell integration checks on the test VM |

Node isn't used. OPNsense's package repository doesn't carry it, and the firewall shouldn't depend on it.

## Prior art

- [prsws/hldashboard](https://github.com/prsws/hldashboard): v1, a standalone nginx + PHP + htmx page with a hardcoded host list.
- [prsws/hld2](https://github.com/prsws/hld2): v2, the first attempt as an OPNsense plugin, built with GitHub Spec Kit. Host status monitoring shipped as 0.1.0. The firewall self-status work was parked on its branch when the project moved here.

## License

[MIT](LICENSE)
