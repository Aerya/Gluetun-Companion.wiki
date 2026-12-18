<p align="center">
  <img src="https://raw.githubusercontent.com/Aerya/Gluetun-Companion/main/assets/logo.png" alt="Gluetun Companion" width="200">
</p>


> 🇫🇷 [Version française](https://github.com/Aerya/Gluetun-Companion/wiki/Accueil)



# Gluetun Companion

> **Related article** — Overview and illustrated walkthrough (with UI screenshots) on the blog: **[Gluetun Companion: web interface to automatically pilot your WireGuard and OpenVPN VPN servers in Gluetun](https://upandclear.org/2026/06/16/gluetun-companion-interface-web-pour-piloter-automatiquement-vos-serveurs-vpn-wireguard-et-openvpn-dans-gluetun/)** (in French).

<p align="center">
<a href="https://github.com/Aerya/Gluetun-Companion/actions/workflows/docker-publish.yml"><img src="https://github.com/Aerya/Gluetun-Companion/actions/workflows/docker-publish.yml/badge.svg?branch=main" alt="Build"></a>
<a href="https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/trivy-scan.yml"><img src="https://img.shields.io/badge/Trivy-enabled-1904DA?logo=aquasecurity&logoColor=white" alt="Trivy CVE scan"></a>
<a href="https://github.com/Aerya/Gluetun-Companion/blob/main/.github/dependabot.yml"><img src="https://img.shields.io/badge/Dependabot-enabled-025E8C?logo=dependabot&logoColor=white" alt="Dependabot"></a>
<a href="https://github.com/Aerya/Gluetun-Companion/pkgs/container/gluetun-companion"><img src="https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white" alt="Docker"></a>
<a href="#"><img src="https://img.shields.io/badge/arch-amd64%20%7C%20arm64-lightgrey" alt="arch"></a>
<a href="https://github.com/Aerya/Gluetun-Companion/wiki/Accueil"><img src="https://img.shields.io/badge/i18n-FR%20%7C%20EN-informational" alt="i18n"></a>
<a href="https://github.com/qdm12/gluetun"><img src="https://img.shields.io/badge/Gluetun-compatible-0d1117?logo=github&logoColor=white" alt="Gluetun compatible"></a>
<a href="https://airvpn.org/?referred_by=483746"><img src="https://img.shields.io/badge/AirVPN-compatible-1a7a3d?logoColor=white" alt="AirVPN"></a>
<a href="https://protonvpn.com"><img src="https://img.shields.io/badge/Proton-compatible-6d4aff?logo=protonvpn&logoColor=white" alt="Proton compatible"></a>
<a href="#"><img src="https://img.shields.io/badge/Unraid-DockerMan-f15a2b?logo=unraid&logoColor=white" alt="Unraid DockerMan"></a>
<a href="https://discord.com/developers/docs/resources/webhook"><img src="https://img.shields.io/badge/Discord-webhook-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
<a href="https://github.com/caronc/apprise"><img src="https://img.shields.io/badge/Apprise-compatible-3d85c8?logo=python&logoColor=white" alt="Apprise"></a>
<a href="https://github.com/Tecnativa/docker-socket-proxy"><img src="https://img.shields.io/badge/socket--proxy-compatible-blueviolet?logo=docker&logoColor=white" alt="Docker socket-proxy"></a>
</p>

> **Using it? Liking it? [⭐ Drop a star!](https://github.com/Aerya/Gluetun-Companion/stargazers)** — takes two seconds.

> **Want the shortest path?** Check [compatibility](Compatibility), go directly to the [quick start](Quick-start), then return to [features](Features) and [detailed operation](How-it-works) as needed. Project maintenance is covered under [automated workflows](Automated-workflows) and [security](Security).

Gluetun Companion is a Web UI for automatically managing WireGuard and OpenVPN servers inside [Gluetun](https://github.com/qdm12/gluetun):
- It benchmarks your VPN servers from inside the tunnel itself, using sidecar mode without restarting your main Gluetun, or Gluetun’s HTTP proxy
- Each server is evaluated using speed, latency, jitter, packet loss, DNS latency, history and real-world stability
- The best server can be selected automatically according to your usage profile: balanced, gaming, BitTorrent, DDL, download or streaming
- Rotation pools also let you switch servers without a full benchmark, using random, round-robin or best historical download selection
- VPN profiles support multiple providers, protocols and custom configurations, with encrypted secrets and WireGuard/OpenVPN support
- The Gluetun catalogue, AirVPN picker, new-server detection and overloaded-server filtering make daily maintenance easier
- Companion manages Docker containers attached to Gluetun: recreation after switches, pause during benchmarks and optional image updates
- It can check BitTorrent trackers, handle VPN port forwarding and synchronize ports with qBittorrent or rTorrent
- History, hourly patterns, Discord/Apprise notifications, REST API, Prometheus metrics and Grafana support turn it into a full homelab VPN control panel


> **Status: beta.** Gluetun Companion is still in testing. It is developed and battle-tested primarily with **AirVPN**; other providers have barely been tested in real conditions, even though the mechanics (catalogue, benchmark, switching, container management) are strictly identical for all of them. Your feedback is invaluable.
>
> **Current validation status:**
> - **100% functional with AirVPN over WireGuard**;
> - tested over WireGuard with a few other providers;
> - feedback needed for **OpenVPN providers**;
> - **ProtonVPN WireGuard + NAT-PMP port forwarding** supported through VPN profiles; real-world qBittorrent synchronization feedback is still useful;
> - feedback needed for **Custom WireGuard** and **Custom OpenVPN** servers.

 **AI-assisted development:** approximately **70% of the code was produced with the assistance of Claude Code and Codex**, under human direction and validation. Particular attention is paid to security: [secret encryption and protection](Security), [automated workflows, Dependabot and Trivy](Automated-workflows), restricted Docker socket access through [`docker-socket-proxy`](Quick-start), automated tests, and change review. This transparency does not replace real-world feedback, which remains especially important during beta testing.

 **Issues and pull requests are welcome**, with proper form: for an [issue](https://github.com/Aerya/Gluetun-Companion/issues), please include the version, VPN provider, relevant logs and reproduction steps; for a PR, a clear description of the problem solved and the expected behaviour.


---

## Documentation

- [VPN traffic](https://github.com/Aerya/Gluetun-Companion/wiki/VPN-traffic)

- [Compatibility](Compatibility)
- [Quick start](Quick-start)
- [Features](Features)
- [Environment variables](Environment-variables)
- [How it works](How-it-works)
- [Grafana dashboard](Grafana-dashboard)
- [Automated workflows](Automated-workflows)
- [Notes](Notes-en)
- [Security](Security)
- [Credits](Credits)
- [License](License)
