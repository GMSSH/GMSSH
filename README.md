<div align="center">

# GMSSH — No Panel to Install. Just SSH.

<p align="center"><a href="./LICENSE"><img src="https://img.shields.io/badge/SDK%20License-MIT-10b981.svg" alt="MIT License" height="20" align="absmiddle"></a> <a href="https://www.gmssh.com/download"><img src="https://img.shields.io/badge/Platform-Windows%20%C2%B7%20macOS%20%C2%B7%20Web-3b82f6.svg" alt="Windows macOS Web" height="20" align="absmiddle"></a> <a href="#1-what-is-gmssh"><img src="https://img.shields.io/badge/Server%20Panel-Zero%20Install%20(SSH%20Only)-6366f1.svg" alt="No Panel to Install" height="20" align="absmiddle"></a> <a href="https://github.com/GMSSH/gm-waf"><img src="https://img.shields.io/badge/Featured%20App-GM%20WAF-0ea5e9.svg" alt="Featured App GM WAF" height="20" align="absmiddle"></a> <a href="https://github.com/GMSSH/gm-vm"><img src="https://img.shields.io/badge/Featured%20App-GM%20VM-14b8a6.svg" alt="Featured App GM VM" height="20" align="absmiddle"></a> <a href="https://discord.gg/ZwjKdRG8en"><img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2.svg?logo=discord&logoColor=white" alt="Join GMSSH Discord" height="20" align="absmiddle"></a> <a href="https://www.gmssh.com/changelog/"><img src="./docs/images/badge-latest.svg" alt="Latest Release v2.0.14" height="20" align="absmiddle"></a></p>

<p align="center"><strong>English</strong> · <a href="./README.cn.md">简体中文</a></p>

</div>

**GMSSH** is a visual Linux server management workbench—pioneering the **panel-free desktop-over-SSH** architecture (R&D started in **2024**, first public launch in **June 2025**). It delivers a **Windows / macOS-style desktop UI directly over standard SSH**—**no heavy web panel to install on target servers** and **no extra public management ports to open**. High-speed file transfer, terminals, built-in browser, and **CLI-First** micro-apps (natively callable by **GMAI**) all run over encrypted SSH intranet tunnel forwarding to a lightweight loopback-only local agent (`GA`), accessible from PC client, Web edition, or a self-hosted Private Deployment inside your own network.

> **Repository Scope**: This repository is the official GitHub hub for **GMSSH** (releases, issue tracking, community discussions, and early open-source SDK/skeleton previews). The **GMSSH Developer Center** and third-party app publishing portal are **Coming Soon**. The GMSSH desktop client itself is closed-source; download it from [gmssh.com](https://www.gmssh.com/download/).
>
> **Official Links**: [Website](https://www.gmssh.com/) · [Download Client](https://www.gmssh.com/download/) · [Launch Web App](https://web.gmssh.com/newweb/) · [Documentation](https://docs.gmssh.com/en/guide/) · [Community Forum](https://hub.gmssh.com/) · [Discord](https://discord.gg/ZwjKdRG8en) · [Telegram](https://t.me/gmssh_official) · [X](https://x.com/GMSSH_OpsTool) · [Product Hunt](https://www.producthunt.com/products/gmssh) · [GM WAF](https://github.com/GMSSH/gm-waf) · [GM VM](https://github.com/GMSSH/gm-vm) · [Discussions](https://github.com/GMSSH/GMSSH/discussions) · [Issues](https://github.com/GMSSH/GMSSH/issues) · [Security](./SECURITY.md)

| Key Facts | Details |
| :--- | :--- |
| **Core Architecture** | **Panel-free SSH tunnel** (pioneered in 2024, launched Jun 2025): encrypted SSH intranet tunnel forwards to a lightweight loopback-only local agent (**GA**) — zero heavy panel, zero extra public port |
| **Platforms & Deployment** | Native **Windows / macOS** client, **Web** edition, and self-hosted **Private Deployment** (web-based intranet access over SSH) |
| **Built-in Capabilities** | Multi-window desktop, high-speed tunnel file transfer & inline editor, terminal + **GMAI** natively calling **CLI-First** micro-apps, server browser |
| **Official Security App** | **[GM WAF (`Web Firewall (WAF)`)](https://github.com/GMSSH/gm-waf)** — Host Nginx WAF (`~71 MB` idle / `160 MB` peak RSS, zero Docker, `86.93%` BlazeHTTP detection, `9.37 ms` avg) |
| **Official VM App** | **[GM VM (`VM Manager`)](https://github.com/GMSSH/gm-vm)** — Native KVM / libvirt VM manager (`~5.4–5.8 MB` zero-CGO Go, zero Docker, loopback noVNC, anti-lockout networking) |
| **Developer Center** | **Coming Soon** — third-party plugin submission and publishing are not open yet (early MIT / ISC SDK & skeleton previews live in this repo) |

<p align="center">
  <img src="https://github.com/user-attachments/assets/75ed8016-e8f7-49fe-827e-9c6bf2165917" alt="GMSSH Desktop Overview" />
</p>

---

## 1. What is GMSSH?

GMSSH bridges the gap between **raw SSH terminals** (lightweight, zero footprint, CLI-only) and **traditional web panels** (visual UI, but force you to install a heavy resident panel and expose an admin port on every server). **Pioneered in 2024 and first launched publicly in June 2025**, GMSSH brings desktop-native Linux operations to your PC client, browser, or private intranet without exposing new ports on managed hosts.

### How It Works — SSH Tunnel + Loopback-Only `GA` + CLI-First Apps

<p align="center">
  <img src="./docs/images/architecture-en.svg" alt="GMSSH Panel-Free SSH Tunnel and CLI-First Architecture" width="100%" />
</p>

- **Encrypted SSH Tunnel & Lightweight Local Agent (`GA`)**: High-speed file transfer (without SFTP), interactive terminals, built-in server browser, and app RPCs all travel over an encrypted SSH intranet tunnel to a lightweight loopback-only agent (`GA`, zero public listening port)—similar in spirit to VS Code Remote-SSH, keeping managed servers free of heavy web panels and extra exposed ports.
- **CLI-First Micro-Apps for Both Humans & GMAI**: Every micro-app (including **GM WAF**'s 50+ CLI actions and **GM VM**'s 60+ CLI actions) exposes a standardized CLI interface, so the desktop UI and **GMAI** share one transparent, auditable execution layer.
- **Private Deployment (Self-Hosted Web Access)**: Deploy the GMSSH web entry inside your own intranet or air-gapped network, then open it in your browser to connect into your Linux servers over SSH—keeping all traffic strictly internal while still requiring no panel on managed servers.

---

## 2. Quick Start

| Option | How It Works | Best For | Entry |
| :--- | :--- | :--- | :--- |
| **PC Client (Recommended)** | Native Windows / macOS app connecting over SSH | Daily driver: multi-window, right-click menus, native shortcuts | **[Download GMSSH](https://www.gmssh.com/download)** |
| **Web Edition** | Official browser client connecting over SSH | Instant trial, temporary devices, zero local install | **[Open web.gmssh.com](https://web.gmssh.com/newweb/)** |
| **Private Deployment** | Self-hosted web gateway in your intranet connecting to servers over SSH | Intranet / air-gapped networks, team self-hosting & compliance | **[Learn More](https://www.gmssh.com/enterprise/)** |

---

## 3. Core Capabilities & Featured Ecosystem

### Desktop-Native Linux Operations
- **Multi-Host Organization**: Group servers by environment/project, switch across hosts cleanly, and keep SSH credentials under your control.
- **Desktop UX & Tunnel File Transfer**: Familiar Windows/macOS paradigm—desktop icons, multi-window multitasking, right-click menus, high-speed SSH-tunnel file transfer (no SFTP overhead), inline code editing, and a built-in server-side browser.
- **GMAI & CLI-First Micro-Apps**: All micro-apps (Nginx, databases, Docker, firewalls) expose standardized CLI interfaces natively callable by **GMAI**—explain commands, analyze logs, troubleshoot services, and execute approved operations with full step-by-step visibility.
- **On-Demand Ecosystem**: Install micro-apps from the App Center only when you need them and remove them cleanly without bloating idle server memory.

### Featured Official App — GM WAF (`Web Firewall (WAF)`)
> **[github.com/GMSSH/gm-waf](https://github.com/GMSSH/gm-waf)** · 1-Click Install in GMSSH App Center (search **Web Firewall (WAF)**)

GMSSH's flagship security app (`v0.4.0`) attaches directly to your existing host Nginx with **zero Docker** and **~71 MB idle / 160 MB full-load peak RSS**—delivering **86.93% detection** (`9.37–9.38 ms` avg latency, `99.07%` accuracy on the 33,877-sample BlazeHTTP v0.3.0 corpus), **66,551 QPS** static fast-path (**4,703 QPS** dynamic full CRS+semantic), **17 protection categories + 13 CVE virtual patches** (including Next.js `CVE-2025-29927`), LLM inference gateway 1-click anti-FP, 2D/3D attack maps, and TCP `80,443`-scoped host firewall linkage that never locks out SSH.

### Featured Official App — GM VM (`VM Manager`)
> **[github.com/GMSSH/gm-vm](https://github.com/GMSSH/gm-vm)** · 1-Click Install in GMSSH App Center (search **VM Manager**)

A free KVM / libvirt virtual machine manager that runs directly on your existing Linux server—no OS wipe, **zero Docker**, and **~5.4–5.8 MB zero-CGO pure Go** (`linux/amd64` & `linux/arm64`). Features a 3-step wizard (fast Cloud-Init provisioning, Windows 10/11 ISO with cached `virtio-win.iso` + arch-matched UEFI/TPM, safe QCOW2/IMG/VMDK/VHDX import), loopback-only (`127.0.0.1`) noVNC console, anti-lockout networking (single/range DNAT with SSH port `22` protection, idle-NIC native bridging, management uplink risk gate), standalone 6-tab hardware control, existing `virsh` VM adoption, and 60+ CLI actions.

---

## 4. Comparison: GMSSH vs. Traditional Approaches

| Dimension | Native SSH | Traditional Web Panels | Enterprise Bastion Hosts | **GMSSH** |
| :--- | :--- | :--- | :--- | :--- |
| **Visual Operations** | CLI only | Visual web UI | Access & audit focus | **Windows / macOS-style desktop UI** |
| **Server Footprint** | Minimal | Resident panel + exposed port | Centralized heavy deployment | **Zero heavy panel** (loopback-only `GA` via SSH tunnel) |
| **Extra Public Port** | None | Required (`:8888`, etc.) | Required | **None** |
| **AI Assistance** | External tools | Limited / bolted-on | Rarely integrated | **Built-in GMAI** natively calling CLI-First apps |
| **Private / Intranet Deployment** | Yes | Yes | Yes | **Supported (self-hosted web access over SSH)** |

---

## 5. Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/77032159-103f-43ea-a5ed-67b74a4e31c7" alt="GMSSH Client" />
      <br /><sub><b>Multi-Server Client</b> — Fast host management over SSH</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/c2d7af27-5439-41dc-9626-246644581751" alt="GMSSH Desktop" />
      <br /><sub><b>Desktop Workspace</b> — Multi-window, icons & right-click menus</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/133623af-d9e3-479d-a4e4-1248a724f277" alt="File Management" />
      <br /><sub><b>Visual File Manager</b> — High-speed tunnel transfer & inline editing</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/b44e125d-2f9e-4b98-8c12-aa38604ac8fe" alt="Application Center" />
      <br /><sub><b>App Center</b> — On-demand micro-apps including Web Firewall (WAF)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/4f593feb-30a9-4a93-8f6b-8040ad548e03" alt="Terminal and AI" />
      <br /><sub><b>Terminal + AI</b> — Side-by-side shell & command explanation</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/087cbfff-c461-49f9-90ab-b91f987fe349" alt="GMAI Agent" />
      <br /><sub><b>GMAI Assistant</b> — Transparent diagnostics & guided fixes</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="https://github.com/user-attachments/assets/87c82f8a-a0b4-45eb-a53d-40e2d327ac67" alt="Server Browser" width="70%" />
      <br /><sub><b>Built-in Server Browser</b> — Access internal web services directly through SSH</sub>
    </td>
  </tr>
</table>

---

## 6. FAQ

**Do I need to install a panel or desktop environment on my Linux server?**  
No. GMSSH connects over standard SSH from the PC client, Web edition, or your self-hosted private web deployment. Traffic is forwarded over an encrypted SSH tunnel to a lightweight loopback-only local agent (`GA`, zero public port)—no heavy web panel or desktop environment is installed on managed Linux servers.

**Is SSH direct-connect safe? Is my server data uploaded?**  
Traffic runs over standard encrypted SSH directly between your client/gateway and your server. Credentials and operational data stay under your control; for strict intranet isolation, self-host the Private Deployment edition inside your own network.

**What platforms are supported?**  
Windows, macOS, and modern Web browsers for the client; any standard Linux distribution with SSH on the server side.

**What is open source in this repository?**  
Early SDK and skeleton previews (`sdk/app-sdk-py`, `sdk/gmscaffold`, `gmssh-front-sdk`, Go/Python app skeletons), sample apps (`examples/`), and our standalone featured apps ([GM WAF](https://github.com/GMSSH/gm-waf) and [GM VM](https://github.com/GMSSH/gm-vm)) are open source. The **GMSSH Developer Center** for third-party plugin submission and publishing is **Coming Soon**. The GMSSH desktop client binary is closed-source and available at [gmssh.com/download](https://www.gmssh.com/download/).

**When should I choose Private Deployment?**  
Choose Private Deployment when your servers sit inside an isolated intranet or when your team prefers a self-hosted web entry to connect into Linux servers over SSH without relying on external web services. Learn more at [gmssh.com/enterprise](https://www.gmssh.com/enterprise/).

---

## 7. Repository Structure & Developer Center (Coming Soon)

> **Developer Center: Coming Soon.** Third-party app onboarding, review, and App Center publishing are not open yet. The directories below are kept here as early open-source previews while the new Developer Center is prepared.

| Directory | Contents |
| :--- | :--- |
| [`sdk/`](./sdk/) | Early SDK previews: [app-sdk-py](./sdk/app-sdk-py/) (`simplejrpc`, Python backend) and [gmscaffold](./sdk/gmscaffold/) (`gmcli` CLI) |
| [`gmssh-front-sdk/`](./gmssh-front-sdk/) | Early frontend SDK preview (`npm: gm-app-sdk`, ISC) |
| [`gmssh-app-skeleton-go/`](./gmssh-app-skeleton-go/) | Go JSON-RPC micro-app skeleton (`simplejrpc-go`, MIT) |
| [`gmssh-app-skeleton-back-py/`](./gmssh-app-skeleton-back-py/) | Python backend micro-app skeleton & dev guidelines |
| [`apps/`](./apps/) | App Center notes (`README.en.md` / `README.md`) & AI coding agent skills |
| [`examples/`](./examples/) | Starter micro-app examples (`app-sample-py`, `app-sample-web-html`, `app-sample-web-vue`) |

---

## 8. Ecosystem

| Repository | Description |
| :--- | :--- |
| **[GMSSH/gm-waf](https://github.com/GMSSH/gm-waf)** | **GM WAF** — Free Community Edition Web Application Firewall for host Nginx (`~71 MB` idle / `160 MB` peak RSS, zero Docker, `86.93%` BlazeHTTP detection, `9.37 ms` avg, native **Web Firewall (WAF)** app in GMSSH App Center) |
| **[GMSSH/gm-vm](https://github.com/GMSSH/gm-vm)** | **GM VM** — Free Community Edition KVM / libvirt virtual machine manager for existing Linux servers (`~5.4–5.8 MB` zero-CGO pure Go, `amd64` & `arm64`, zero Docker, loopback noVNC, anti-lockout networking, native **VM Manager** app in GMSSH App Center) |

---

## 9. Roadmap

- **Deeper Host Organization**: Multi-server tags, environment grouping, and unified global search.
- **Expanded AI & Automation**: Stronger GMAI troubleshooting, broader CLI coverage across micro-apps, and external MCP support for coding/ops agents.
- **Developer Center (Coming Soon)**: Open third-party plugin submission, review, and App Center publishing alongside streamlined SDK tooling.
- **Team Collaboration**: Server sharing, granular RBAC permissions, and tamper-evident operational auditing.

---

## 10. Community, Security & Star History

- **Website & Docs**: [www.gmssh.com](https://www.gmssh.com/) · [docs.gmssh.com](https://docs.gmssh.com/en/guide/) · [Community Forum](https://hub.gmssh.com/)
- **Discord Community**: [Join GMSSH Discord](https://discord.gg/ZwjKdRG8en) — get help with SSH, Docker, Nginx & GMAI, share setups, and vote on new features
- **Issues & Feedback**: [GitHub Issues](https://github.com/GMSSH/GMSSH/issues)
- **Security Reporting**: See [SECURITY.md](./SECURITY.md) or report privately via [GitHub Security Advisories](https://github.com/GMSSH/GMSSH/security/advisories).
- **License**: Developer SDKs, skeletons, and examples in this repository are licensed under [MIT](./LICENSE) (subdirectories with their own `LICENSE` files retain their respective terms).
- **Contributors**: **Claude** (Anthropic) · [@tian-sigons](https://github.com/tian-sigons)

If GMSSH makes managing Linux servers easier, consider giving it a Star ✨.

[![Star History Chart](https://api.star-history.com/chart?repos=GMSSH/GMSSH&type=date&legend=bottom-right)](https://www.star-history.com/?repos=GMSSH/GMSSH&type=date&legend=bottom-right)
