# 🚧 Cyber DFIR Range — Under Construction 🚧

> **Status:** Phase 0 — hardware secured, redesign in progress. Nothing is deployed yet.
> A free rack server (96 GB RAM) replaced the original 12 GB box, so the range grows from a minimal offline lab into a **self-contained agentic SOC**: an isolated enterprise-style AD range where real malware is detonated, watched by an in-range SIEM, and triaged by a **local-model SOC agent** — all with no path off the box. Write-ups and detections land in [`writeups/`](writeups/) and [`detections/`](detections/) as the range comes online.

---

## What this is

A self-hosted, single-box cyber range built to:

- **Detonate real-world malware** inside a contained Active Directory environment
- **Alert on it in real time** with an in-range SIEM (Security Onion: Suricata + Zeek + Elastic Agent), instead of reconstructing everything after the fact
- **Practice the full IR lifecycle** — detection, scoping, timeline, containment, root cause
- **Run an air-gapped agentic SOC** — a locally-hosted open-weight model triages the alerts, drafts the timeline, and proposes detections, with a human approving every step
- **Build detections as code** — fire a known attack (Atomic Red Team / Caldera / Metasploit) against the lab, see what alerts, write or tune the rule, re-run, and map coverage to MITRE ATT&CK
- **Produce public write-ups and detections** (Sigma / KQL / SPL) from what the malware and the attacks actually do

Everything runs on one Proxmox host. The lab network is a **virtual, isolated bridge with no uplink** — infected VMs, the SIEM, and the agent have no route to the home network or the internet. "The internet" is simulated by INetSim. The SOC agent runs on a **local** model precisely so analysis never has to leave the box.

---

## Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#dbeafe','primaryBorderColor':'#2563eb','primaryTextColor':'#0b2559','lineColor':'#2563eb','secondaryColor':'#eff6ff','tertiaryColor':'#eff6ff','clusterBkg':'#eff6ff','clusterBorder':'#93c5fd','fontFamily':'Segoe UI, Helvetica, sans-serif'}}}%%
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
            GW["GW01 · REMnux<br/>INetSim fake internet<br/>network capture"]
            subgraph GOAD["GOAD-Light · range.lab (reduced GOAD)"]
                DC["DC01 · Server 2022 Core<br/>AD DS + DNS"]
                SRV["SRV02 · member server"]
                WS["WS01 · Windows 10<br/>detonation target"]
            end
            SO["Security Onion<br/>Suricata · Zeek · Elastic<br/>in-range SIEM + Cases"]
            AGENT["SOC agent<br/>local open-weight model<br/>read-only triage"]
        end

        EVD[("Evidence disk<br/>Velociraptor offline collections")]
    end

    HUB ---|"HTTPS :8006"| VMBR0
    WS -->|"Kerberos / LDAP / SMB"| DC
    SRV --> DC
    WS -->|"HTTP/S + C2 attempts"| GW
    DC -->|"DNS forwarder"| GW
    WS -. "Elastic Agent + Sysmon" .-> SO
    DC -. "Elastic Agent + Sysmon" .-> SO
    SO -. "alerts" .-> AGENT
    WS -.->|"post-detonation collection"| EVD
    EVD -.->|"exported via host after revert"| DESK
    LAB --x|"no route"| HUB
```

### Detonation + detection workflow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#dbeafe','primaryBorderColor':'#2563eb','primaryTextColor':'#0b2559','lineColor':'#2563eb','secondaryColor':'#eff6ff','tertiaryColor':'#eff6ff','clusterBkg':'#eff6ff','clusterBorder':'#93c5fd','fontFamily':'Segoe UI, Helvetica, sans-serif'}}}%%
flowchart TD
    A["Revert all VMs to clean snapshot"] --> B["Start capture<br/>Security Onion sensor + host PCAP"]
    B --> C["Stage sample on WS01<br/>(password-protected zip)"]
    C --> D["Detonate as domain user"]
    D --> E["Let it run<br/>watch live alerts in Security Onion"]
    E --> F["Collect evidence<br/>Velociraptor offline collector + PCAP"]
    F --> G["Revert VMs to clean snapshot"]
    G --> H["Export evidence via Proxmox host"]
    H --> I["SOC agent drafts triage<br/>timeline, IOCs, candidate detections<br/>(local model, offline)"]
    I --> J["Investigate + validate<br/>alert, scope, timeline, root cause"]
    J --> K["Publish write-up + detections<br/>hashes & defanged IOCs only"]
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
| **AGENT01** | SOC agent (Hermes + local open-weight model) | Ubuntu | 4 | 12 GB (14B) / 40 GB (35B) | 80 GB |
| *Host* | Hypervisor | Proxmox VE | — | ~2 GB | — |

Domain: `range.lab` · Windows VMs run on Microsoft evaluation ISOs and are rebuilt as evals expire. Exact GOAD-Light VM set finalizes at build time per the [GOAD](https://github.com/Orange-Cyberdefense/GOAD) docs.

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
- [ ] **Phase 7** — Deploy the SOC agent (local model, read-only), offline triage of a benign/EICAR run
- [ ] **Phase 8** — First live-sample detonation, agent-assisted triage, and write-up
- [ ] **Future** — Scale to full [GOAD](https://github.com/Orange-Cyberdefense/GOAD) via [Ludus](https://docs.ludus.cloud); study agentic-attack TTPs in isolation to build detections for them (see architecture, Future state)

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
