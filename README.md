<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:4f46e5,100:0ea5e9&height=220&section=header&text=AMIT%20MANDOVKAR%27S%20AD%20BLOCKER&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AND%20DEVICE%20OPTIMIZER%20%E2%9A%A1%20MEGA%20ULTIMATE%20EDITION&descAlignY=62&descSize=19" alt="Amit Mandovkar's Ad Blocker and Device Optimizer - Mega Ultimate Edition Banner"/>

<div align="center">

### Mega Ultimate Edition — Ad Blocker, DNS Sinkhole & Network Speed Booster for Termux (No Root)

> **Created & Maintained by [Amit Mandovkar](https://github.com/AmitMandovkar)** · Free to use · Source not published · Privacy-first design

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=4000&pause=1200&color=A78BFA&center=true&vCenter=true&width=620&height=50&lines=109+Public+Blocklist+Sources;15M%2B+Combined+Domains;Local+DNS+Sinkhole+on+Port+5300;HTTP+Proxy+on+Port+8888;1%2C600+Baked-in+First-Party+Ad+Domains;Auto-Start+Watchdog+-+No+Root+Needed" alt="Typing SVG" />
</p>

</div>

---

<a id="table-of-contents"></a>
## 📑 Table of Contents

Jump straight to any section:

| 🔰 Getting Started | ⚙️ Reference | 🔐 Trust & Legal |
| :--- | :--- | :--- |
| [🛡️ About This Project](#about) | [🎮 How To Use (Commands)](#commands) | [🔒 Privacy Policy](#privacy-policy) |
| [🌟 Overview](#overview) | [⚙️ Directory Structure & Configuration](#directory-structure) | [🙏 Third-Party Sources & Attribution](#third-party-sources--attribution) |
| [🧠 How It Works ](#how-it-works-plain-language) | [📦 Default Service Parameters](#default-service-parameters) | [⚠️ Disclaimer & Terms of Use](#disclaimer) |
| [✨ Core Features](#core-features) | [🌐 Upstream DNS Resolvers](#upstream-dns-resolvers-queried-over-dns-over-https) | [📄 License](#license) |
| [🚫 What It Blocks](#what-it-blocks) | [🧰 On-Device Commands](#commands) | [❓ Frequently Asked Questions](#frequently-asked-questions) |
| [📦 Installation](#installation) | | |

> 💡 **New here?** Start with [About](#about), then [Installation](#installation) — the whole setup takes about 2 minutes.

---

<a id="about"></a>
## 🛡️ About This Project

**Amit Mandovkar's Ad Blocker and Device Optimizer (Mega Ultimate Edition)** is a complete, no-root ad blocker and network optimizer built to run inside **Termux** on Android.

> 🚫 **Blocks Ads** &nbsp;|&nbsp; 👁️ **Blocks Trackers** &nbsp;|&nbsp; 🦠 **Blocks Malware** &nbsp;|&nbsp; 🚀 **Network Speed Boost**
> 🔓 **No Root Required** &nbsp;|&nbsp; 📦 **One-Package `.deb` Install** &nbsp;|&nbsp; 🇮🇳 **Made in India**

This tool does one job, and does it well: it sits quietly on your device, stops advertisements, trackers and malicious domains before they ever load, and keeps your browsing fast by answering DNS lookups locally. You install the package, point your phone at the local service once, and from that moment the internet is ad-free, tracker-free and noticeably cleaner — all without root, without a VPN, and without giving up your privacy.

It is designed to be **lightweight and dependable**: it uses very little memory, runs reliably on every Android device, keeps working in the background even when Termux is closed, and keeps protecting you through a built-in auto-start watchdog. Free, dependable, and built with a privacy-first philosophy.

> 📌 **What actually ships in this package**
> This is a **DNS-level hosts-style blocker plus an optional local HTTP forward proxy** — *not* a VPN and *not* an in-app content filter. It cannot decrypt HTTPS pages, so ads that are served from the *same domain* as the content you are watching (for example YouTube in-stream ads) cannot be removed this way. See the [Disclaimer](#disclaimer) for the full, honest list of limits.

---

<a id="overview"></a>
## 🌟 Overview

**Amit Mandovkar's Ad Blocker and Device Optimizer** (package name **`amit-fab`**, version **1.0**) is a lightweight, fast ad blocker and network speed booster made to run inside **Termux** on Android — **no root needed**.

After installation it runs a small set of local services on your device. You point your phone at them, and they quietly work in the background:

- **Blocks ads, popups, trackers, spyware, phishing and crypto-miners** before they load.
- **Answers DNS locally** with a high-capacity cache, so pages resolve faster and videos buffer less.
- **Stays alive in the background** through an auto-start watchdog, so your protection never silently stops.

It runs two local services side by side on your own device:

| Service | Address | Role |
| :--- | :--- | :--- |
| **Local DNS server** (ad-blocking sinkhole) | `127.0.0.1:5300` | Blocks bad domains, caches good answers, forwards the rest upstream |
| **HTTP / HTTPS forward proxy** (optional) | `127.0.0.1:8888` | Forward proxy for apps that support a Wi-Fi/APN proxy (CONNECT only on ports 443/563) |

```text
═══════════════════════════════════════════════════════════════════════
        🛡️  AMIT MANDOVKAR'S AD BLOCKER AND DEVICE OPTIMIZER
                      MEGA ULTIMATE EDITION ⚡
═══════════════════════════════════════════════════════════════════════
   📦 Package       : amit-fab 1.0  (installs as a .deb)
   🔌 DNS Service   : 127.0.0.1:5300   (ad-blocking sinkhole)
   🔌 Proxy Service : 127.0.0.1:8888   (optional forward proxy)
   🚫 Rule Sources  : 109 public blocklist URLs
   🧩 Combined Pool : 15M+ advertised domains (deduped on your device)
   🍪 Baked-in List : 1,600+ first-party ad & tracker domains
   🗄️ DNS Cache     : 50,000 entries · 2-hour TTL · 50 parallel workers
   🌐 Upstreams     : AdGuard · AdGuard Family · Quad9 · OpenDNS · CleanBrowsing
   🔄 Keep-alive    : Supervisor + 60-second health check + auto-start
═══════════════════════════════════════════════════════════════════════
   ⚡ Network Boost : TCP buffer / congestion-control tuning (root required)
   🧠 Memory-safe   : 64-bit hash index instead of a huge in-RAM string set
   📦 Install Path  : ~/AMIT_MANDOVKAR  (all files stay on your device)
═══════════════════════════════════════════════════════════════════════
```

---

<a id="how-it-works-plain-language"></a>
## 🧠 How It Works 

No coding knowledge needed — this is exactly what the tool does for you.

1. **You install the package once.** Install the `.deb` from the official GitHub repository (see [Installation](#installation)). The installer downloads the blocklists, builds your local domain database, sets up the DNS and proxy services, and registers the control commands.

2. **You point your phone to it.** In your phone's Wi-Fi or APN settings, set the **Proxy** to `127.0.0.1:8888` (or point DNS to `127.0.0.1:5300` on devices where you can change the local DNS). That single step routes your phone's traffic through the tool.

3. **It checks every website you visit.** Before a page loads, the phone asks the tool "may I open this domain?". The tool holds a huge, deduplicated list of known ad, tracker and malware domains. If the domain is on the list, the request is answered with a dead address and the ad simply never loads. If it is a normal site, it is resolved and allowed through — instantly.

4. **It makes things faster.** When you revisit a site you have already been to, the tool remembers the answer and returns it in a fraction of a second — no waiting. For new sites, it queries several fast upstream DNS providers and uses the quickest answer, so pages load faster and videos buffer less. The cache holds up to **50,000** answers for **2 hours**.

5. **It keeps running.** A built-in supervisor with a **60-second health check** and an auto-start hook (Termux:Boot + shell start-up) keeps the service alive. Even if Termux is closed, protection keeps running in the background.

6. **You stay in control.** You can check status, restart, stop, re-apply the speed boost, read the disclaimer and remove the tool at any time using the commands below. Nothing runs without your action, and removing it is one command.

That is the whole idea: one install, one setting to point your phone, and it quietly blocks junk and speeds up the internet in the background — no root, no hassle.

---

<a id="trust--verification"></a>
## ✅ Trust, Safety & Verification

Your safety and trust come first. Here is exactly what this package is — and what it is not.

### 🔍 Why you can trust it

- **Official, single source of truth.** The package is published only from the author's own GitHub repository: **[github.com/AmitMandovkar/amit-fab_1.0_all.deb](https://github.com/AmitMandovkar/amit-fab_1.0_all.deb.git)**. The install instructions below point to that repository and nothing else.
- **Everything is described here.** This README states plainly what the tool blocks, which ports it uses, which third-party lists it downloads, and what its limits are. There are no hidden features and no background "phone home" behaviour.
- **Local device only.** The DNS service and the proxy bind to `127.0.0.1` on your own device. They are not exposed to the outside world unless you deliberately forward the port yourself.
- **No spying.** No browsing history, query logs, device fingerprints or analytics are collected and sent anywhere. The only network traffic leaving your device is the normal DNS lookup sent to the public upstream resolver you are already using.
- **You stay in control.** Start, restart, stop, view logs, view the disclaimer and uninstall are all available as plain commands. Removing the tool is one command (`adblock-uninstall`).
- **Obfuscation is for protection, not concealment.** The packaged `.deb` protects the core engine with obfuscation to prevent unauthorised copying and tampering. It protects the author's work — it does **not** change what the tool does, and it does **not** hide any behaviour. The full behaviour is described in this README and in the on-device `adblock-disclaimer` output.

### 🧾 Honest, verifiable claims

| Claim | Status |
| :--- | :--- |
| "10000x speed" / "deep packet inspection" / "TLS content blocking" | ❌ **Not real.** These are cosmetic marketing labels only. The real effect is hosts-style DNS blocking plus an optional local forward proxy. |
| Blocks ads, trackers, malware, crypto-miners | ✅ True, at DNS level (see [What It Blocks](#what-it-blocks)). |
| 15M+ domains, 109 sources | ✅ The installer downloads **109** public list URLs whose combined, advertised pool is 15M+ entries; the **deduplicated** count on your device is shown by `adblock` after install. |
| No root required | ✅ True for blocking and proxying. The optional TCP tuning step needs root and is skipped safely without it. |
| Keeps running in the background | ✅ True — supervisor + health check + auto-start hooks. |

> ⚠️ **Do not judge this tool by the "10000x" label.** Judge it by what it actually does: a well-built, local, no-root DNS ad blocker that uses respected public blocklists and respects your privacy. That is the honest product, and it is the one this README documents.

---

<a id="core-features"></a>
## ✨ Core Features

### 🛡️ 1. Filtering & Protection
| Feature | Description |
| :--- | :--- |
| **Rule Sources** | **109** public blocklist URLs fetched at install time |
| **Combined Pool** | **15M+** advertised domains across all sources |
| **Baked-in Domains** | **1,600+** curated first-party ad & tracker domains for major platforms |
| **Ads Blocked** | Display ads, popups, video-ad servers, ad-delivery APIs |
| **Tracker Shield** | Blocks tracking from Android, Windows, Samsung, Xiaomi and Smart TVs |
| **Threat Defense** | Malware, phishing, scam, ransomware, fraud and command-and-control hosts |
| **Crypto Mining Block** | In-browser miners and rogue crypto endpoints |
| **Deduplication** | Every run sorts and de-duplicates the database so there are no wasted entries |

### ⚡ 2. Speed & Performance
| Component | Detail |
| :--- | :--- |
| **DNS Cache** | **50,000** entries, 2-hour TTL, least-recently-used eviction |
| **Concurrency** | **50** parallel workers for DNS queries |
| **Upstream DNS** | **5** resolvers over DNS-over-HTTPS — AdGuard, AdGuard Family, Quad9, OpenDNS, CleanBrowsing (Google/Cloudflare are intentionally **not** used) |
| **Memory-safe Index** | 64-bit hash index (~8 bytes per domain) instead of a multi-hundred-MB string set, so Android will not kill the service |
| **Network Boost** | TCP buffer sizing, Fast Open, congestion control (BBR/CUBIC), backlog tuning — applied only where the OS allows it (root) |
| **Zero-config Start** | Supervisor starts the DNS server, waits for readiness, then starts the optional proxy |

### 🧰 3. On-Device Commands
Full control right from Termux — see the [Commands](#commands) section below.

---

<a id="what-it-blocks"></a>
## 🚫 What It Blocks

| Category | What Gets Stopped |
| :--- | :--- |
| **Advertising** | Banner networks, ad brokers, tracking scripts, ad-delivery APIs |
| **Behavioural Tracking** | Analytics beacons, tracking pixels, session loggers, session-replay scripts |
| **Malicious Sites** | Malware, ransomware, credential-harvesting and scam portals |
| **OS Telemetry** | Background tracking from Android, Windows, iOS and OEM skins |
| **Smart TV / IoT Trackers** | Hidden telemetry on Samsung, Roku, LG, Sony, Xiaomi and Amazon Fire TV |
| **Mobile Spyware** | Ad network and spyware endpoints used by free apps |
| **Cryptojacking** | Unauthorised in-browser mining scripts |
| **Platform-Specific Ad Networks** | Dedicated domain sets for Google/Meta ad stacks and major ad SDKs baked into the installer |

---

<a id="installation"></a>
## 📦 Installation

All methods pull the package **directly from the author's official GitHub repository** and install it with the native `dpkg` package manager.

> 🔗 **Official repository:** **[https://github.com/AmitMandovkar/amit-fab_1.0_all.deb.git](https://github.com/AmitMandovkar/amit-fab_1.0_all.deb.git)**
>
> 📄 **Package file:** `amit-fab_1.0_all.deb` &nbsp;·&nbsp; 🏷️ **Package name:** `amit-fab` &nbsp;·&nbsp; 🔖 **Version:** `1.0`

### Method 1: One-Line Git Install (Recommended ⭐)
Installs dependencies, clones the repository, installs the `.deb`, and launches the tool:

```bash
pkg update -y && pkg install git python curl dnsutils -y && rm -rf amit-fab && git clone https://github.com/AmitMandovkar/amit-fab_1.0_all.deb.git amit-fab && cd amit-fab && dpkg -i ./amit-fab_1.0_all.deb && amit-fab
```

### Method 2: Direct Download (No Git Needed)
Downloads the `.deb` straight from GitHub with a fail-safe status check (`-f`), installs it, and opens the tool:

```bash
pkg update -y && pkg install curl python dnsutils -y && (curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-fab_1.0_all.deb/main/amit-fab_1.0_all.deb" -o amit-fab.deb || curl -f -sL "https://raw.githubusercontent.com/AmitMandovkar/amit-fab_1.0_all.deb/master/amit-fab_1.0_all.deb" -o amit-fab.deb) && dpkg -i ./amit-fab.deb && rm -f ./amit-fab.deb && amit-fab
```

### Method 3: Step-by-Step

```bash
# 1. Update Termux package repositories
pkg update -y

# 2. Install runtime dependencies
pkg install git python curl wget dnsutils -y

# 3. Clone the official GitHub repository
git clone https://github.com/AmitMandovkar/amit-fab_1.0_all.deb.git amit-fab

# 4. Go into the cloned folder
cd amit-fab

# 5. Install the package
dpkg -i ./amit-fab_1.0_all.deb

# 6. Open the tool directly
amit-fab
```

### Optional: installer-level dependencies
The installer also installs Termux packages it can use if present — `tinyproxy`, `privoxy`, `termux-services`, `bc`, `gawk`, `iproute2`, `procps` and `net-tools`. These are optional helpers; the core DNS sinkhole and the bundled Python HTTP proxy work without them.

---

<a id="commands"></a>
## 🎮 How To Use (Commands)

After installation the tool is controlled from Termux with simple commands. Open the status screen and it also prints the current state of every service.

```bash
adblock
```

The status screen shows the network-booster state, the number of blocked domains, whether the DNS server and HTTP proxy are listening, the cache settings, and the quick "how to use" steps.

| Command | What It Does |
| :--- | :--- |
| **`adblock`** | Full status screen (blocked domains, services, cache, booster) |
| **`adblock-status`** | Same as `adblock` |
| **`adblock-restart`** | Restart all services (also clears a stopped state) |
| **`adblock-stop`** | Stop all services and pause auto-start |
| **`adblock-speed`** | Re-apply the network speed-boost tuning |
| **`adblock-disclaimer`** | Show the Disclaimer, Credits and the full source-URL list |
| **`adblock-uninstall`** | Stop services and remove the tool, commands and auto-start entries |

### First-time setup

1. Run **`adblock`** and confirm the status screen shows **ALL SERVICES ACTIVE**.
2. In your phone's **Wi-Fi / APN settings**, set the **Proxy** to **`127.0.0.1:8888`**.
3. For devices that allow a local DNS override, point DNS to **`127.0.0.1:5300`**.
4. That is it — ads are blocked and resolution is cached locally.
5. If any real website ever stops working, remove the offending entry from the blocklist (or reinstall with a smaller source set) — you stay in full control.

### For full-device blocking (optional)
Android's **Private DNS** feature routes all apps through one provider. You can use a reputable filtering provider if you want device-wide blocking without a proxy:

```text
Android Settings → Network & Internet → Private DNS
→ "Private DNS provider hostname" → dns.adguard.com
```

> **Tip:** If you change the proxy port and the internet still shows "no internet", turn **Private DNS off**, confirm the internet works, then turn **Private DNS back on**.

---

<a id="directory-structure"></a>
## ⚙️ Directory Structure & Configuration

The tool keeps all of its files inside **`~/AMIT_MANDOVKAR/`** on your device:

```text
$HOME/AMIT_MANDOVKAR/
├── scripts/
│   ├── master_service.sh      # Supervisor: starts services, 60s health check, auto-heal
│   ├── dns_server.py          # Local ad-blocking DNS sinkhole (port 5300)
│   ├── http_proxy.py          # Local HTTP/HTTPS forward proxy (port 8888)
│   ├── network_booster.sh     # TCP tuning script (needs root to take effect)
│   └── show_status.sh         # The `adblock` status screen
├── config/
│   ├── blocked-domains.txt    # Your final, deduplicated blocklist database
│   ├── blocked-domains.idx    # Compact 64-bit hash index used by the DNS server
│   ├── sources.txt            # Every source URL fetched by the installer
│   ├── tinyproxy.conf         # Optional tinyproxy configuration
│   ├── privoxy.config         # Optional privoxy configuration
│   ├── disclaimer.txt         # Disclaimer shown by adblock-disclaimer
│   └── credits.txt            # Credits + full source list (auto-saved)
├── hosts/
│   ├── master_blocklist.txt   # Hosts-format copy of the database
│   └── temp_download.txt      # Raw download scratch file (removed after build)
├── logs/
│   ├── dns_server.log         # DNS service log
│   ├── master_service.log     # Supervisor log
│   ├── network_boost.log      # Speed-boost log
│   ├── tinyproxy.log          # Optional proxy log
│   └── privoxy.log            # Optional proxy log
├── backups/                   # Timestamped blocklist backups
├── cache/                     # Runtime cache directory
├── .dns.pid                   # DNS server process ID
├── .service.lock              # Supervisor lock (prevents duplicate supervisors)
├── .boost_status              # Last network-booster result
├── .stopped                   # Set by adblock-stop to pause auto-start
└── .installed                 # Install marker (blocks accidental re-install)
```

### Default service parameters

```text
DNS listen address : 127.0.0.1
DNS port           : 5300   (env override: AMIT_DNS_PORT)
Proxy port         : 8888   (env override: AMIT_PROXY_PORT)
Proxy CONNECT ports: 443, 563
DNS cache size     : 50,000 entries
DNS cache TTL      : 7200 seconds (2 hours)
DNS workers        : 50
Health check       : every 60 seconds
Wake lock          : OFF by default (opt in with AMIT_WAKE_LOCK=1, needs Termux:API)
```

### Upstream DNS resolvers (queried over DNS-over-HTTPS)

| Provider | DoH endpoint | UDP fallback IP |
| :--- | :--- | :--- |
| **AdGuard DNS** | `https://dns.adguard-dns.com/resolve` | `94.140.14.14` |
| **Quad9** | `https://dns.quad9.net/dns-query` | `9.9.9.9` |
| **OpenDNS (Cisco)** | `https://doh.opendns.com/dns-query` | `208.67.222.222` |
| **CleanBrowsing (Security)** | `https://doh.cleanbrowsing.org/doh/security-filter/` | `185.228.168.9` |
| **AdGuard Family DNS** | `https://dns-family.adguard-dns.com/resolve` | `94.140.14.15` |

> Google Public DNS (`8.8.8.8`) and Cloudflare DNS (`1.1.1.1`) are **intentionally not used** by this build.

---

<a id="privacy-policy"></a>
## 🔒 Privacy Policy

- **Local Processing:** All filtering happens on your own device inside Termux. Blocked domains never leave your phone.
- **Zero Data Collection:** No query history, IP addresses, device fingerprints or analytics are collected, stored on a server, or sent to the author.
- **Direct Upstream Queries:** Uncached lookups are sent straight to the standard public DNS-over-HTTPS resolvers listed above. No middleman sees your traffic.
- **Local logs only:** The service writes operational logs to `~/AMIT_MANDOVKAR/logs/`. These stay on your device, and you can delete them at any time. Logs may record queried or blocked domain names for troubleshooting — they are never uploaded.
- **No wake lock by default:** The tool does not hold the CPU awake unless you explicitly opt in with `AMIT_WAKE_LOCK=1`, so it does not drain your battery.

---

<a id="third-party-sources--attribution"></a>
## 🙏 Third-Party Sources & Attribution

**Amit Mandovkar's Ad Blocker and Device Optimizer** is an independent tool that **uses** public data from many community blocklists and DNS services. It does **not** create, own or relicense any of these lists. All domain lists and DNS infrastructure remain the property of their respective maintainers, and each list keeps its own licence and terms.

The installer fetches **109 source URLs**. The full machine-readable list is saved automatically to **`~/AMIT_MANDOVKAR/config/credits.txt`** and can be viewed any time with **`adblock-disclaimer`**.

### Blocklist projects (grouped by maintainer)

| # | Project / Maintainer | Source |
| :---: | :--- | :--- |
| 1 | **OISD** blocklists | `big.oisd.nl`, `small.oisd.nl`, `nsfw.oisd.nl` |
| 2 | **StevenBlack** unified hosts (all variants) | `github.com/StevenBlack/hosts` |
| 3 | **AdGuard** filters & SDNS filter | `github.com/AdguardTeam/AdguardFilters`, `adguardteam.github.io` |
| 4 | **GoodbyeAds** by jerryn70 | `github.com/jerryn70/GoodbyeAds` |
| 5 | **The Block List Project** | `github.com/blocklistproject/Lists` |
| 6 | **EasyList / EasyPrivacy / Fanboy** | `easylist.to`, `easylist-downloads.adblockplus.org`, `fanboy.co.nz`, `secure.fanboy.co.nz` |
| 7 | **developerdan** hosts lists | `www.github.developerdan.com/hosts` |
| 8 | **Perflyst** Pi-hole blocklists | `github.com/Perflyst/PiHoleBlocklist` |
| 9 | **r-a-y** mobile-hosts | `github.com/r-a-y/mobile-hosts` |
| 10 | **1Hosts (Lite)** | `o0.pages.dev/Lite/hosts.txt` |
| 11 | **anudeepND** blacklist | `github.com/anudeepND/blacklist` |
| 12 | **FadeMind** hosts.extras | `github.com/FadeMind/hosts.extras` |
| 13 | **WindowsSpyBlocker** by crazy-max | `github.com/crazy-max/WindowsSpyBlocker` |
| 14 | **kboghdady** YouTube ads for Pi-hole | `github.com/kboghdady/youTube_ads_4_pi-hole` |
| 15 | **uBlock Origin** uAssets filters | `github.com/uBlockOrigin/uAssets` |
| 16 | **jmdugan** blocklists | `github.com/jmdugan/blocklists` |
| 17 | **lightswitch05** hosts | `github.com/lightswitch05/hosts` |
| 18 | **Brave** adblock lists | `github.com/brave/adblock-lists` |
| 19 | **DandelionSprout** adfilt | `github.com/DandelionSprout/adfilt` |
| 20 | **Yhonay** antipopads | `github.com/Yhonay/antipopads` |
| 21 | **yokoffing** filterlists | `github.com/yokoffing/filterlists` |
| 22 | **d3ward** toolz | `github.com/d3ward/toolz` |
| 23 | **PolishFiltersTeam** KADhosts | `github.com/PolishFiltersTeam/KADhosts` |
| 24 | **AdAway** hosts | `adaway.org/hosts.txt` |
| 25 | **Peter Lowe's** ad server list | `pgl.yoyo.org/adservers` |
| 26 | **Dan Pollock's** hosts | `someonewhocares.org/hosts` |
| 27 | **MVPS HOSTS** | `winhelp2002.mvps.org/hosts.txt` |
| 28 | **Malware Filter** (URLhaus feed) | `malware-filter.gitlab.io`, data by **abuse.ch** (`urlhaus.abuse.ch`) |
| 29 | **The Big List of Hacked Malware Web Sites** by mitchellkrogza | `github.com/mitchellkrogza/The-Big-List-of-Hacked-Malware-Web-Sites` |
| 30 | **notracking** hosts-blocklists | `github.com/notracking/hosts-blocklists` |
| 31 | **Raw list hosting** | `raw.githubusercontent.com` (GitHub) |

### DNS resolvers used (third-party services)
AdGuard DNS · AdGuard Family DNS · Quad9 · Cisco OpenDNS · CleanBrowsing — queried over HTTPS. These providers are not affiliated with this project.

### Software & platforms used
- **Termux** (Android terminal environment) and Termux packages (`tinyproxy`, `privoxy`, `termux-services`, and others) — property of their respective maintainers.
- **Python 3** standard library (DNS server and proxy engine).
- **Bash** for the installer, supervisor and control commands.

> ⚖️ **Licensing note:** every blocklist above is downloaded at install time and remains under its own licence. If you reuse any list in your own project, check that project's page first. This tool only *consumes* the lists; it does not redistribute them under a new licence.

---

<a id="disclaimer"></a>
## ⚠️ Disclaimer & Terms of Use

This is the same text the tool prints when you run **`adblock-disclaimer`**.

**1. Purpose and acceptable use**
This software is provided for personal, educational and lawful network-management use on devices and networks **you own or are authorised to administer**. Use it only where you have permission to change DNS, proxy, application or network settings.

**2. No warranty**
This software is provided **"AS IS"**, without warranty of any kind, express or implied. No guarantee is made that it will block every ad, tracker, domain, application or website, improve speed, or work on every Android device, browser, network, ROM or Termux version.

**3. User responsibility**
You are solely responsible for checking the laws, workplace or school policies, network rules, application terms and website terms that apply to your use. The developer is not responsible for misuse, policy violations, service interruption, data loss or other damages arising from use or inability to use this software.

**4. Network and device effects**
Installation downloads third-party blocklists, installs Termux packages, creates files under `~/AMIT_MANDOVKAR`, changes local DNS or proxy behaviour, starts background services and configures auto-start. Some apps or websites may stop working, load incorrectly, fail to log in or behave differently when domains are blocked. If problems occur, disable the custom DNS/proxy settings or remove the configuration.

**5. Third-party lists and services**
Blocklists and DNS providers are third-party sources. Their content, availability, accuracy and policies may change without notice. They may over-block or under-block domains. Product and project names are used only for identification and do **not** imply affiliation or endorsement.

**6. Privacy and logs**
Blocking is handled locally where possible, but allowed-domain lookups may be sent to upstream DNS providers you configure or that this tool contacts. Local logs may record queried or blocked domain names and service events under `~/AMIT_MANDOVKAR/logs`. Protect your device and accounts, and delete logs when they are no longer needed.

**7. Security note**
Only install software from sources you trust, keep Termux and Android updated, and avoid exposing local proxy or DNS services to untrusted networks. A disclaimer does not replace legal advice; laws differ by country, state, network and organisation.

**8. Limitation of liability**
To the maximum extent permitted by applicable law, the developer shall not be liable for indirect, incidental, special, consequential or punitive damages, loss of data, loss of profits, downtime, or device, network, account or service issues connected with this software.

**9. Removal**
Run **`adblock-uninstall`** to stop the services and remove the tool's files, commands and auto-start entries. You may also manually turn off the custom DNS/proxy setting and delete `~/AMIT_MANDOVKAR`.

By installing, running the installer or continuing setup, you acknowledge that you have read this disclaimer and accept responsibility for your use of this software.

---

<a id="license"></a>
## 📄 License

**Free to use · Source code not published**

- ✅ **Free of charge** — anyone can download and use this tool at no cost.
- 🔒 **Source not published** — it is shared only as a compiled, obfuscated `.deb`. The source code is the author's private work and is **not** included in this repository.
- 🛡️ **Obfuscation is protective** — it exists to prevent copying and tampering with the author's work. It does not change what the tool does.
- 🚫 **Not permitted** — reverse-engineering, decompiling, rebranding, or reselling it as your own work.
- 📚 **Third-party content** — the blocklists and DNS services it uses belong to their maintainers and keep their own licences; nothing here re-licenses them. See [Third-Party Sources & Attribution](#third-party-sources--attribution).

```text
Copyright (c) 2026-2027 Amit Mandovkar

This software is free to use and free to share.

- Source code is NOT provided.

- Do not reverse-engineer, decompile, rebrand or resell it.

- Provided "AS IS", without warranty.
```

---

<a id="frequently-asked-questions"></a>
## ❓ Frequently Asked Questions

Answers to the questions people ask most often. Everything here matches what the installer and the running tool actually do.

---

**Q1. Does it need root on my Android phone?**
**A:** No. Blocking, caching and the local proxy all run entirely inside Termux on a normal port — no root required. Only the optional **network speed-boost** step (TCP buffer and congestion-control tuning) needs root, and the installer simply skips it safely if you are not rooted. Your ad blocking still works fully without it.

---

**Q2. What exactly does it block — and how?**
**A:** It works at the **DNS level**, in the same way a hosts file does. When your phone looks up a domain, the tool checks it against a large, deduplicated list of known ad, tracker, spyware, phishing, scam and crypto-mining domains. Blocked domains are answered with a dead address so the ad never loads; everything else is resolved normally. Because it is DNS-level, it cannot decrypt or rewrite HTTPS page content.

---

**Q3. Will it block YouTube in-stream / video ads?**
**A:** **No.** YouTube serves its ads from the same domain as the video itself, and DNS-level blocking cannot tell an ad request apart from a video request without breaking playback. This is a hard technical limit of every DNS blocker. The tool does block many display ads, banners, popups and tracking endpoints across the web — but not same-domain video ads.

---

**Q4. Is the code safe? Why is it obfuscated?**
**A:** The `.deb` protects the core engine with obfuscation to prevent unauthorised copying and tampering — it protects the author's work. It does **not** change what the tool does and does **not** hide any behaviour. Everything it does is described in this README and printed by the on-device **`adblock-disclaimer`** command. It runs **only on your device**, sends **no data anywhere**, and you can stop or remove it at any time.

---

**Q6. Does it collect or send my browsing data anywhere?**
**A:** No. Filtering happens on your device. There are no analytics, no account, no server and no "phone home" behaviour. The only traffic leaving your phone is the normal DNS lookup sent to the public upstream resolver you are already using (AdGuard, Quad9, OpenDNS or CleanBrowsing). Operational logs stay in `~/AMIT_MANDOVKAR/logs/` on your device and can be deleted at any time.

---

**Q7. Why only 5 DNS providers — and no Google / Cloudflare?**
**A:** This build deliberately uses **AdGuard, AdGuard Family, Quad9, OpenDNS and CleanBrowsing** over DNS-over-HTTPS. Google Public DNS (`8.8.8.8`) and Cloudflare DNS (`1.1.1.1`) are intentionally **not** used, in line with the project's privacy-first design.

---

**Q10. Will it drain my battery?**
**A:** No. The tool does **not** hold a wake lock by default, so the CPU is free to sleep. It only acts when a domain needs checking. If you want it to keep running aggressively in the background you can opt in with `AMIT_WAKE_LOCK=1` (requires Termux:API), but that is off by default to protect your battery.

---

**Q11. How do I see exactly which blocklists it uses?**
**A:** Run **`adblock-disclaimer`** in Termux. It prints the Disclaimer, the Credits, and the full list of **109 source URLs**. The same list is saved automatically to **`~/AMIT_MANDOVKAR/config/credits.txt`**.

---

**Q13. Is it legal to use?**
**A:** Yes — the tool is **free to use**: anyone can download and run it at no cost. The **source code is not published** (it ships only as a compiled, obfuscated `.deb`), so it is **free-to-use, not open source**. The **blocklists** it downloads belong to their respective maintainers and keep their own licences. Using an ad blocker is legal in most places, but you are responsible for checking the laws, workplace/school policies, network rules and website terms that apply to you — see the full [Disclaimer](#disclaimer).

---

**Q14. Where do I report a bug or a wrongly-blocked domain?**
**A:** Open an issue on the official repository: **[github.com/AmitMandovkar/amit-fab_1.0_all.deb/issues](https://github.com/AmitMandovkar/amit-fab_1.0_all.deb.git)**. Include the domain, the list you think it came from, and the output of `adblock`.

---

<div align="center">

<p align="center">
  <a href="https://github.com/AmitMandovkar/amit-fab_1.0_all.deb.git"><img src="https://img.shields.io/badge/GitHub-AmitMandovkar-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/></a>
  <img src="https://img.shields.io/badge/Package-amit--fab_1.0_all.deb-7c3aed?style=for-the-badge" alt="Package"/>
  <img src="https://img.shields.io/badge/Made_in-Madhya_Pradesh,_India-b59a64?style=for-the-badge" alt="Made in India"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/No_Root-Required-brightgreen?style=flat-square" alt="No Root Required"/>
  <img src="https://img.shields.io/badge/Privacy-First-4f46e5?style=flat-square" alt="Privacy First"/>
  <img src="https://img.shields.io/badge/No_Telemetry-0ea5e9?style=flat-square" alt="No Telemetry"/>
  <img src="https://img.shields.io/badge/109-Blocklist_Sources-a78bfa?style=flat-square" alt="109 Sources"/>
</p>

**Copyright © 2026–2027 Amit Mandovkar · Free to use · Source not published**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:4f46e5,100:7c3aed&height=140&section=footer&animation=fadeIn" alt="Footer"/>

</div>
