<!-- ═══════════════════════════════════════════════════════════════════
     vishwak@flipper01 — profile README
     edit assets/terminal.svg (or regenerate it) to change the hero card
     ═══════════════════════════════════════════════════════════════════ -->

<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="vishwak@flipper01 neofetch — cybersecurity, embedded systems and AI/ML" />
</p>

### `~$ ps aux --sort=-passion | grep builds`

| PID | TTY | STAT | PROCESS | WHAT IT DOES |
|:---:|:---:|:---:|:---|:---|
| `0x01` | `hw` | 🟡 `BUILD` | **Flipper01** | My own Flipper Zero + One: an RPi5 cyberdeck running a custom Linux OS, with an RP2040 BadUSB and an ESP32-S3 Wi-Fi/BLE node |
| `0x02` | `sec` | 🟡 `BUILD` | **edge_defender** | RPi5 edge WIDS: detects 802.11 deauth/evil-twin attacks and LAN SMB scans, with an ARP kill switch and a Flask dashboard |
| `0x03` | `sec` | 🟢 `RUN` | [**ebpf-rootkit-anomaly-detector**](https://github.com/VishwakSai1805/ebpf-rootkit-anomaly-detector) | Kernel-level rootkit anomaly detection with eBPF |
| `0x04` | `sec` | 🟢 `RUN` | [**Adaptive-Ransomware-Detection-System**](https://github.com/VishwakSai1805/Adaptive-Ransomware-Detection-System) | Adaptive, behaviour-based ransomware detection |
| `0x05` | `sec` | 🟢 `RUN` | [**Aegis**](https://github.com/VishwakSai1805/Aegis) | Agentic AI home-network IoT security: honeypots + dynamic risk profiling · *eRaksha Hackathon 2026* |
| `0x06` | `ai` | 🟡 `BUILD` | **Aegis-Voice** | Offline edge-AI vishing defender for elderly users: Pi5 + Bluetooth HFP → VAD → Whisper.cpp → local LLM |
| `0x07` | `ai` | 🔬 `RSRCH` | **Agentic GraphRAG** | Multi-agent, multi-evidence GraphRAG that reduces hallucinations in medical QA (FAISS + BM25 + Neo4j) |
| `0x08` | `ai` | 🟢 `RUN` | **EchoLens** | Fully offline meeting copilot: hotkey → faster-whisper + Ollama vision → markdown overlay |
| `0x09` | `sys` | 🟢 `RUN` | **Revenant** | Phone → laptop control plane: remote power + locked-screen login over a Supabase relay |
| `0x0A` | `ai` | ✅ `DONE` | [**credit-risk-ai**](https://github.com/VishwakSai1805/credit-risk-ai) · [**Enterprise-Credit-AI**](https://github.com/VishwakSai1805/Enterprise-Credit-AI) | ML credit-risk scoring |
| `0x0B` | `hw` | ✅ `DONE` | **uGameBox 4-in-1** | 8051 game console: Reflex, LED Pong, Balance, Sequence (team build) |
| `0x0C` | `hw` | 🟡 `BUILD` | **Cyber-Identity** | A PCB business card: ENIG traces, NFC, SMD LEDs, designed in KiCad |

### `~$ nmap -sV --top-skills vishwak.local`

```diff
Starting Nmap 7.95 ( https://nmap.org )
Nmap scan report for vishwak.local (127.0.0.1) — host is up, caffeinated.

PORT       STATE     SERVICE        VERSION
+ 22/tcp   open      offsec         802.11 attacks/defense · eBPF · ransomware · honeypots · vishing
+ 80/tcp   open      embedded       RPi5 · RP2040 · ESP32-S3 · 8051 · KiCad · GPIO/SPI/I²C
+ 443/tcp  open      ai-ml          agentic RAG · multi-agent · whisper · ollama · edge inference
+ 8080/tcp open      dev            python · c/c++ · flutter · react · flask · supabase
+ 31337/tcp open     os             arch linux · kali linux · systemd · bash
- 1337/tcp filtered  green-squares  not a metric I optimise for

Service detection performed. 1 host up, 0 excuses.
```

### `~$ tail -f /var/log/now.log`

```ini
[building]  Flipper01 — custom 1S→5V power board + RP2040 BadUSB firmware
[learning]  Linux internals for a from-scratch cyberdeck OS
[shipping]  edge_defender live demo (100% wireless homelab)
[reading]   Linux kernel + eBPF internals
```

### `~$ ssh vishwak@vishwaksai.site`

<p>
  <a href="https://vishwaksai.site"><img src="https://img.shields.io/badge/vishwaksai.site-0d1117?style=for-the-badge&logo=gnometerminal&logoColor=39d353" alt="website" /></a>
  <!-- add your real links, then uncomment:
  <a href="https://linkedin.com/in/YOUR_HANDLE"><img src="https://img.shields.io/badge/linkedin-0d1117?style=for-the-badge&logo=linkedin&logoColor=39d353" alt="linkedin" /></a>
  <a href="mailto:YOU@EXAMPLE.COM"><img src="https://img.shields.io/badge/email-0d1117?style=for-the-badge&logo=protonmail&logoColor=39d353" alt="email" /></a>
  -->
</p>

<sub>`exit 0` · no contribution graphs were harmed in the making of this profile.</sub>
