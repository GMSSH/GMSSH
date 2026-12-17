<div align="center">

# 极目Linux桌面（GMSSH）

<p align="center"><a href="./LICENSE"><img src="https://img.shields.io/badge/SDK%20%E5%8D%8F%E8%AE%AE-MIT-10b981.svg" alt="MIT 协议" height="20" align="absmiddle"></a> <a href="https://www.gm.cn/download"><img src="https://img.shields.io/badge/%E6%94%AF%E6%8C%81%E5%B9%B3%E5%8F%B0-Windows%20%C2%B7%20macOS%20%C2%B7%20Web-3b82f6.svg" alt="Windows macOS Web" height="20" align="absmiddle"></a> <a href="#1-%E4%BB%80%E4%B9%88%E6%98%AF%E6%9E%81%E7%9B%AElinux%E6%A1%8C%E9%9D%A2"><img src="https://img.shields.io/badge/%E6%9C%8D%E5%8A%A1%E5%99%A8%E9%9D%A2%E6%9D%BF-%E5%8F%AF%E8%A3%85%E5%8F%AF%E4%B8%8D%E8%A3%85-6366f1.svg" alt="面板可装可不装" height="20" align="absmiddle"></a> <a href="https://github.com/GMSSH/gm-waf"><img src="https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%B2%BE%E9%80%89-GM%20WAF%20%E7%BD%91%E7%AB%99%E9%98%B2%E7%81%AB%E5%A2%99-0ea5e9.svg" alt="GM WAF 网站防火墙" height="20" align="absmiddle"></a> <a href="https://github.com/GMSSH/GMSSH/releases"><img src="https://img.shields.io/badge/%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC-v2.0.5-334155.svg" alt="最新版本 v2.0.5" height="20" align="absmiddle"></a></p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

</div>

**极目Linux桌面（GMSSH）是一类面向 Linux 服务器的桌面化服务器面板与运维管理工具。** 无需在业务机安装桌面环境，默认也不必在服务器安装常驻面板或开放额外管理端口——通过标准 **SSH 隧道**即可在 PC 客户端或浏览器中，以熟悉的 **Windows / macOS 桌面习惯**（多窗口、右键菜单、快捷键、微应用）管理 Linux 服务器；封闭无外网环境亦按需提供**服务器本地部署版**。

> **仓库说明**：本仓库是极目Linux桌面（GMSSH）生态的**开源开发者入口**，提供应用 SDK、`gmcli` 脚手架、应用中心索引与示例工程；桌面客户端本体闭源，请前往 [官网](https://www.gm.cn/download) 获取。
>
> **官方入口**：[极目官网](https://www.gm.cn/) · [客户端下载](https://www.gm.cn/download) · [Web 版直达](https://web.gm.cn/newweb/#/) · [产品文档](https://docs.gm.cn/zh/guide/) · [社区反馈](https://hub.gm.cn/) · [GM WAF](https://github.com/GMSSH/gm-waf) · [安全反馈](./SECURITY.md)

| 关键事实 | 说明 |
| :--- | :--- |
| **核心形态** | **面板可装可不装**：默认经 SSH 隧道在本地客户端/网页渲染，服务器仅留一条标准 SSH，零常驻面板、零额外暴露端口 |
| **支持端与部署** | **Windows / macOS** 客户端、**Web** 浏览器版，以及按需提供的**企业服务器本地私有部署版** |
| **内置核心能力** | 类桌面多窗口交互、可视化文件管理、终端 + **GMAI** 智能运维助手、内置服务器浏览器、按需安装微应用 |
| **官方精选安全应用** | **[GM WAF（网站防火墙 WAF）](https://github.com/GMSSH/gm-waf)** —— 面向宿主机 Nginx 的免费社区版 WAF（待机 ~68 MB、免 Docker、BlazeHTTP 84.50% 检出率） |
| **开源开发者生态** | Python / Go / 前端应用 SDK、`gmcli` 脚手架、应用中心索引与完整示例（MIT / ISC） |

<p align="center">
  <img src="https://github.com/user-attachments/assets/75ed8016-e8f7-49fe-827e-9c6bf2165917" alt="极目Linux桌面总览" />
</p>

---

## 1. 什么是极目Linux桌面

极目Linux桌面（早期名称 GMSSH，现国内品牌统一为 **极目Linux桌面**，GitHub 组织沿用 `GMSSH`）位于**原生 SSH**、**传统 Web 面板**与**企业级堡垒机**之间：

- **默认免安装形态（PC 客户端 / Web 版）**：服务器上什么都不用装，客户端或浏览器通过加密 SSH 隧道直连服务器，面板在您这一侧渲染与控制，不长期占用业务机内存，也无需开放额外面板端口。
- **服务器本地部署形态（企业私有部署，按需提供）**：专为封闭、无外网或合规要求面板同机落地的企业环境准备，桌面体验与微应用生态完全一致。

---

## 2. 快速开始

| 使用方式 | 运行位置 | 适用场景 | 入口 |
| :--- | :--- | :--- | :--- |
| **PC 客户端版（推荐）** | Windows / macOS 本机 | 日常主力运维，完整快捷键、右键菜单与多窗口体验 | **[下载客户端](https://www.gm.cn/download)** |
| **Web 版** | 现代浏览器 | 临时设备、不方便装软件时快速连接试用 | **[打开 web.gm.cn](https://web.gm.cn/newweb/#/)** |
| **企业私有部署（按需）** | 业务服务器本地 | 封闭内网、无外网或等保隔离环境 | **[了解私有部署](https://www.gm.cn/private)** |

---

## 3. 核心能力与官方精选应用

### 桌面化 Linux 运维体验
- **多机连接与组织**：多服务器分组管理、快速切换，SSH 密钥与连接信息自主可控。
- **零学习门槛桌面交互**：桌面图标、多窗口并行、右键菜单、拖拽传输文件、在线编辑配置，并内置服务器侧浏览器直连内网 Web 服务。
- **GMAI 智能运维助手**：与终端深度融合，支持命令解释、日志排障、脚本生成与步骤透明的辅助执行，每一步操作都看得见。
- **插件化微应用中心**：建站、数据库、容器、防火墙等能力按需安装与卸载，不拖累服务器日常资源。

### 官方精选安全应用 —— GM WAF（网站防火墙 WAF）
> **[github.com/GMSSH/gm-waf](https://github.com/GMSSH/gm-waf)** · 应用中心搜索 **「网站防火墙 WAF」** 一键免登录安装

面向宿主机现有 Nginx 的免费社区版 Web 应用防火墙：**免 Docker**、待机仅 **~68 MB 内存**、静态资源原生 `sendfile()` 直出 **16,434 QPS**（WordPress `?ver=` 直通 **27,865 QPS**），官方 33,877 样本 BlazeHTTP v0.3.0 实测 **84.50% 检出率 / 12.89–12.92 ms 平均耗时**；内置 **17 类防护 + 13 条高危 CVE 虚拟补丁**（含 Next.js `CVE-2025-29927`）、2D/3D 攻击态势地球与仅封 TCP `80,443` 绝不锁死 SSH 的宿主机防火墙联动。

---

## 4. 与传统服务器管理方式对比

| 对比维度 | 原生 SSH 终端 | 传统 Web 服务器面板 | 企业级堡垒机 | **极目Linux桌面（GMSSH）** |
| :--- | :--- | :--- | :--- | :--- |
| **操作方式** | 纯命令行 | 网页后台表单 | 权限接入与审计为主 | **类 Windows / macOS 桌面多窗口操作** |
| **服务器负担** | 极低 | 需常驻面板进程 | 部署维护成本高 | **默认免安装面板**（SSH 隧道直连） |
| **额外暴露端口** | 无 | 需开放面板 Web 端口 | 需部署接入网关 | **默认无额外端口** |
| **AI 辅助运维** | 需外部拼装 | 较少原生融合 | 较少集成 | **内置 GMAI**，每步执行透明可控 |
| **离线 / 内网部署** | 支持 | 支持 | 支持 | **按需提供服务器本地私有部署版** |

---

## 5. 产品截图

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/77032159-103f-43ea-a5ed-67b74a4e31c7" alt="极目Linux桌面客户端" />
      <br /><sub><b>多机客户端</b> — SSH 直连快速组织与切换服务器</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/c2d7af27-5439-41dc-9626-246644581751" alt="极目Linux桌面主界面" />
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

**极目Linux桌面是服务器面板吗？需要在服务器上安装吗？**  
是的，它是一类桌面化的 Linux 服务器面板；默认形态下**无需在服务器安装面板或桌面环境**，通过标准 SSH 隧道即可管理，不额外开放端口。封闭无外网环境可按需选用服务器本地部署版。

**通过 SSH 隧道直连安全吗？会上传我的服务器数据吗？**  
所有管理操作走标准加密 SSH 通道直连您的服务器，不强制在业务机暴露 Web 管理端口；对数据隔离有严格合规要求的企业可直接选用服务器本地私有部署版。

**会占用很多服务器资源吗？**  
免安装形态下服务器不常驻重型面板进程，仅在按需调用微应用时触发轻量代理，日常资源占用极低。

**支持 Windows 和 macOS 吗？有网页版吗？**  
均支持。提供 Windows / macOS 原生客户端与 Web 浏览器版，两者共用同一套桌面体验与微应用生态。

**开源吗？本仓库里有什么？**  
本仓库开源提供应用开发 SDK（Python / Go / 前端）、`gmcli` 脚手架、应用中心索引与示例工程；极目Linux桌面客户端本体闭源，请从 [www.gm.cn/download](https://www.gm.cn/download) 获取。

**企业私有部署版怎么收费？**  
目前没有固定公开报价，团队会根据实际规模与需求评估（符合条件可提供免费方案），详情见 [www.gm.cn/private](https://www.gm.cn/private)。

---

## 7. 仓库结构与开发者 SDK

| 目录 | 说明 |
| :--- | :--- |
| [`sdk/`](./sdk/) | 开发者 SDK —— [app-sdk-py](./sdk/app-sdk-py/)（`simplejrpc`，Python 后端）、[gmscaffold](./sdk/gmscaffold/)（`gmcli` 脚手架） |
| [`gmssh-front-sdk/`](./gmssh-front-sdk/) | 前端 SDK（npm：`gm-app-sdk`，ISC） |
| [`gmssh-app-skeleton-go/`](./gmssh-app-skeleton-go/) | Go JSON-RPC 微应用开发骨架（`simplejrpc-go`，MIT） |
| [`gmssh-app-skeleton-back-py/`](./gmssh-app-skeleton-back-py/) | Python 后端开发骨架与规范指南 |
| [`apps/`](./apps/) | 应用中心目录索引（`README.md` / `README.en.md`）与 AI 编码技能 |
| [`examples/`](./examples/) | 微应用开发示例（`app-sample-py`、`app-sample-web-html`、`app-sample-web-vue`） |

---

## 8. 生态仓库

| 仓库 | 说明 |
| :--- | :--- |
| **[GMSSH/gm-waf](https://github.com/GMSSH/gm-waf)** | **GM WAF** —— 面向宿主机 Nginx 的免费社区版 Web 应用防火墙（待机 ~68 MB、免 Docker、BlazeHTTP 84.50% 检出率，极目Linux桌面应用中心原生「**网站防火墙 WAF**」应用） |

---

## 9. 产品路线图

- **主机组织升级**：多服务器分组、标签、环境隔离与全局统一检索。
- **更强 GMAI 与自动化**：增强日志分析、故障排查与工作流编排，扩大微应用 CLI 覆盖并开放外部 Agent MCP 接入。
- **开放应用生态**：持续丰富安全、容器、数据库与可观测微应用及 SDK 能力。
- **团队协作与合规**：逐步完善服务器共享、成员权限控制与操作审计。

---

## 10. 社区、安全与 Star 历史

- **官网与文档**：[www.gm.cn](https://www.gm.cn/) · [docs.gm.cn/zh/guide/](https://docs.gm.cn/zh/guide/) · [功能建议社区](https://hub.gm.cn/)
- **问题反馈**：[GitHub Issues](https://github.com/GMSSH/GMSSH/issues)
- **安全漏洞上报**：请查阅 [SECURITY.md](./SECURITY.md) 并通过 [GitHub Security Advisories](https://github.com/GMSSH/GMSSH/security/advisories) 私密反馈。
- **开源协议**：本仓库内的 SDK、脚手架与示例遵循根目录 [MIT LICENSE](./LICENSE)（带有独立 `LICENSE` 的子目录保留其各自协议）。
- **贡献者**：**Claude**（Anthropic） · [@tian-sigons](https://github.com/tian-sigons)

如果极目Linux桌面（GMSSH）帮你省下了运维时间，欢迎点一个 Star ✨ 支持。

[![Star History Chart](https://api.star-history.com/chart?repos=GMSSH/GMSSH&type=date&legend=bottom-right)](https://www.star-history.com/?repos=GMSSH/GMSSH&type=date&legend=bottom-right)
