# 🚧 AI Assisted SOC/Cyber DFIR Range — Under Construction 🚧

> **Status:** Phase 0 — hardware secured, redesign in progress. Nothing is deployed yet.
> A free rack server (96 GB RAM🙏🙌thank you tim) replaced the original 12 GB box, so the range grows from a minimal offline lab into a **self-contained, agent-vs-agent purple-team range**: offensive AI agents attack an isolated enterprise-style AD environment, an in-range SIEM alerts in real time, a **local-model SOC agent** triages what it sees, and real malware gets detonated and investigated — all with no path off the box. Write-ups and detections land in [`writeups/`](writeups/) and [`detections/`](detections/) as the range comes online.

---

## What this is

A self-hosted, single-box cyber range built to:

- **Detonate real-world malware** inside a contained Active Directory environment
- **Run offensive AI agents (red)** — autonomous attack agents on local models drive varied attack chains against the lab, and let me study how AI-driven attackers actually operate so I can detect them
- **Alert on it in real time** with an in-range SIEM (Security Onion: Suricata + Zeek + Elastic Agent), instead of reconstructing everything after the fact
- **Run an air-gapped SOC agent (blue)** — a locally-hosted model triages the alerts, drafts the timeline, and proposes detections, with a human approving every step
- **Build detections as code** — fire attacks (the AI agents for novel chains; Atomic Red Team / Caldera / Metasploit for repeatable ground truth), see what alerts, write or tune the rule, re-run, and map coverage to MITRE ATT&CK
- **Practice the full IR lifecycle** — detection, scoping, timeline, containment, root cause
- **Produce public write-ups and detections** (Sigma / KQL / SPL) from what the malware and the attacks actually do

Everything runs on one Proxmox host. The lab network is a **virtual, isolated bridge with no uplink** — infected VMs, the SIEM, and both AI agents have no route to the home network or the internet. "The internet" is simulated by INetSim. The agents run on **local** models precisely so neither attack nor analysis ever has to leave the box — which is also exactly why an offensive agent is only ever run fully air-gapped.

---

## Architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    subgraph HOME["Home network"]
        HUB["Hub"]
        DESK["Analyst desktop<br/>Proxmox UI + offline analysis"]
        OTHER["Other household devices"]
        DESK --- HUB
        OTHER --- HUB
    end

    subgraph HOST["Proxmox VE host · Dell R720xd · 96 GB RAM"]
        VMBR0["vmbr0 · management bridge<br/>Proxmox web UI :8006 only<br/>no lab VMs attached"]

        subgraph LAB["vmbr1 · isolated lab · 10.10.10.0/24 · NO uplink"]
            RED["Offensive AI agents<br/>local model · red team"]
            GW["GW01 · REMnux<br/>INetSim fake internet<br/>network capture"]
            subgraph GOAD["GOAD-Light · range.lab (reduced GOAD)"]
                DC["DC01 · Server 2022 Core<br/>AD DS + DNS"]
                SRV["SRV02 · member server"]
                WS["WS01 · Windows 10<br/>detonation target"]
            end
            SO["Security Onion<br/>Suricata · Zeek · Elastic<br/>in-range SIEM + Cases"]
            AGENT["SOC agent (blue)<br/>local model · read-only triage"]
        end

        EVD[("Evidence disk<br/>Velociraptor offline collections")]
    end

    HUB ---|"HTTPS :8006"| VMBR0
    RED ==>|"attacks"| WS
    RED ==>|"attacks"| DC
    WS -->|"Kerberos / LDAP / SMB"| DC
    SRV --> DC
    WS -->|"HTTP/S + C2 attempts"| GW
    DC -->|"DNS forwarder"| GW
    WS -. "Elastic Agent + Sysmon" .-> SO
    DC -. "Elastic Agent + Sysmon" .-> SO
    SO -. "alerts" .-> AGENT
    WS -.->|"post-detonation collection"| EVD
    EVD -.->|"exported via host after revert"| DESK
    LAB --x|"no route / no internet"| HUB
```

### Detonation + detection workflow

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart TD
    A["Revert all VMs to clean snapshot"] --> B["Start capture<br/>Security Onion sensor + host PCAP"]
    B --> C["Attack: malware detonation<br/>or an offensive AI agent run"]
    C --> D["Let it run<br/>watch live alerts in Security Onion"]
    D --> E["Collect evidence<br/>Velociraptor collector + PCAP + agent logs"]
    E --> F["Revert VMs to clean snapshot"]
    F --> G["Export evidence via Proxmox host"]
    G --> H["SOC agent drafts triage<br/>timeline, IOCs, candidate detections<br/>(local model, offline)"]
    H --> I["Investigate + validate<br/>alert, scope, timeline, root cause"]
    I --> J["Publish write-up + detections<br/>hashes & defanged IOCs only"]
```

---

## Planned build

| VM | Role | OS | vCPU | RAM | Disk |
|---|---|---|---|---|---|
| **GW01** | Fake internet, network capture | REMnux (INetSim) | 1 | 2 GB | 20 GB |
| **DC01** | Domain controller + DNS | Windows Server 2022 Core | 2 | 4 GB | 40 GB |
| **SRV02** | Member server (GOAD-Light) | Windows Server 2022 | 2 | 4 GB | 40 GB |
| **WS01** | Victim workstation / detonation target | Windows 10 Enterprise | 2 | 4 GB | 40 GB |
| **SO01** | In-range SIEM (Suricata, Zeek, Elastic, Cases) | Security Onion | 4 | 16–24 GB | 200 GB |
| **AGENT01** | Defensive SOC agent (Hermes + local model) | Ubuntu | 4 | 12 GB (14B) / 40 GB (35B) | 80 GB |
| **RED01** | Offensive AI agents (PentAGI / CAI / Caldera+LLM, local model) | Ubuntu | 4 | 12 GB (14B) / 40 GB (35B) | 80 GB |
| *Host* | Hypervisor | Proxmox VE | — | ~2 GB | — |

Domain: `range.lab` · Windows VMs run on Microsoft evaluation ISOs and are rebuilt as evals expire. Two local models (one per agent) coexist on 14B-class builds; run larger models one at a time. Exact GOAD-Light VM set finalizes at build time per the [GOAD](https://github.com/Orange-Cyberdefense/GOAD) docs.

Full details: [`docs/architecture.md`](docs/architecture.md)

---

## Roadmap

- [x] **Phase 0** — Secure host hardware (free Dell R720xd, 96 GB RAM); confirm CPUs and storage
- [ ] **Phase 1** — Install Proxmox VE bare metal (replacing the shipped ESXi), lock down management access
- [ ] **Phase 2** — Build isolated `vmbr1` lab bridge, verify zero egress
- [ ] **Phase 3** — Deploy GW01 (REMnux + INetSim) and GOAD-Light (DCs + member server + domain-joined WS01)
- [ ] **Phase 4** — Stand up Security Onion in-range; onboard Elastic Agent + Sysmon on the Windows VMs; mirror lab traffic to the sensor
- [ ] **Phase 5** — Telemetry + detection baseline: Sysmon, PowerShell script-block logging, Kerberos auditing, packet capture, Velociraptor offline collector
- [ ] **Phase 6** — Detection loop: run Atomic Red Team / Caldera, map coverage to ATT&CK, write and tune Sigma rules
- [ ] **Phase 7** — Deploy both AI agents on local models: the defensive SOC agent (read-only triage) and the offensive red-team agents (PentAGI / CAI / Caldera+LLM), **fully air-gapped**
- [ ] **Phase 8** — Agent-vs-agent runs: offensive agents attack GOAD-Light, the SOC agent triages, I build and validate detections; first live-sample detonation and write-up
- [ ] **Future** — Scale to full [GOAD](https://github.com/Orange-Cyberdefense/GOAD) via [Ludus](https://docs.ludus.cloud); add more hosts; faster agent inference (CPU/GPU)

Progress is tracked in [`docs/build-log.md`](docs/build-log.md).

---

## Repo layout

```
.
├── README.md
├── docs/
│   ├── architecture.md   # Host, network, VM, SIEM, and agent design
│   ├── build-log.md      # Dated progress notes + decisions
├── configs/
│   ├── proxmox/          # Network + VM configs (sanitized)
│   ├── sysmon/           # Sysmon config used on Windows VMs
│   └── securityonion/    # Sensor + ingest configs (sanitized)
├── detections/           # Sigma / KQL / SPL authored from range activity
├── writeups/
│   └── TEMPLATE.md       # Incident write-up template
└── evidence/             # Placeholder — real evidence is never committed
```

---

*Built and maintained by [@eliza-commit5](https://github.com/eliza-commit5) for incident response and detection engineering practice.*
