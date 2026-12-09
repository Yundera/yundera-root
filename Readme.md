# 🌐 Yundera: your own server online, in one click

**Yundera (by Aptero) is a managed Personal Cloud Server: your own server online, with Nextcloud, Immich, Jellyfin and 90+ open-source apps installed in one click on your own domain, with automatic HTTPS. No hardware, no setup, no maintenance. €19.99/month, 7-day free trial.**

<p align="center">
  <img src="https://yundera.com/web/image/2023-b9ca9f4c/image.png" width="800" alt="Yundera dashboard: one-click open-source apps on your own Personal Cloud Server" />
</p>

> **Open-source server, paid managed hosting.**
> Everything that runs on your server is open source (MIT / Apache-2.0), so you can inspect it, audit it, or run it yourself.
> The platform that provisions and operates your server is proprietary; that is what the subscription pays for. See [Licensing](#licensing).

**[Website](https://yundera.com) · [Pricing](https://yundera.com/pricing) · [Demo](https://app.yundera.com/demo) · [Docs](https://docusaurus-yunderateam.nsl.sh/docs/) · [Can Yundera access my data?](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access) · [NSL.SH](https://nsl.sh)**

[![Settings Center App](https://github.com/Yundera/settings-center-app/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/Yundera/settings-center-app/actions/workflows/docker-publish.yml)

This repository is the monorepo for the Yundera project. It lists the core components that make up the Yundera ecosystem.

---

## What is Yundera?

Yundera is the easy way to **self-host your own Google Drive, Google Photos and Netflix alternatives without buying or managing a server**. You get a **Personal Cloud Server (PCS)**: a server dedicated to you, already configured, on your own domain (`yourname.nsl.sh`) with automatic HTTPS. You install apps in one click from **Maison**, the PCS dashboard. Yundera handles the domain, security, routing, updates and maintenance.

What people use it for:
- **Your own Google Drive / Dropbox** with Nextcloud or Seafile
- **Your own Google Photos** with Immich: automatic phone photo backup
- **Your own Netflix** with Jellyfin, without buying a NAS
- **Your own password manager** with Vaultwarden
- **Replacing Microsoft Teams** with Nextcloud Talk, files and calendar
- Websites (WordPress, Ghost), business tools (Odoo), docs (Docmost, Outline), automation (n8n) and **self-hosted AI agents and MCP servers**

**Key features**
- 🚀 **One-click apps.** 90+ curated open-source apps, preconfigured with a login by default and kept up to date by our team and the community ([Creator Program](https://yundera.com)).
- 🌐 **Your own domain.** Every server gets `yourname.nsl.sh` with automatic HTTPS, powered by [NSL.SH](https://nsl.sh). Bring your own domain if you prefer.
- 🔐 **Your data stays on your server.** No data mining, no tracking, no ads. Leave at any time with everything.
- 🧾 **Verifiable.** Every privacy claim has an ID and a way to check it yourself, or with an AI assistant. See the [trust model](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access).
- 🛠️ **Built on Docker.** Run any app from the Docker ecosystem, not only the store.
- 💰 **One flat price.** €19.99/month for a dedicated server, no per-app or per-user fees. 7-day free trial.
- 🇪🇺 **European.** Made by Aptero SAS (France). Hosted on the provider you choose: Contabo (Germany, EU; the default today), Scaleway or another supported provider.

It removes the hardest parts of self-hosting: server setup, security configuration, app deployment, domain routing, and broken updates.

---

## Getting started

Yundera servers are delivered ready to use: no installation, no command line.

1. Create your server at [yundera.com](https://yundera.com) (7-day free trial)
2. Open Maison at `yourname.nsl.sh`
3. Install apps with one click

Want to look first? Open the [live demo](https://app.yundera.com/demo), or read the [Quick Start](https://docusaurus-yunderateam.nsl.sh/docs/guides/quick-start/).

**Prefer your own hardware?** Run the same open-source stack for free on a mini PC, Raspberry Pi, old laptop or VPS with [NSL.SH](https://nsl.sh). See [What hardware do I need?](https://docusaurus-yunderateam.nsl.sh/docs/faq/what-hardware-do-i-need/)

---

## Yundera compared with other self-hosting options

| | Hardware | Setup | Updates & maintenance | Open source | Price |
|---|---|---|---|---|---|
| **Yundera** | None: dedicated server at a hosting provider | One click | Done for you (can be turned off) | Server stack: yes · hosting platform: no | €19.99/month |
| **NSL.SH on your own machine** | Yours | Install yourself | You | Yes (MIT) | Free |
| **Umbrel / CasaOS / ZimaOS** | Yours (home server / NAS) | Install on your own box | You | Varies | Hardware cost |
| **YunoHost / Cloudron on a VPS** | Rented VPS | Install the platform yourself | Partly automated | YunoHost: yes · Cloudron: no | VPS (+ licence for Cloudron) |
| **PikaPods** | None | One click per app | Done for you | Apps: yes · platform: no | Per app |
| **VPS + Nextcloud AIO** | Rented VPS | One command + DNS | You | Yes | VPS |

**Choose another option if** you want to own the physical hardware (NSL.SH, Umbrel or ZimaOS at home), or you want to administer everything yourself (a VPS with YunoHost or Nextcloud AIO). **Choose Yundera if** you want your own server online, with your own domain and many apps, without managing it.

More: [Self-hosting with Yundera vs DIY](https://docusaurus-yunderateam.nsl.sh/docs/concepts/self-hosting-with-yundera/) · [NSL.SH vs YunoHost](https://docusaurus-yunderateam.nsl.sh/docs/concepts/nsl-sh-vs-yunohost/) · [Is Yundera real self-hosting?](https://docusaurus-yunderateam.nsl.sh/docs/faq/is-this-self-hosting/)

---

## Security & data ownership

**Short answer: in normal operation, Yundera cannot access your data. Every way in is visible to you and can be switched off. One hardware-level limit remains, and we state it plainly.** Full details, with a way to verify each claim: [Can Yundera access my data?](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access)

| | What is true | You control it? |
|---|---|---|
| **Where your data lives** | Apps, files, databases and passwords live under `/DATA/` on your PCS, never on Yundera servers. | — |
| **Team access (SSH)** | No standing access. Yundera's support key is installed only while you turn on **Support access**, and removed when you turn it off. Every login is recorded. | Yes: auth-console → Access |
| **Setup key** | The provisioning key is replaced during installation. Yundera does not keep it. | — |
| **Backups** | Nightly offsite backups, **encrypted on your PCS before upload**. The password stays on your PCS: Yundera stores the backup but cannot read it. Maison also keeps local backups of every app. | — |
| **Updates** | Nightly updates from our open-source repositories. They run with full rights, as on any managed server. | Yes: turn them off and update manually |
| **Yundera Login** | Optional single sign-on with your Yundera account. | Yes: use a Local Account only |
| **Traffic** | HTTPS everywhere; WireGuard-encrypted tunnel when your server has no public IP. | — |
| **Known limit: the disk** | Your PCS runs on a rented server (currently Contabo, Germany, EU). Whoever controls the hosting account could power it off and read the disk. There is **no full-disk encryption yet** (on our roadmap). Vaultwarden and Seafile encrypted libraries already encrypt their own data. If this matters to you, move your PCS to your own hardware. | Yes: [Migration](https://docusaurus-yunderateam.nsl.sh/docs/guides/migration/) |
| **Leaving** | Migration moves your whole PCS (domain, apps, data) to any Ubuntu server. The stack is open source and self-hostable. | Yes |
| **Law** | Operated by Aptero SAS, a French company, under GDPR. | — |

**Audit it with an AI assistant:** the [trust model page](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access#verify-it-with-an-ai-assistant) includes a ready-to-paste prompt that asks an assistant such as Claude Code to check claims C1 to C9 on your PCS and in this code, and list what still depends on trust.

**Reporting a vulnerability:** see [SECURITY.md](https://github.com/Yundera/.github/blob/main/SECURITY.md). Please don't open a public issue.

---

## FAQ

**What is Yundera?**
Yundera is a managed Personal Cloud Server by Aptero (France): your own server online, with open-source apps like Nextcloud, Immich and Jellyfin installed in one click on your own domain. It costs €19.99/month with a 7-day free trial.

**Is there a way to self-host my own Google Drive in one click?**
Yes. With Yundera you get a server with your own domain and install Nextcloud (or Seafile) in one click, with no hardware and no setup. If you have your own hardware, NSL.SH gives you the domain and HTTPS for free.

**Is Yundera open source?**
The server stack is. Everything that runs on your PCS (Maison, NSL.SH, AppShield, the App Store and the apps) is MIT or Apache-2.0. The hosting platform that creates and operates servers is proprietary. See [Licensing](#licensing).

**Is Yundera safe? Can Yundera access my data?**
In normal operation, no: there is no standing SSH access, support access is off unless you turn it on, and offsite backups are encrypted with a password that never leaves your PCS. The remaining limit is physical access to the rented disk, since there is no full-disk encryption yet. Every claim is verifiable: [trust model](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access).

**Is the server really mine?**
Your PCS is a server dedicated to you, with your domain, your apps and your data, and you can turn off every Yundera access. The physical hardware belongs to the hosting provider. To own the hardware, run the same stack on your own machine with NSL.SH.

**Where is my data stored?**
On your PCS, under `/DATA/`. For managed Yundera, that is a dedicated server currently at Contabo in Germany (EU). Nothing is stored on Yundera servers except your encrypted backup. [Details](https://docusaurus-yunderateam.nsl.sh/docs/faq/where-is-my-data/).

**Can I leave and take my data?**
Yes, at any time. Migration moves the whole PCS to any Ubuntu server, and the stack is open source.

**How much does Yundera cost?**
€19.99/month for a dedicated server, no per-app or per-user fees, with a 7-day free trial. Self-hosting with NSL.SH on your own hardware is free. [Pricing](https://yundera.com/pricing).

**How is this different from a VPS?**
On a VPS you install, secure, update and repair everything yourself. Yundera delivers the server preconfigured, with domain, HTTPS, logins and apps, and keeps it maintained.

**How is this different from Umbrel, CasaOS, PikaPods or Cloudron?**
Umbrel and CasaOS need your own hardware. PikaPods hosts individual apps; Yundera gives you a whole server where all your apps live together on your domain. Cloudron is software you install and administer on your own VPS; Yundera is delivered ready to use.

**Do I need technical skills?**
No. Apps install with one click. Advanced users can open a terminal or SSH in and customize everything.

---

## 🏗️ Architecture

Yundera is split into two tiers: shared Yundera infrastructure, and the Personal Cloud Server (PCS) that runs for each user. See also [How Yundera works](https://docusaurus-yunderateam.nsl.sh/docs/getting-started/how-it-works/) and [Inside NSL.SH](https://docusaurus-yunderateam.nsl.sh/docs/concepts/how-nsl-sh-works/).

![Yundera architecture: Yundera server tier and Personal Cloud Server tier](doc/architecture/architecture-diagram/yundera-arch.png)

### 🖥️ Yundera Server tier
*Runs on Yundera's cloud infrastructure.*

| Component | Path | Role |
|---|---|---|
| **NSL.SH backend** | [`packages/nsl.sh`](./packages/nsl.sh) | Domain management API, Firebase auth, libp2p signature verification |
| **NSL.SH gateway** | [`packages/nsl.sh`](./packages/nsl.sh) | SSL termination and dynamic domain resolution (OpenResty + Lua) |
| **pcs-orchestrator** | [`packages/pcs-orchestrator`](./packages/pcs-orchestrator) | PCS VM lifecycle (create / reboot / delete) over SSH + Proxmox |
| **proxmox-middleware** | [`packages/proxmox-middleware`](./packages/proxmox-middleware) | FastAPI abstraction over the Proxmox cluster API |
| **demo** | [`packages/demo`](./packages/demo) | Scheduled cleanup and re-provisioning of demo PCS instances |
| **yundera-smtp-handler** | [`packages/yundera-smtp-handler`](./packages/yundera-smtp-handler) | Container that handles outbound SMTP for Yundera services |
| **web3/soroban** | [`packages/web3/soroban`](./packages/web3/soroban) | Stellar/Soroban smart contracts + Astro frontend for on-chain payments |

### 🏠 Personal Cloud Server (PCS) tier
*Deployed onto every user's PCS.*

| Component | Path | Role |
|---|---|---|
| **NSL.SH** (local) | [`packages/nsl.sh`](./packages/nsl.sh) | Local SSL termination, domain routing, WireGuard tunnels |
| **Maison** | [NSL-SH/Maison](https://github.com/NSL-SH/Maison) | PCS dashboard and app manager, compatible with CasaOS-format app stores |
| **AppShield** | [NSL-SH/AppShield](https://github.com/NSL-SH/AppShield) | Authentication sidecar: SSO, password or token login for every app |
| **settings-center-app** | [`packages/settings-center-app`](./packages/settings-center-app) | Admin panel shipped inside each PCS (SSH, Docker Compose, health checks) |
| **template-root** | [`packages/template-root`](./packages/template-root) | VM template init scripts and Compose templates |

Most `packages/*` entries are independent git submodules: clone with `--recursive`, and see [CLAUDE.md](./CLAUDE.md) for the submodule workflow and per-package build commands.

> **Submodule pointers here are bookmarks, not releases.** This repository only lists the projects
> to clone; a submodule pointer that lags its repository's `main` (or a tag) is expected and harmless.
> Nothing ships from these pointers: each component is released from its own repository, so after
> committing in a submodule there is no need to bump it here. `git submodule update --remote` brings
> every checkout to its upstream tip.

### NSL.SH: use it without Yundera

[NSL.SH](https://nsl.sh) ([GitHub](https://github.com/NSL-SH)) is the free, open-source (MIT) networking layer behind Yundera. It gives any self-hosted Docker app a public subdomain (`app-yourname.nsl.sh`) with automatic HTTPS, **without a public IP, port forwarding or manual DNS and certificates**. It works on your own home server, NAS or VPS. Your data stays on your machine: traffic goes direct when your machine is reachable, or through a WireGuard tunnel behind CGNAT.

---

## Licensing

This root repository (scripts, configuration, documentation) is licensed under the [MIT License](./LICENSE).
Each package is a separate repository with its own license:

| Package | Tier | License |
|---|---|---|
| [NSL.SH](https://github.com/NSL-SH) (mesh router, backend, agent) | Server + PCS | MIT |
| [Maison](https://github.com/NSL-SH/Maison) | PCS | MIT |
| [AppShield](https://github.com/NSL-SH/AppShield) | PCS | MIT |
| [AppStore](https://github.com/Yundera/AppStore) | PCS | Apache-2.0 |
| [template-root](https://github.com/Yundera/template-root) | PCS | MIT |
| [settings-center-app](https://github.com/Yundera/settings-center-app) | PCS | MIT |
| pcs-orchestrator | Server | Proprietary |
| proxmox-middleware | Server | Proprietary |
| demo, yundera-smtp-handler, web3/soroban | Server | Proprietary |

**In short:** open-source server, paid managed hosting. Everything that runs on your Personal Cloud Server is open source. The platform that provisions and operates servers for Yundera customers is proprietary; that is what the subscription pays for.

---

## Philosophy

We believe that:
- Open-source tools should be accessible to everyone
- Data sovereignty matters more in the age of AI
- Simplicity beats complexity
- Trust should be verifiable, not assumed

**What if anyone could own a server as easily as using a cloud service, without giving up their data?** That is the question Yundera started with.

---

## Community & contributing

- ⭐ Star the repository
- 🧩 Add or maintain an app: [Contributing to the Yundera App Store](https://docusaurus-yunderateam.nsl.sh/docs/developer-guide/overview/) and the [AppStore CONTRIBUTING.md](https://github.com/Yundera/AppStore/blob/main/CONTRIBUTING.md)
- 🐛 Report bugs and suggest features in the Issues of any of our repositories
- 🇫🇷 Join our monthly self-hosting meetups in Paris, co-organised with [Electrocycle](https://electrocycle.co/)

**Learn more:** [Website](https://yundera.com) · [Docs](https://docusaurus-yunderateam.nsl.sh/docs/) · [NSL.SH](https://nsl.sh) · [Roadmap](https://yundera.com/roadmap) · [Infrastructure docs](./doc)

Yundera is made by [Aptero SAS](https://docusaurus-yunderateam.nsl.sh/docs/about/company/), a French deep-tech company in Paris and Seoul.
