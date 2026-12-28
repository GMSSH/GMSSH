<div align="center">

# GMSSH — 无需安装面板，SSH 直连桌面化运维

<p align="center"><a href="./LICENSE"><img src="https://img.shields.io/badge/SDK%20%E5%8D%8F%E8%AE%AE-MIT-10b981.svg" alt="MIT 协议" height="20" align="absmiddle"></a> <a href="https://www.gmssh.com/zh/download/"><img src="https://img.shields.io/badge/%E6%94%AF%E6%8C%81%E5%B9%B3%E5%8F%B0-Windows%20%C2%B7%20macOS%20%C2%B7%20Web-3b82f6.svg" alt="Windows macOS Web" height="20" align="absmiddle"></a> <a href="#1-%E4%BB%80%E4%B9%88%E6%98%AF-gmssh"><img src="https://img.shields.io/badge/%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%BE%A7-%E6%97%A0%E9%9C%80%E5%AE%89%E8%A3%85%E9%9D%A2%E6%9D%BF-6366f1.svg" alt="无需安装面板" height="20" align="absmiddle"></a> <a href="https://github.com/GMSSH/gm-waf"><img src="https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%B2%BE%E9%80%89-GM%20WAF%20%E7%BD%91%E7%AB%99%E9%98%B2%E7%81%AB%E5%A2%99-0ea5e9.svg" alt="GM WAF 网站防火墙" height="20" align="absmiddle"></a> <a href="https://github.com/GMSSH/gm-vm"><img src="https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%B2%BE%E9%80%89-GM%20VM%20%E8%99%9A%E6%8B%9F%E6%9C%BA%E7%AE%A1%E7%90%86%E5%99%A8-14b8a6.svg" alt="GM VM 虚拟机管理器" height="20" align="absmiddle"></a> <a href="https://discord.gg/ZwjKdRG8en"><img src="https://img.shields.io/badge/Discord-%E5%8A%A0%E5%85%A5%E7%A4%BE%E5%8C%BA-5865F2.svg?logo=discord&logoColor=white" alt="加入 GMSSH Discord" height="20" align="absmiddle"></a> <a href="https://www.gmssh.com/zh/changelog/"><img src="./docs/images/badge-latest.svg" alt="最新版本 v2.0.14" height="20" align="absmiddle"></a></p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

</div>

**GMSSH 是行业首创「无面板桌面化 Linux 运维」架构的服务器管理工具（2024 年立项研发，2025 年 6 月首次公开亮相）。** 业务服务器无需安装任何传统重型 Web 面板或桌面环境，也无需开放额外公网管理端口——通过标准 **SSH 内网隧道转发** 连接仅监听本机回环的轻量代理 `GA`，即可在 PC 客户端、官方 Web 版或**自建私有部署网页端**中，以熟悉的 **Windows / macOS 桌面习惯**与全应用 **CLI-First / GMAI** 能力管理 Linux 服务器。

> **仓库说明**：本仓库是 **GMSSH** 官方 GitHub 入口（版本发布、问题反馈、社区讨论及早期开源 SDK / 脚手架预览）。**GMSSH 开发者中心**与第三方应用提审上架通道**敬请期待**；桌面客户端本体闭源，请前往 [gmssh.com](https://www.gmssh.com/zh/download/) 获取。
>
> **官方入口**：[官网](https://www.gmssh.com/zh/) · [客户端下载](https://www.gmssh.com/zh/download/) · [Web 版直达](https://web.gmssh.com/newweb/) · [产品文档](https://docs.gmssh.com/zh/guide/) · [社区论坛](https://hub.gmssh.com/) · [Discord](https://discord.gg/ZwjKdRG8en) · [Telegram](https://t.me/gmssh_official) · [X](https://x.com/GMSSH_OpsTool) · [GM WAF](https://github.com/GMSSH/gm-waf) · [GM VM](https://github.com/GMSSH/gm-vm) · [安全反馈](./SECURITY.md)

| 关键事实 | 说明 |
| :--- | :--- |
| **核心架构** | **行业首创无面板 SSH 隧道架构（2024 研发 → 2025.06 公开亮相）**：加密 SSH 内网隧道转发至仅监听本机回环的轻量代理 **GA**，零重型面板、零额外公网端口 |
| **使用与部署方式** | **Windows / macOS** 客户端、官方 **Web** 网页版，以及**支持私有部署**（内网自建网页端经 SSH 隧道连接服务器） |
| **内置核心能力** | 类桌面多窗口交互、隧道高速文件传输与在线编辑、终端 + **GMAI**（原生调用全应用 **CLI-First** 接口）、内置服务器浏览器、按需微应用 |
| **官方精选安全应用** | **[GM WAF（网站防火墙 WAF）](https://github.com/GMSSH/gm-waf)** —— 面向宿主机 Nginx 的免费社区版 WAF（待机 ~71 MB / 压测峰值 160 MB、免 Docker、BlazeHTTP 86.93% 检出率 / 9.37 ms） |
| **官方精选虚拟化应用** | **[GM VM（虚拟机管理器）](https://github.com/GMSSH/gm-vm)** —— 面向现有 Linux 宿主机的免费社区版 KVM / libvirt 虚拟机管理器（纯 Go 零 CGO 约 5.4–5.8 MB、免 Docker、本机回环 noVNC、防失联网络护栏） |
| **开发者中心** | **敬请期待** —— 第三方插件提审与上架通道暂未开放（本仓库暂存早期 MIT / ISC 协议 SDK 与脚手架预览） |

<p align="center">
  <img src="https://github.com/user-attachments/assets/75ed8016-e8f7-49fe-827e-9c6bf2165917" alt="GMSSH 桌面总览" />
</p>

---

## 1. 什么是 GMSSH

**GMSSH** 位于**原生 SSH**、**传统 Web 面板**与**企业级堡垒机**之间。作为该形态的先行者（**2024 年启动架构研发，2025 年 6 月首次公开亮相**），GMSSH 将桌面化操作与 AI 运维带到了无面板 SSH 直连时代：

### 技术架构：SSH 内网隧道 + 轻量代理 `GA` + 全应用 CLI-First

<p align="center">
  <img src="./docs/images/architecture-zh.svg" alt="GMSSH 无面板 SSH 隧道与 CLI-First 架构图" width="100%" />
</p>

- **SSH 内网隧道转发 + 轻量本地代理 `GA`**：文件高速传输（非 SFTP）、交互终端、内置服务器浏览器与应用控制指令，均通过加密 SSH 内网隧道转发至仅监听本机回环地址的轻量代理 `GA`（类似 VS Code Remote-SSH 模式）——业务机无需安装传统重型 Web 面板，也不开放额外公网管理端口。
- **全应用 CLI-First，原生赋能 GMAI**：全线微应用（含 **GM WAF** 50+ 与 **GM VM** 60+ CLI 指令）统一升级为 CLI-First 架构，桌面图形界面与 **GMAI** 智能运维助手共用同一套命令行底座，操作全程透明、可审计。
- **支持私有部署（自建网页端经 SSH 连接服务器）**：支持将 GMSSH Web 端私有化部署在企业自有内网环境中，团队通过内网浏览器经 SSH 隧道连接管理多台 Linux 服务器，数据完全留在内网且同样免装传统面板。

---

## 2. 快速开始

| 使用方式 | 运行方式 | 适用场景 | 入口 |
| :--- | :--- | :--- | :--- |
| **PC 客户端版（推荐）** | Windows / macOS 本机客户端经 SSH 直连 | 日常主力运维，完整快捷键、右键菜单与多窗口体验 | **[下载客户端](https://www.gmssh.com/zh/download/)** |
| **Web 版** | 打开官方网页端经 SSH 连接服务器 | 临时设备、不方便装软件时快速连接试用 | **[打开 Web 版](https://web.gmssh.com/newweb/)** |
| **私有部署（支持自托管）** | 私有化部署 Web 端于企业内网，通过网页经 SSH 连接各服务器 | 封闭内网、离线环境、团队自托管与数据合规 | **[了解企业与私有部署](https://www.gmssh.com/zh/enterprise/)** |

---

## 3. 核心能力与官方精选应用

### 桌面化 Linux 运维体验
- **多机连接与组织**：多服务器分组管理、快速切换，SSH 密钥与连接信息自主可控。
- **零学习门槛桌面交互与高速传输**：桌面图标、多窗口并行、右键菜单、经 SSH 隧道实现高速文件传输（非 SFTP）与在线编辑，并内置服务器侧浏览器直连内网 Web 服务。
- **GMAI 与全应用 CLI-First 底座**：所有微应用（建站、数据库、容器、防火墙等）均提供标准 CLI 接口供 **GMAI** 原生调用，支持命令解释、日志排障与步骤透明的辅助执行，每一步操作都看得见。
- **按需微应用生态**：所需工具从应用中心按需安装与卸载，避免传统全家桶长期拖累服务器资源。

### 官方精选安全应用 —— GM WAF（网站防火墙 WAF）
> **[github.com/GMSSH/gm-waf](https://github.com/GMSSH/gm-waf)** · 应用中心搜索 **「网站防火墙 WAF」** 一键免登录安装

面向宿主机现有 Nginx 的免费社区版 Web 应用防火墙（`v0.4.0`）：**免 Docker**、待机仅 **~71 MB 内存**（全样本满载峰值仅 **160 MB**）、静态资源原生 `sendfile()` 直出 **66,551 QPS**（WordPress `?ver=` 直通 **65,210 QPS**、动态全量 **4,703 QPS**），官方 33,877 样本 BlazeHTTP v0.3.0 实测 **86.93% 检出率 / 9.37–9.38 ms 平均耗时 / 99.07% 准确率**；内置 **17 类防护 + 13 条高危 CVE 虚拟补丁**（含 Next.js `CVE-2025-29927`）、LLM 推理网关一键防误报、2D/3D 攻击态势地球与仅封 TCP `80,443` 绝不锁死 SSH 的宿主机防火墙联动。

### 官方精选虚拟化应用 —— GM VM（虚拟机管理器）
> **[github.com/GMSSH/gm-vm](https://github.com/GMSSH/gm-vm)** · 应用中心搜索 **「虚拟机管理器」** 一键安装

面向现有 Linux 服务器的免费社区版 KVM / libvirt 虚拟机管理器：无需清空重装整机系统、**免 Docker**、纯 Go 零 CGO 单二进制（压缩包约 **5.4–5.8 MB**，原生支持 `linux/amd64` 与 `linux/arm64`）。内置 3 步建机向导（Cloud-Init 快速初始化、Windows 10/11 自动挂载本地缓存 `virtio-win.iso` 与按架构匹配 UEFI/TPM、QCOW2/IMG/VMDK/VHDX 安全导入）、严格监听 `127.0.0.1` 的 noVNC 控制台、单口/端口段 DNAT 与防失联桥接护栏、独立 6 页签硬件管控窗口、存量 `virsh` 虚拟机无感接管与 60+ CLI 指令。

---

## 4. 与传统服务器管理方式对比

| 对比维度 | 原生 SSH 终端 | 传统 Web 服务器面板 | 企业级堡垒机 | **GMSSH** |
| :--- | :--- | :--- | :--- | :--- |
| **操作方式** | 纯命令行 | 网页后台表单 | 权限接入与审计为主 | **类 Windows / macOS 桌面多窗口操作** |
| **服务器负担** | 极低 | 需常驻面板进程 | 部署维护成本高 | **零重型面板**（SSH 隧道 + 本机回环轻量代理 `GA`） |
| **额外暴露端口** | 无 | 需开放面板 Web 端口 | 需部署接入网关 | **无额外公网端口** |
| **AI 辅助运维** | 需外部拼装 | 较少原生融合 | 较少集成 | **内置 GMAI**，原生调用全应用 CLI-First 接口 |
| **私有化 / 内网部署** | 支持 | 支持 | 支持 | **支持私有部署（内网网页经 SSH 连接）** |

---

## 5. 产品截图

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/77032159-103f-43ea-a5ed-67b74a4e31c7" alt="GMSSH 多机客户端" />
      <br /><sub><b>多机客户端</b> — SSH 直连快速组织与切换服务器</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/c2d7af27-5439-41dc-9626-246644581751" alt="GMSSH 桌面主界面" />
      <br /><sub><b>桌面工作台</b> — 类 Windows/macOS 多窗口与右键菜单</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/133623af-d9e3-479d-a4e4-1248a724f277" alt="可视化文件管理" />
      <br /><sub><b>文件管理</b> — 可视化目录浏览、拖拽传输与在线编辑</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/b44e125d-2f9e-4b98-8c12-aa38604ac8fe" alt="应用中心" />
      <br /><sub><b>应用中心</b> — 按需安装网站防火墙 WAF、Nginx、数据库等微应用</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/4f593feb-30a9-4a93-8f6b-8040ad548e03" alt="终端与 AI 协同" />
      <br /><sub><b>终端 + AI</b> — 命令解释、排错建议与终端并排协同</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/087cbfff-c461-49f9-90ab-b91f987fe349" alt="GMAI 智能体" />
      <br /><sub><b>GMAI 智能体</b> — 操作步骤全程可见、可控的智能运维</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="https://github.com/user-attachments/assets/87c82f8a-a0b4-45eb-a53d-40e2d327ac67" alt="内置服务器浏览器" width="70%" />
      <br /><sub><b>内置浏览器</b> — 经 SSH 隧道直接访问服务器内部 Web 服务</sub>
    </td>
  </tr>
</table>

---

## 6. 常见问题（FAQ）

**需要在被管理的 Linux 服务器上安装面板或桌面环境吗？**  
不需要。无论是 PC 客户端、官方 Web 版还是自建私有部署网页端，都通过加密 SSH 内网隧道与仅监听本机回环的轻量本地代理 `GA` 通信（无额外公网监听端口），业务服务器无需安装传统重型 Web 面板或桌面环境。

**通过 SSH 直连安全吗？会上传我的服务器数据吗？**  
所有管理操作走标准加密 SSH 通道直连您的服务器，不强制在业务机暴露 Web 管理端口；对内网隔离与自主可控有更高要求的团队，可直接采用私有部署方案，通过自建内网网页端经 SSH 连接服务器。

**会占用很多服务器资源吗？**  
目标服务器不常驻重型面板进程，仅在按需使用微应用时运行轻量组件，日常资源占用极低。

**支持 Windows 和 macOS 吗？有网页版吗？**  
均支持。提供 Windows / macOS 原生客户端与 Web 浏览器版，两者共用同一套桌面体验与微应用生态。

**开源吗？本仓库里有什么？**  
本仓库暂存早期开源 SDK / 脚手架预览（Python / Go / 前端）、示例工程，独立开源应用见 [GM WAF](https://github.com/GMSSH/gm-waf) 与 [GM VM](https://github.com/GMSSH/gm-vm)。**GMSSH 开发者中心**与第三方应用提审上架通道**敬请期待**；桌面客户端本体闭源，请从 [gmssh.com/zh/download/](https://www.gmssh.com/zh/download/) 获取。

**企业私有部署版怎么收费？**  
目前根据团队规模与部署需求提供定制方案，详情见 [gmssh.com/zh/enterprise/](https://www.gmssh.com/zh/enterprise/)。

---

## 7. 仓库结构与开发者中心（敬请期待）

> **开发者中心：敬请期待。** 第三方应用接入、审核与上架通道暂未对外开放。以下目录目前作为早期开源预览保留，待新版开发者中心就绪后统一开放。

| 目录 | 说明 |
| :--- | :--- |
| [`sdk/`](./sdk/) | 早期 SDK 预览 —— [app-sdk-py](./sdk/app-sdk-py/)（`simplejrpc`，Python 后端）、[gmscaffold](./sdk/gmscaffold/)（`gmcli` 脚手架） |
| [`gmssh-front-sdk/`](./gmssh-front-sdk/) | 早期前端 SDK 预览（npm：`gm-app-sdk`，ISC） |
| [`gmssh-app-skeleton-go/`](./gmssh-app-skeleton-go/) | Go JSON-RPC 微应用开发骨架（`simplejrpc-go`，MIT） |
| [`gmssh-app-skeleton-back-py/`](./gmssh-app-skeleton-back-py/) | Python 后端开发骨架与规范指南 |
| [`apps/`](./apps/) | 应用中心说明（`README.md` / `README.en.md`）与 AI 编码技能 |
| [`examples/`](./examples/) | 微应用开发示例（`app-sample-py`、`app-sample-web-html`、`app-sample-web-vue`） |

---

## 8. 生态仓库

| 仓库 | 说明 |
| :--- | :--- |
| **[GMSSH/gm-waf](https://github.com/GMSSH/gm-waf)** | **GM WAF** —— 面向宿主机 Nginx 的免费社区版 Web 应用防火墙（待机 ~71 MB / 峰值 160 MB、免 Docker、BlazeHTTP 86.93% 检出率 / 9.37 ms，GMSSH 应用中心原生「**网站防火墙 WAF**」应用） |
| **[GMSSH/gm-vm](https://github.com/GMSSH/gm-vm)** | **GM VM** —— 面向现有 Linux 宿主机的免费社区版 KVM / libvirt 虚拟机管理器（纯 Go 零 CGO 约 5.4–5.8 MB、`amd64` 与 `arm64`、免 Docker、本机回环 noVNC、防失联网络护栏，GMSSH 应用中心原生「**虚拟机管理器**」应用） |

---

## 9. 产品路线图

- **主机组织升级**：多服务器分组、标签、环境隔离与全局统一检索。
- **更强 GMAI 与自动化**：增强日志分析、故障排查与工作流编排，扩大微应用 CLI 覆盖并开放外部 Agent MCP 接入。
- **开发者中心（敬请期待）**：后续开放第三方微应用开发、审核与上架能力。
- **团队协作与合规**：逐步完善服务器共享、成员权限控制与操作审计。

---

## 10. 社区、安全与 Star 历史

- **官网与文档**：[www.gmssh.com/zh/](https://www.gmssh.com/zh/) · [docs.gmssh.com/zh/guide/](https://docs.gmssh.com/zh/guide/) · [社区论坛](https://hub.gmssh.com/)
- **实时交流群**：[Discord 社区](https://discord.gg/ZwjKdRG8en) · [Telegram 频道](https://t.me/gmssh_official) · [Telegram 讨论群](https://t.me/gmssh_community)
- **问题反馈**：[GitHub Issues](https://github.com/GMSSH/GMSSH/issues) · [GitHub Discussions](https://github.com/GMSSH/GMSSH/discussions)
- **安全漏洞上报**：请查阅 [SECURITY.md](./SECURITY.md) 并通过 [GitHub Security Advisories](https://github.com/GMSSH/GMSSH/security/advisories) 私密反馈。
- **开源协议**：本仓库内的 SDK 预览、脚手架与示例遵循根目录 [MIT LICENSE](./LICENSE)（带有独立 `LICENSE` 的子目录保留其各自协议）。
- **贡献者**：**Claude**（Anthropic） · [@tian-sigons](https://github.com/tian-sigons)

如果 GMSSH 帮你省下了运维时间，欢迎点一个 Star ✨ 支持。

[![Star History Chart](https://api.star-history.com/chart?repos=GMSSH/GMSSH&type=date&legend=bottom-right)](https://www.star-history.com/?repos=GMSSH/GMSSH&type=date&legend=bottom-right)
