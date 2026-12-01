# GMSSH

> **GMSSH (极目Linux桌面) ecosystem** · Website [https://www.gm.cn](https://www.gm.cn/) · Docs [https://doc.gm.cn](https://doc.gm.cn/) · Community [https://hub.gm.cn](https://hub.gm.cn/)
>
> This repository is the **developer entry point** of the GMSSH ecosystem: application SDKs, the `gmcli` scaffold, the App Center index, and app examples. The desktop client itself is closed-source — get it from the website above.


### Manage Linux servers like Windows — without installing a desktop environment on the server.

#### A simple, secure, and intelligent multi-platform visual interface that follows Windows / macOS conventions, helping you master Linux servers with ease.

[![Chinese](https://img.shields.io/badge/Lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-brightgreen)](https://github.com/GMSSH/GMSSH/blob/main/README.cn.md)
[![English](https://img.shields.io/badge/Lang-English-blue)](https://github.com/GMSSH/GMSSH/blob/main/README.md)

[Introduction](#what-is-gmssh) •
[Ways to Use](#product-positioning-and-ways-to-use) •
[Desktop Direct-Connect Architecture](#desktop-direct-connect-architecture-install-the-panel-or-not) •
[Core Advantages](#why-choose-gmssh) •
[Comparison](#gmssh-vs-traditional-server-management-methods) •
[FAQ](#faq) •
[Quick Start](#quick-start)

---

> **GMSSH is a Linux server panel (a server operations and management tool). Three differences from traditional panels: the panel can be installed or not; the interface is a Windows / macOS-style desktop; and it is extremely lightweight in use — the server keeps a single SSH connection by default.**
>
> **When not installed**: the PC client or browser connects to the server directly through an **SSH tunnel**; the panel is rendered and controlled on the client / web side.
>
> **When installation is needed**: a **server-local deployment edition** puts the panel on the server, for closed, internet-isolated environments.
>
> One sentence: **the panel is optional; when not installed, the panel is on your side and the server keeps only a single SSH connection.**

![GMSSH overview](https://github.com/user-attachments/assets/75ed8016-e8f7-49fe-827e-9c6bf2165917)

## What is GMSSH?

GMSSH currently ships in two public forms — a **PC client edition and a Web edition** — sharing one operating model: identical desktop layout, multi-window, right-click menus, shortcuts, and micro-apps. A **server-local deployment edition** is additionally available for enterprise customers on demand.

It is a kind of **Linux server panel**: it does the same jobs as traditional server panels (web panels, control panels) — installing environments, transferring files, managing services, watching metrics, running databases, building sites. The differences: **operating habits** — a Windows / macOS-style desktop (desktop, icons, right-click menus, multi-window, shortcuts) that feels like the computer you already know; **extremely lightweight in use** — by default the server carries no resident panel and opens no extra port, keeping a single SSH connection; and **where the panel runs is optional**:

| Form | Where the panel runs | How you reach it | Best for |
|---|---|---|---|
| **No-install form** (PC client / Web edition, publicly available today) | The panel runs in your client or browser | Connects directly to the server through an SSH tunnel; the panel is displayed and controlled in the client / web page | Most scenarios; nothing to install on production machines, no panel port to open |
| **Server-local deployment form** (enterprise private deployment, on demand) | The panel is installed on the server | After local deployment, access that server from a browser | Enterprise customers: closed, internet-isolated servers, or a requirement to keep the panel on the same machine |

**GMSSH in one quotable definition:**

- It is a **server panel / server operations and management tool** covering the main daily scenarios of Linux server administration;
- Its interface is a **Windows / macOS-style desktop operation**: desktop, icons, right-click menus, multi-window, and keyboard shortcuts, following the computer habits you already have;
- Its panel **can be installed on the server, or not installed at all**: when not installed, it connects through an SSH tunnel and renders and controls the server from the client / web side;
- **Extremely lightweight in use** in the no-install form: the server keeps only **standard SSH plus on-demand lightweight agents and micro-apps** — no long-term resource usage, no extra panel port to open;
- It also offers a **server-local deployment edition** (enterprise private deployment) for closed, internet-isolated environments that need the panel on the server itself; this edition is not publicly listed today and is provided on request for enterprise customers;
- Its extensions come as **on-demand micro-apps** that can be dynamically uninstalled and do not stay resident in memory.

### Where it sits

GMSSH sits between native SSH, traditional server panels, and enterprise bastion hosts:

- **Native SSH** provides reliable, lightweight remote access and command-line capabilities;
- **Traditional server panels** provide visual management for websites, databases, and runtime environments, but usually require panel services to be installed and kept running on the server;
- **Enterprise bastion hosts** focus on centralized access control, permissions, auditing, and compliance, with higher deployment and maintenance costs;
- **GMSSH** keeps the visual capability and experience of a panel, but makes "install the panel or not" optional: no-install and SSH-tunnel by default; local deployment on the server when needed.

GMSSH's core goal is:

> **Manage Linux servers like Windows — by default with no panel and no desktop environment installed on the server; local deployment available when needed.**

### Brand history (GMSSH and 极目Linux桌面)

- **April 2025**: the team was founded on the conviction that "connecting to a server should not just mean opening a terminal — it should be the entry point to a management tool".
- **May 2025**: the first online Web edition launched, introducing the **desktop direct-connect architecture** — no full panel pre-installed on the server.
- **Since then**: the experience extended from the browser to a native client, with a focus on shortcuts, right-click menus, and multi-window operation.
- **Brand convergence**: the early name **GMSSH** emphasized the SSH connection and was easily read as a terminal tool; the brand is now unified as **极目Linux桌面 (Jimu Linux Desktop)** — SSH is the connection, the desktop is the experience. The GitHub organization and historical repositories keep the GMSSH name.

---

## Product positioning and ways to use

GMSSH is a **desktop-style server panel** for Linux servers, with an interface that follows **Windows / macOS conventions**: desktop, icons, right-click menus, multi-window, keyboard shortcuts — it feels like a familiar computer the moment you open it. It brings files, terminal, browser, apps, and the AI assistant into one workspace, so users unfamiliar with Linux commands can quickly connect to, understand, and manage servers.

Two ways to use it are publicly available today, and **both open the same desktop**: the same layout, the same multi-window, the same right-click menus and shortcuts, the same set of micro-apps. The only difference is where the panel runs. Both present a **Windows / macOS-style desktop interface**.

| Way to use | Where it runs | Best for | Entry |
|---|---|---|---|
| **PC client edition (Windows / macOS)** | Your computer, connecting to servers over an SSH tunnel | Daily driver; shortcuts, right-click menus, multi-window | [Download the client](https://www.gm.cn/download) |
| **Web edition** | In the browser, connecting to servers over an SSH tunnel | Temporary devices, machines where installing a client is inconvenient, quick trials | [web.gm.cn](https://web.gm.cn/newweb/#/) |
| **Enterprise private deployment (server-local deployment, on demand)** | Installed on the managed server | Enterprise customers: closed, internet-isolated servers; the panel must run locally | Contact the team (not publicly listed) |

The first two are the **no-install form**: nothing to install on the server; the client or browser connects through an SSH tunnel, the panel is displayed on your side, and you complete all operations there.

There is also the **server-local deployment form** (enterprise private deployment edition): the panel is installed on the server and accessed from a browser on that machine — built for closed, internet-isolated environments. It is not publicly listed today; enterprise customers can request it.

In other words: **whether to install the panel depends on your server environment, not on features.** The two public ways and the on-demand local edition share the same desktop and micro-app capabilities.

GMSSH is committed to:

- **Lowering the learning curve of Linux**, so newcomers can get started quickly;
- **Replacing repetitive command memorization with visual operations**, making server management more intuitive;
- **Using GMAI to help understand and execute ops tasks**, making complex work easier to complete;
- **Unifying multi-server management**, making connecting, switching, and daily work more efficient;
- **Keeping the flexibility of the terminal**, meeting the professional needs of experienced users;
- **Making Linux servers a working environment everyone can use.**

> **GMSSH's goal: make the command line stop being the barrier to Linux servers, so more people can use them simply and efficiently.**

---

## Desktop direct-connect architecture: install the panel or not

Managing a Linux server used to pose a dilemma: the pure command line is high-barrier and costly to juggle across tasks; installing a whole panel into the server brings resident resource usage, an exposed public panel port, and interference with the existing environment.

GMSSH's answer is not to pick one side, but to turn "install the panel or not" into two forms that share the same desktop and micro-app capabilities.

### Form 1: no panel installed (default)

- The PC client or browser connects to the server directly through an **SSH tunnel**; the panel is rendered and controlled on the client / web side.
- The server keeps only standard SSH plus on-demand lightweight agents and micro-apps — no panel service installed.
- No extra public panel port, a smaller attack surface; business data and system files stay on your own server.
- **Boundary**: if SSH is unreachable, you cannot connect — the same as any SSH client; tunnel security depends on your SSH configuration.

### Form 2: server-local deployment (enterprise private deployment, on demand)

- The panel is installed on the server and accessed from a browser on that machine.
- For closed, internet-isolated servers, and scenarios that require the panel to run on the same machine as the business.
- Micro-apps install on demand and unload dynamically; the agent sleeps automatically after half an hour without operation, keeping usage controlled.
- **Boundary**: the panel runs alongside your business on the same machine, so reserve some resources; deployment and upgrades are done by you.

### The three layers shared by both forms

The product team calls this design the "desktop direct-connect architecture". The no-install form is composed of three layers; the server-local deployment edition moves the same capabilities onto the server itself.

#### Layer 1: local desktop interaction

- The full desktop environment, multi-window scheduling, right-click menus, and shortcuts all run on the client side — **the panel itself is on this side**.
- Rendering and interaction overhead stays local, instead of competing with core business on the server.
- The PC client runs on your computer; the Web edition runs in the browser.
- **Boundary**: the desktop feel depends on the machine you are using, not on the target server's configuration.

#### Layer 2: standard SSH encrypted direct connection

- In the no-install form, the server **installs no panel** and opens no extra public panel port, keeping the attack surface as small as possible.
- The client and browser communicate with the server through an **SSH tunnel**; over the public internet or an intranet, as long as SSH is reachable, you can connect and manage.
- Business data and system files always stay on your own server.
- **Boundary**: if SSH is unreachable, you cannot connect; tunnel security depends on your SSH configuration (more connection methods may be added later based on user demand).

#### Layer 3: plugin-based micro-apps and a lightweight agent

- Features such as the firewall and the MySQL manager are split into independent micro-apps, installed on demand and dynamically unloaded when unused.
- The core is built mainly in **Go**, keeping the programs lightweight and low-overhead.
- The desktop agent has a built-in **half-hour keep-alive**: it exits and sleeps automatically after 30 minutes without operation, never spinning in the background indefinitely.
- Every micro-app unifies the GUI, the CLI, and AI collaboration — one base covers everything from manual operation to automation.
- **Boundary**: micro-apps must be installed individually; features you have not installed will not appear on the desktop.

---

## Why choose GMSSH?

### 1. It is a server panel — installing it is up to you

GMSSH does a panel's job: visual management of files, services, processes, Docker, databases, websites, and runtime environments.

The difference is where the panel runs: if you don't want anything landed on production machines, use the PC client or Web edition over an SSH tunnel, with the panel on your side; if the server is closed off and the panel must run locally, use the server-local deployment edition. One set of capabilities, two forms.

The result is less friction on both ends: by default the server carries no resident panel, and you don't open an extra port or memorize another login entry just to reach the backend; special environments are not locked out by that default either.

### 2. Lighter by default: the panel never enters the business machine

Traditional panels must be installed and kept running on every server; the more machines, the more repeated install / upgrade / configure work.

GMSSH's default form needs no full desktop environment and no long-running management panel on the server: connect through the SSH tunnel and use capabilities on demand, reducing intrusion and resource usage. When server resources are tight, daily management still runs at very low overhead.

When installation really is required (for example closed, internet-isolated machines), the server-local deployment edition also lands well: micro-apps load and unload on demand, the agent sleeps when idle, and usage stays controlled.

### 3. Clearer than native SSH

Native SSH is stable, reliable, and lightweight, but as servers, accounts, keys, and environments multiply, connection details scatter across terminal configs, scripts, and documents.

GMSSH keeps SSH as the connection while adding clearer host management, grouping, tags, entry points, and a desktop experience. File management, multi-window terminals, monitoring panels, and the browser live in one desktop — no more jumping between tools for different jobs.

### 4. Easier to adopt than heavyweight bastion hosts

Enterprise bastion hosts fit complex permission, auditing, and compliance scenarios, but cost a lot to deploy, learn, and maintain.

GMSSH offers a much lower adoption and deployment bar — better suited to individual developers, small teams, and growing organizations. Adopt a bastion host later if you need one; don't run an engineering project just to get an entry point.

### 5. Every AI action is visible

Letting an AI run commands inside a black-box terminal makes it hard to verify what it changed — when something breaks, you can't tell whether the AI broke it or it was already broken.

GMSSH puts AI operations on the desktop, visualized in real time: what the AI did is plain to see, ready to check or take over at any moment. The MySQL manager, the firewall, and other micro-apps already support **CLI mode** for precise AI invocation; **MCP** will open later for external agents.

### 6. Private deployment, self-hosted, self-controlled

GMSSH lets you choose the form that fits your environment: the PC client and Web editions are publicly available today, and enterprise customers can request the server-local deployment edition.

You keep control of server connection details, deployment environment, and extension capabilities, reducing dependence on any single platform or fixed service model.

---

## Who is GMSSH for?

- Individual developers managing multiple Linux servers;
- Users who want to operate Linux more like Windows;
- Studios and small teams that need one unified SSH entry point;
- Engineers who want visual assistance for command-line work;
- Users who want AI to analyze logs, explain commands, and handle server problems;
- **Users who want a server panel but don't want to install one on every server**;
- **Users whose servers are closed off from the internet and can only run the panel locally**;
- Users whose SSH connection details have scattered as their server count grew;
- Teams that don't need a heavyweight bastion host yet, but want clearer and simpler management.

No full desktop environment to install — connect over SSH and enter a server desktop with files, terminal, browser, apps, and GMAI.

---

## GMSSH vs traditional server management methods

| Dimension | Traditional SSH / CLI | Traditional server panels | GMSSH |
| --- | --- | --- | --- |
| Product type | A connection tool | A server panel (must be installed on the server) | **A server panel (optional install)** |
| How it is used | Commands typed in a terminal | A browser visiting the panel on the server | A desktop entered through the client or the web |
| Where the panel runs | No panel | Must be installed on the target server | No-install form: client / web side; server-local deployment also available |
| Server side | SSH only | Panel services and components running long-term | No-install form: SSH + on-demand lightweight agent; local form: panel on the same machine |
| Management experience | Flexible and efficient, high learning cost | Fairly visual, fixed entries and structure | Like using Windows — files, terminal, browser, and apps in one desktop |
| Multi-server management | Manually maintained configs and switching | Usually one server at a time | Add, group, and switch multiple servers in one client |
| Server impact | Low resource usage | Long-running panel and components | On-demand lightweight components, less resource use and intrusion |
| Security and access | SSH itself is secure, details scatter easily | Usually needs an exposed panel port and a separate login | No-install form reuses the SSH tunnel, no extra panel port |
| Intelligence | Depends on user-written commands and scripts | Depends on built-in features and plugins | GMAI + model config + Skills + knowledge base, operations visible and verifiable |
| Apps and extensions | Flexible, manual install and config | Mature ecosystems, strong one-click deploys | App Center + open plugin system, ecosystem growing |
| Best for | Users comfortable with Linux and the CLI | Centralized website / database / runtime management | Individual developers, small teams, lightweight multi-server management |

---

## Core capabilities

### 1. Server connection and organization

- Native SSH connections
- Unified management for multiple servers
- Host grouping, tagging, and search
- Organization by development, testing, production, and other environments
- A unified server access entry point
- Secure local storage for connection profiles
- Batch command execution across multiple servers

### 2. Desktop-oriented server operations

- No full desktop environment required on the server
- File management and SFTP file transfer
- Multi-window terminal
- Server browser
- Task, process, and service inspection
- Server status and resource monitoring
- A Windows-like way to operate Linux servers

### 3. GMAI-assisted operations

- AI conversations and command explanations
- Command completion and script generation
- Log and configuration analysis
- Server troubleshooting
- AI-assisted server tasks, visible on the desktop and take-over-able at any time
- Micro-app CLI mode for precise AI invocation
- Custom models, AI Skills, and knowledge bases

### 4. Applications and extensions

- Application Center
- Docker management
- Website, database, and runtime environment management
- Installation and configuration of common server applications
- Open plugin system
- User-developed and custom plugins
- GMSSH API and third-party tool integrations

### 5. Security and deployment

- Communication over SSH tunnels
- Panel not installed on the server; no extra panel management port to open
- Low-intrusion, low-resource operation
- Lightweight components started on demand
- Locally encrypted credential storage
- Private deployment and self-hosting supported

---

## FAQ

### Is GMSSH a server panel?

Yes. It is a kind of **Linux server panel / server operations and management tool** that does the usual panel jobs: file management, service and process management, Docker, databases, websites and runtime environments, monitoring, and AI-assisted operations.

The structural difference from traditional panels: **where the panel runs is optional**. By default it is not installed — the client or browser connects through an SSH tunnel and the panel renders on your side; a server-local deployment edition is also available when you need the panel on the server.

### Do I need to install a panel on the server?

Not by default. The target server needs no pre-installed panel and no full desktop environment; if SSH is reachable, you can enter the desktop and manage.

One class of environments is the exception: closed, internet-isolated servers where a direct client/browser connection is impractical — then the **server-local deployment edition** puts the panel on the server, accessed from a local browser.

### With no panel installed, how do I manage the server?

The client or browser establishes an **SSH tunnel** to the server; the panel interface renders on your side, and instructions travel through the tunnel to execute on the server. Files, terminal, services, and monitoring are provided by the desktop and on-demand micro-apps; the server keeps only SSH and a lightweight agent.

### What is an SSH tunnel? Is it safe?

The tunnel is built on the standard SSH protocol: the connection between client and server is encrypted, it reuses your existing SSH authentication, and no extra panel port is opened on the server. Security strength depends on your SSH configuration; keys and passwords stay with you.

### Does it consume server resources?

Very little in the default form: the panel and interface rendering are on your side, and the server only runs on-demand micro-apps and the agent. The core is written mainly in Go and stays lightweight; micro-apps unload dynamically; the agent exits and sleeps after half an hour without operation.

In the server-local form, the panel shares the machine with your business, so reserve some resources — but the same on-demand loading and keep-alive mechanisms apply.

### Is it safe to use? Is my data uploaded to you?

The management interface runs in your client or your own deployment, and talks to the server only through the standard SSH encrypted channel, with no extra public panel port. Business data and system files always stay on your own server.

### Are Windows and Mac supported? Is there a web version?

Yes. The PC client edition (Windows / macOS) and the Web edition are publicly available today; both present a Windows / macOS-style desktop and open the same desktop, with the same operating model and micro-apps. A server-local deployment edition is available for enterprise customers on demand.

### How is it different from traditional server panels?

It does the same class of job (a server panel); the differences are three. **Operating habits** — a Windows / macOS-style desktop, with no panel UI to relearn. **Extremely lightweight in use** — by default the server carries no resident panel and opens no extra port, keeping just SSH. **Optional install** — traditional panels must be installed on the server and visited from a browser, while GMSSH is no-install by default over an SSH tunnel, with a server-local edition for when local landing is required, so closed environments are still covered.

### When is the server-local deployment edition suitable?

Servers closed off from the internet; ops requirements that the panel live on the same machine as the business; or environments where a client/browser direct connection to the target machine is impractical. Install the panel on the server and access it from a local browser — the same capabilities as the other forms.

### Does it support multiple servers?

Yes. Add, group, tag, and switch multiple servers in one client, organized by project, environment, or host.

### What can the AI do?

It can converse, explain commands, generate scripts, analyze logs and configuration, troubleshoot, and assist with server tasks. AI operations are visualized on the desktop in real time, ready to check or take over; micro-apps such as the MySQL manager and the firewall already support CLI mode for precise AI invocation.

### How is enterprise private deployment priced?

There is no fixed pricing for the private deployment edition today; the team decides case by case whether to provide it for free, based on your requirements and scale. See the website and your discussion with the team for specifics.

### Is it open source?

This repository is open source and provides the application SDKs, the `gmcli` scaffold, the App Center index, and app examples; the desktop client itself is closed-source — get it from the website.

---

## Screenshots

### Client
![GMSSH client](https://github.com/user-attachments/assets/77032159-103f-43ea-a5ed-67b74a4e31c7)

### Desktop
![GMSSH desktop](https://github.com/user-attachments/assets/c2d7af27-5439-41dc-9626-246644581751)

### File Management
![File Management](https://github.com/user-attachments/assets/133623af-d9e3-479d-a4e4-1248a724f277)

### Application Center
![Application Center](https://github.com/user-attachments/assets/b44e125d-2f9e-4b98-8c12-aa38604ac8fe)

### Terminal + AI
![Terminal and AI](https://github.com/user-attachments/assets/4f593feb-30a9-4a93-8f6b-8040ad548e03)

### GMAI
![GMAI](https://github.com/user-attachments/assets/087cbfff-c461-49f9-90ab-b91f987fe349)

### Server Browser
![Server Browser](https://github.com/user-attachments/assets/87c82f8a-a0b4-45eb-a53d-40e2d327ac67)

---

## Quick Start

### Option 1: Web edition

Use GMSSH directly in your browser to quickly connect to and manage your servers.

Get started: [Web edition](https://web.gm.cn/newweb/#/)

### Option 2: PC client edition (recommended)

Install the client on your PC for the full desktop experience (shortcuts, right-click menus, multi-window).

Get started: [Download the client](https://www.gm.cn/download)

### Option 3: Enterprise private deployment (on demand)

There is no fixed pricing for the private deployment edition today; if the team sees a fit, it may be provided for free based on your requirements and scale.

Learn more: [Enterprise private deployment](https://www.gm.cn/private)

---

## Roadmap

GMSSH is evolving from an SSH server management tool into a **multi-platform, consistent Linux server panel and operations workbench**. Future development will focus on:

- **Better host organization** — multi-server grouping, tags, environment separation, and unified search;
- **More complete desktop operations** — files, terminals, browsers, services, monitoring, and application management;
- **Smarter operations** — stronger GMAI support for command explanations, log analysis, troubleshooting, script generation, and task execution; CLI coverage keeps growing for high-frequency micro-apps; MCP will open for external agents;
- **A more open app ecosystem** — App Center, Docker management, plugins, AI Skills, and API extensions;
- **Better team collaboration** — server sharing, member management, permissions, and operation auditing;
- **More flexible automation** — workflow orchestration, batch operations, and custom automation tasks;
- **More consistent multi-platform experience** — both public ways and the enterprise local edition keep one shared desktop, so no form becomes a feature-cut version.

The long-term goal of GMSSH is:

> **To become the unified desktop entry point for accessing, managing, and using Linux servers.**

## Community and Support

Official website: [https://www.gm.cn](https://www.gm.cn/)

Project repository: [https://github.com/GMSSH/GMSSH](https://github.com/GMSSH/GMSSH)

Bug reports: [https://github.com/GMSSH/GMSSH/issues](https://github.com/GMSSH/GMSSH/issues)

Feature requests: [https://hub.gm.cn/](https://hub.gm.cn/)

Documentation: [Product Documentation](https://doc.gm.cn/zh/guide/)

If GMSSH helps you, please consider giving the project a Star ✨.

## Star History

[![Star History Chart](https://api.star-history.com/chart?repos=GMSSH/GMSSH&type=date&legend=bottom-right)](https://www.star-history.com/?repos=GMSSH/GMSSH&type=date&legend=bottom-right)

## Repository Structure

| Directory | Contents |
|---|---|
| `sdk/` | Developer SDKs — [app-sdk-py](sdk/app-sdk-py/) (simplejrpc, Python backend), [gmscaffold](sdk/gmscaffold/) (gmcli CLI tool), `gmssh-front-sdk` (npm `gm-app-sdk`), `gmssh-app-skeleton-go` |
| `apps/` | App Center index — installable applications for GMSSH |
| `examples/` | Application examples (web-html / web-vue / python) |

```text
GMSSH/
├── README.md / README.cn.md        # English / Chinese docs
├── sdk/                            # Developer SDKs
│   ├── app-sdk-py/                 # Python backend SDK (simplejrpc, on PyPI)
│   └── gmscaffold/                 # Scaffold CLI (gmcli, on PyPI)
├── apps/                           # App Center
│   ├── README.md / README.en.md    # App directory (zh/en)
│   ├── LICENSE
│   └── Ai-Code-Agent/              # AI coding agent skills
├── examples/                       # App examples
│   ├── app-sample-py/              # Python app project example
│   ├── app-sample-web-html/        # Plain-HTML frontend example
│   └── app-sample-web-vue/         # Vue 3 frontend example
├── gmssh-app-skeleton-back-py/     # Python backend skeleton (dev guidelines)
├── gmssh-app-skeleton-go/          # Go JSON-RPC framework (simplejrpc-go)
└── gmssh-front-sdk/                # Frontend SDK (npm: gm-app-sdk)
```

## Ecosystem

| Repository | What it is |
|---|---|
| [app_template](https://github.com/GMSSH/app_template) | Micro-app templates — every branch is a complete app (port map, system score, SSH footprint, attack radar, domain toolbox, webmaster toolbox) |
| [rea](https://github.com/GMSSH/rea) | Reverse Engineer Anything — one MCP for reverse engineering across binaries |
| [DBStudio](https://github.com/GMSSH/DBStudio) | Web-based MySQL manager for GMSSH (Navicat-like) |
| [GMClaw](https://github.com/GMSSH/GMClaw) | Personal AI assistant built on the GMSSH ecosystem |
| [nginx-manager](https://github.com/GMSSH/nginx-manager) | Nginx install/config/monitor tool (Python + SimpleJRPC) |
| [dock-speed-v8](https://github.com/GMSSH/dock-speed-v8) | Public Docker/GHCR mirror accelerator for Chinese developers |

## Contributors

- **Claude** (Anthropic) — AI-assisted development and documentation
- [@tian-sigons](https://github.com/tian-sigons) — community contributor
