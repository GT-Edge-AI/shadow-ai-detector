# Shadow AI Detector and Shadow AI Sensor: downloads

This repository holds downloads and install steps only. It contains no source code. It has two products, each with its own release:

- **Shadow AI Sensor 0.2.0** (network discovery, commercial use license required)
- **Shadow AI Detector 0.1.0** (on computers)

## Shadow AI Sensor 0.2.0 (preview)

A GT App that finds AI use on your network, before Shadow AI Detector goes on computers. It reads a mirror port or tap, capture files, DNS server logs and proxy logs, and reports metadata only (never message content) to your GT Edge AI Server.

**Commercial use license required.** No support included. For licenses or support: https://gtedge.ai

Get the files from the [Releases page](https://github.com/GT-Edge-AI/shadow-ai-detector/releases). Look for the release named "Shadow AI Sensor 0.2.0 (preview)" (tag sensor-0.2.0).

| For | File |
|---|---|
| Red Hat Enterprise Linux, Rocky Linux, AlmaLinux 9 | gtedge-shadow-ai-sensor-0.2.0-1.el9.noarch.rpm |
| Red Hat Enterprise Linux, Rocky Linux, AlmaLinux 10 | gtedge-shadow-ai-sensor-0.2.0-1.el10.noarch.rpm |
| Debian, Ubuntu 22.04 and 24.04 | gtedge-shadow-ai-sensor_0.2.0-1_all.deb |
| Container image (docker load) | gtedge-shadow-ai-sensor-0.2.0-oci.tar.gz |

Check each file against SHA256SUMS-sensor. Unsigned preview build.

---

# Shadow AI Detector

Downloads for **Shadow AI Detector**, a GT App from GT Edge AI. This repository holds downloads and install steps only. It contains no source code.

- Free download. Needs a GT Edge AI Server (https://gtedge.ai/downloads/). Includes 5 free commercial use licenses (free tier of the server).
- No support included. For support or more licenses, contact sales: https://gtedge.ai

## What it does

Shadow AI Detector (SHAID) helps you find local and unsanctioned AI on your network and on your computers. **It needs a GT Edge AI Server** ([gtedge.ai/downloads](https://gtedge.ai/downloads/)).

- **Local AI servers on your network.** Scan now from the dashboard or the command line (scheduled scans are opt-in). It looks for third-party local runtimes, LM Studio, llama.cpp, vLLM, LocalAI, Open WebUI, Jan, GPT4All, KoboldCpp, ComfyUI, Gradio and text-generation-webui, and lists their models where the server shows them. It uses TCP connects and read-only HTTP GET requests at a polite rate (25 per second by default). No passwords, no exploits, nothing is changed on other hosts. Only scan networks you own or are allowed to test.
- **Model flags.** Models are flagged by name as abliterated (safety training removed), uncensored, or from Chinese developers.
- **This computer.** AI apps that are running, local AI servers on this computer, and model files on disk (third-party local runtime caches, LM Studio, Hugging Face cache, GPT4All, Jan, llama.cpp, ComfyUI and others) with their size.
- **Model download repositories.** It watches this computer's connections to global model hubs, mirrors and their download CDNs (listed below), and to AI services. On Linux it also counts the data received and flags 100 MB or more in one minute as a large transfer. On Windows it also reads the DNS client cache. As an option it can act as a DNS forwarder so you can see the lookups of other devices on your network.
- **Local dashboard** at http://127.0.0.1:9190/ with CSV export. Findings go to the Shadow AI panel of your GT Edge AI Server (required), only to a server in this computer's world region.

## Current release: 0.1.0 (preview)

Get the files from the [Releases page](https://github.com/GT-Edge-AI/shadow-ai-detector/releases). Look for the release named "Shadow AI Detector 0.1.0 (preview)" (tag detector-0.1.0).

| For | File | Install |
|---|---|---|
| Windows x64 | shadow-ai-detector_0.1.0_windows_amd64.zip | Unzip, then double-click shadow-ai-detector.exe for the dashboard, or run install-service.cmd as Administrator to start it at boot. |
| Linux x86_64 (Debian, Ubuntu) | shadow-ai-detector_0.1.0_linux_amd64.deb | sudo apt install ./shadow-ai-detector_0.1.0_linux_amd64.deb |
| Linux arm64 (Debian, Ubuntu) | shadow-ai-detector_0.1.0_linux_arm64.deb | sudo apt install ./shadow-ai-detector_0.1.0_linux_arm64.deb |
| Linux x86_64 (RHEL, Rocky, AlmaLinux 9 and 10) | shadow-ai-detector-0.1.0-1.x86_64.rpm | sudo dnf install ./shadow-ai-detector-0.1.0-1.x86_64.rpm |
| Linux arm64 (RHEL, Rocky, AlmaLinux 9 and 10) | shadow-ai-detector-0.1.0-1.aarch64.rpm | sudo dnf install ./shadow-ai-detector-0.1.0-1.aarch64.rpm |
| Linux x86_64 (any distribution) | shadow-ai-detector_0.1.0_linux_amd64.tar.gz | tar xzf the file, then ./shadow-ai-detector dashboard (or sudo ./shadow-ai-detector service install) |
| Linux arm64 (any distribution) | shadow-ai-detector_0.1.0_linux_arm64.tar.gz | same as x86_64 |

## Commands

    shadow-ai-detector dashboard          # open the dashboard
    shadow-ai-detector scan               # scan this computer's subnets (each up to a /24)
    shadow-ai-detector scan --targets 192.168.1.0/24 --rate 20
    shadow-ai-detector host               # check this computer
    shadow-ai-detector service install    # run in the background (root or Administrator)
    shadow-ai-detector enroll --server https://your-gtedge-server --token-file token.txt --site office-1
    shadow-ai-detector test               # test the server connection
    shadow-ai-detector region             # data residency check

## A GT Edge AI Server is required

Shadow AI Detector (SHAID) always reports to a GT Edge AI Server. The server is where you view and manage findings, set policies and manage licenses. Get the server at https://gtedge.ai/downloads/. Until SHAID is connected, the dashboard shows "Connect to your GT Edge AI Server" and no checks run.

The server can be on your network or at a public internet address (for example behind a reverse proxy or Cloudflare).

### Register this computer (recommended)

Your administrator gives you the server's endpoint URL. The server's /enroll page shows it.

    sudo shadow-ai-detector register --server https://sad.example.com

Or open http://127.0.0.1:9190/ and select Register. The request comes from this computer. It sends the device name, operating system, app version, user name and world region. An administrator approves it on the server (Notifications > Endpoints waiting to be authenticated and authorized). After approval, SHAID gets its credential by itself and starts. If the request is declined, SHAID shows "Registration declined". Each approved computer uses one endpoint license on the server.

### Or set the server URL and token yourself

1. In the server console open **Shadow AI > Detector tokens** and create a token for this computer (or a group of computers).
2. Connect SHAID, using one of these:
   - Dashboard (first run): open http://127.0.0.1:9190/, enter the server URL and the token, then select Connect.
   - Command line (asks for the URL and token when you leave them out):

         sudo shadow-ai-detector enroll --server https://sad.example.com --token-file token.txt [--site office-1]
         echo "$TOKEN" | sudo shadow-ai-detector enroll --server https://sad.example.com --token-stdin
         sudo shadow-ai-detector test        # test the connection

   - Windows: run install-service.cmd as Administrator; it asks for the server URL and the token.
3. If the server certificate comes from your own CA, add --ca-file /path/to/ca.pem. For a self-signed certificate without a CA, add --pin-sha256 with the certificate's SHA-256.

The URL and token are saved in config.json, which only the owner can read (0600). The token is never written to logs.

Connection details:

- HTTPS by default, with normal certificate checks.
- Proxies: HTTPS_PROXY, HTTP_PROXY and NO_PROXY from the environment, or "proxy" in config.json.
- Batches are gzipped (up to 500 events per request).
- While the server is away, logs wait in an encrypted local queue (AES-256-GCM) and are retried with backoff (30 seconds up to 30 minutes).

## Data residency: logs stay in the host's world region

SHAID sends logs only to a GT Edge AI Server in the same world region as the host. The regions are US, Canada, EU/EEA, UK, Asia-Pacific, Middle East, Latin America and Africa.

- **Host region.** SHAID looks up the country of the host's public address in a bundled offline database (DB-IP Lite) and cross-checks it with the time zone and locale of the operating system. The public address comes from the server, so it is never trusted alone. An admin can pin the host region in config.json ("region": {"host": "EU"}).
- **Server region.** The server declares its region over HTTPS (/v1/region). SHAID checks that against the location of the server's address. If the server is behind Cloudflare or another anycast CDN, its address does not show where it is. In that case SHAID relies on the declared region plus the expected region the admin set for that server, and records this in the audit log.
- **Regional servers and travel.** The server pushes a list of regional GT Edge AI Servers, each with its own URL, token and region. SHAID picks the server for the host's current region and checks again when the host region changes, for example when a laptop travels. On the dashboard and in GT Edge Desktop you can switch servers, but only among the servers the server provided that pass the check for your current region. Logs are queued by the region where they were collected and only go to a server for that region. They are never moved to another region.
- **Enforce geofenced SHAID log collection.** This setting is set only on the GT Edge AI Server: globally, per group or site, or per detector. It is pushed with the detector's regular policy sync over the authenticated HTTPS connection and cached on the computer. SHAID shows it read-only, with "set by server <name>" and the last sync time.
  - **On** (the default, and what SHAID uses until it gets its first policy): logs go only to a server in the same region. If there isn't one, logs stay encrypted on the computer and an alert shows.
  - **Off:** if there is no server in the region, logs go to the default server. The audit log records this and the server flags the logs.
- **Mismatch or unknown region.** SHAID sends nothing and keeps the logs in the encrypted queue. It shows an alert on the dashboard and in GT Edge Desktop. It sends the server a short report with metadata only (regions, server names, status), never log contents. It checks again every 5 minutes (every 15 minutes after a match).
- **Audit.** Every check is written to region-audit.log in the state folder (/var/lib/shadow-ai-detector on Linux). Tokens are never written there.
- **Check it yourself:** run shadow-ai-detector region.

IP geolocation by DB-IP (https://db-ip.com), licensed under CC BY 4.0.

## Enforcement (set by your server)

Your GT Edge AI Server administrator chooses the mode for all detectors, for a group (site) or for one detector. This computer shows it read-only on the dashboard.

- **Off:** nothing is blocked. Detection and reporting keep running.
- **Monitor only** (the default for new organisations): detect and report, block nothing.
- **Block and alert:**
  - Blocks outside AI services and the model hubs in two ways: by DNS (a managed section of the hosts file) and by firewall.
  - Firewall on Linux: nftables, or iptables when nftables is missing. On Windows: Windows Firewall rules (WFP, through netsh).
  - Your organisation's GT servers are always allowed. So is the administrator's exception list.
  - Mixed-use sites such as GitHub, Kaggle, NVIDIA NGC and PyTorch downloads are never blocked. Model files from them are found by their content and quarantined instead.
  - Addresses on shared CDNs (Cloudflare, Fastly) are blocked by DNS only, so other sites on the same CDN keep working.
  - macOS blocking (pf) comes later. On macOS, Block and alert works as Monitor only.

See what Block and alert would change, without changing anything:

    shadow-ai-detector enforce --dry-run --mode block
    shadow-ai-detector enforce --dry-run --os windows --mode block

Model files are found by content, not by name: GGUF and GGML magic bytes, safetensors headers, PyTorch checkpoints, and ONNX. Model files inside zip and tar archives are found too. A model under another extension (for example ".mp4") is reported as hidden. In Block and alert, model files are moved to a root-only quarantine folder. Your administrator can give a one-time code to restore one: shadow-ai-detector quarantine restore ID --code CODE.

## Tamper protection

- **Heartbeat:** SHAID checks in at the interval your server sets. If it goes quiet, the server shows "SHAID not reporting".
- **Watchdog:**
  - On Linux, systemd restarts SHAID if it stops or hangs (Restart=always, WatchdogSec).
  - On Windows, a watchdog task checks every 5 minutes and restarts SHAID.
  - A stop, a crash and a watchdog restart are all reported.
- **Removal needs a one-time code from your administrator** while this computer is managed by a server. Example:

      sudo SAD_REMOVAL_CODE=<code> apt remove shadow-ai-detector

  Upgrades need no code. Attempts without a valid code are blocked and reported.
- **Sealed logs:** every log entry is signed with this computer's own key and chained to the one before it. The server flags missing, changed or replayed entries.
- **Checks:**
  - Firewall rules, hosts entries or DNS answers that block the GT server.
  - Changes to the SHAID program or its settings file made outside SHAID.
  - Clock changes.
- **Evasion signs:**
  - Personal VPN and proxy apps or tunnel interfaces.
  - DNS over HTTPS or TLS.
  - Virtual machines, WSL, and containers running AI tools.
  - Hidden or archived model files.

Every finding goes to your server's Notifications with a severity (info, low, medium, high, critical). It also appears in the local list. Findings follow the same data residency and queue rules as other logs.

### Limits

- An administrator (root) of this computer can still stop or remove SHAID. Tamper protection makes that visible to your organisation. It cannot make it impossible.
- A VPN, DNS over HTTPS, or a proxy can get around DNS and address blocking. SHAID reports these but cannot see inside them.
- USB drives and other removable media are detect-only. Model files on them are reported when SHAID scans the user folders.
- Phones and unmanaged devices cannot run SHAID. Block AI services for them at the network: your firewall, DNS filter or GT Edge gateway.
- Inside WSL and virtual machines, SHAID sees that they are running, plus AI tools in containers. It does not scan their file systems.

## Licenses

Endpoint licenses (seats) for SHAID and GT Edge Desktop are managed on your GT Edge AI Server. Without a license key the server runs the free tier, which includes 5 free commercial use licenses. When a computer connects and a seat is free, SHAID turns on by itself. Otherwise it waits and the server admin sees an alert.

## Model download repositories covered

| Repository | Vendor | Country | Risk | Host names (each also covers its subdomains) |
|---|---|---|---|---|
| Hugging Face | Hugging Face | US | medium | huggingface.co, hf.co |
| HF-Mirror and other Hugging Face mirrors | Community mirrors | CN | high | hf-mirror.com, aifasthub.com |
| Third-party local runtime registry | third-party | US | medium | ollama.com, ollama.ai, registry.ollama.ai, dd20bb891979d25aebc8bec07b2b3bbc.r2.cloudflarestorage.com |
| ModelScope | Alibaba | CN | high | modelscope.cn, modelscope.ai, modelscope.oss-cn-beijing.aliyuncs.com |
| Civitai | Civitai | US | high | civitai.com, civitai.green, civitai-delivery-worker-prod.5ac0637cfd0766c97916cefa3764fbdf.r2.cloudflarestorage.com |
| Kaggle Models | Google | US | medium | kaggle.com, tfhub.dev |
| NVIDIA® NGC catalog | NVIDIA | US | medium | ngc.nvidia.com, nvcr.io |
| GitHub release and LFS downloads | GitHub (Microsoft) | US | low | objects.githubusercontent.com, release-assets.githubusercontent.com, github-releases.githubusercontent.com, media.githubusercontent.com (weak signal) |
| LM Studio | Element Labs | US | medium | lmstudio.ai, lmstudio.org |
| GPT4All | Nomic AI | US | medium | gpt4all.io, gpt4all.nomic.ai |
| Jan | Menlo Research | SG | medium | jan.ai |
| Replicate file delivery | Replicate | US | medium | replicate.delivery |
| Baidu AI Studio and PaddleHub | Baidu | CN | high | aistudio.baidu.com, paddlehub.bj.bcebos.com, paddlenlp.bj.bcebos.com |
| WiseModel | WiseModel | CN | high | wisemodel.cn |
| OpenXLab | Shanghai AI Laboratory | CN | high | openxlab.org.cn |
| Gitee AI (MoArk) | OSChina | CN | high | ai.gitee.com, moark.com |
| OpenCSG | OpenCSG | CN | high | opencsg.com |
| Modelers (Huawei Ascend community) | Huawei | CN | high | modelers.cn |
| GitCode AI | CSDN | CN | high | ai.gitcode.com |
| LiblibAI | LiblibAI | CN | high | liblib.art |
| Meta Llama downloads | Meta | US | medium | llamameta.net |
| Mistral AI model downloads | Mistral AI | FR | medium | mistralcdn.com |
| PyTorch downloads | PyTorch Foundation | US | low | download.pytorch.org (weak signal) |

## License

GT Edge AI EULA. Free download. Includes 5 free commercial use licenses. No support included.
Contact sales for support or more licenses: https://gtedge.ai
