# Architecture

> 🚧 **Under construction.** This is the target design. Values marked *TBD* are filled in as the host is finalized and each build phase is completed.

## Overview

The range is a single Proxmox VE host running an isolated enterprise-style Active Directory environment, an in-range SIEM, and a pair of local-model AI agents — one offensive, one defensive. A REMnux box pretends to be the internet, GOAD-Light provides a small vulnerable AD domain with a domain-joined detonation workstation, Security Onion watches the lab in real time, offensive AI agents attack it, and a defensive SOC agent triages what the SIEM sees. Evidence is also collected offline and analyzed on a separate desktop that never touches the lab network.

The original build targeted a 12 GB box with no in-range SIEM and offline-only analysis. A free Dell R720xd with 96 GB of RAM replaced it, which is what makes the live SIEM and the two local agents possible.

| Design goal | How it's met |
|---|---|
| Realistic enough for IR practice | GOAD-Light AD, domain-joined workstation, standard Windows logging |
| Contained | Lab bridge has no physical port and no host IP; SIEM and both agents run inside the range with no egress |
| Real-time detection | Security Onion (Suricata + Zeek + Elastic Agent) inside the range, not reconstruction after the fact |
| Agent-vs-agent purple team | Offensive AI agents attack GOAD-Light; a defensive SOC agent triages; detections built from both — all on local models, fully isolated |
| Air-gapped by design | Agents run **local** open-weight models — no attack and no analysis ever leaves the box; an offensive agent is only ever run air-gapped |
| Repeatable | Every VM reverts to a `clean-baseline` snapshot after each run |
| Portfolio-ready | Every run produces a case folder, detections, and a write-up |

---

## Host

| Item | Value |
|---|---|
| Hypervisor | Proxmox VE (bare metal), replacing the shipped ESXi 8.0.3 |
| Make / model | Dell PowerEdge R720xd (2U, iDRAC) |
| CPU | *TBD* — must support VT-x (sets local-model speed; no GPU) |
| RAM | 96 GB |
| Storage | PERC H710 Mini; two RAID 1 arrays — ~1.1 TB (OS/VMs) + ~5.6 TB (data/evidence). Drive type *TBD* (SSD vs HDD) |
| NIC | Onboard, to the home hub (management only) |
| Out-of-band | iDRAC (used to reach the SIEM/agent UIs without a home-routed path) |
| Host tools | `tmux`, `p7zip-full`, `genisoimage`, `tcpdump` |

### Resource budget (96 GB)

| Consumer | RAM | Notes |
|---|---|---|
| Proxmox host | ~2 GB | |
| GW01 (REMnux/INetSim) | 2 GB | |
| GOAD-Light (DC01 + SRV02 + WS01) | ~12–16 GB | reduced GOAD |
| Security Onion | 16–24 GB | Elastic-heavy |
| Defensive SOC agent + local model | 12 GB (14B) / ~40 GB (35B) | MoE model, CPU-only |
| Offensive AI agent + local model | 12 GB (14B) / ~40 GB (35B) | MoE model, CPU-only |
| **Everything at once, both agents on 14B** | **~65–70 GB** | ~25 GB headroom |
| **Agents on 35B** | run **one at a time** | attack phase, then triage phase |

Two agents means two models. On 14B-class builds they coexist with the SIEM and lab; with a 35B-class model, run the offensive and defensive agents in separate phases (attack, then triage) rather than together. No GPU, so model speed rides on the (TBD) CPUs — fine for offline/overnight work, not live.

---

## Network

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart TB
    subgraph PHYS["Physical"]
        HUB["Home hub"]
        DESK["Analyst desktop"]
        DESK --- HUB
    end

    subgraph PVE["Proxmox host"]
        NIC["Physical NIC"]
        VMBR0["vmbr0<br/>host management IP<br/>web UI :8006"]
        subgraph VMBR1["vmbr1 · no ports · no IP · 10.10.10.0/24"]
            RED["RED01 · 10.10.10.7<br/>offensive AI agents"]
            GW["GW01 · 10.10.10.1"]
            DC["DC01 · 10.10.10.10"]
            SRV["SRV02 · 10.10.10.11"]
            WS["WS01 · 10.10.10.20"]
            SO["Security Onion · 10.10.10.5<br/>sensor + Elastic ingest"]
            AG["AGENT01 · 10.10.10.6<br/>defensive SOC agent"]
        end
        NIC --- VMBR0
        GW --- VMBR1
    end

    HUB --- NIC
    VMBR1 --x|"no bridge port, no routing, no internet"| VMBR0
```

### Bridges

| Bridge | Physical port | Host IP | Attached | Purpose |
|---|---|---|---|---|
| `vmbr0` | Onboard NIC → home hub | Yes (static, home LAN) | Host only | Proxmox web UI from the analyst desktop |
| `vmbr1` | **None** | **None** | GW01, DC01, SRV02, WS01, Security Onion, both agents | Isolated lab network |

```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
#Isolated malware lab — no uplink
```

### Why this is isolated without VLANs or a firewall
- `vmbr1` has no physical port, so its frames can't reach the hub.
- The host has no IP on `vmbr1`, so it can't route lab traffic anywhere.
- IP forwarding on the host is off (`net.ipv4.ip_forward = 0`).
- Every lab VM — including Security Onion and both agents — has its NICs only on `vmbr1`.
- GW01 has no default route, so even it can't send traffic out.
- **The SIEM and the agents stay inside the range.** Their UIs are reached out-of-band through the Proxmox/iDRAC console, not over any path to the home network. Local models mean neither agent needs internet to work.
- **The offensive agent is why the "no internet, ever" rule is absolute.** An autonomous attacker on an uncensored local model won't keep itself in scope, so scope is enforced by the network: no gateway, no NAT, no egress — only GOAD-Light to reach.

### Monitoring without breaking isolation
- Security Onion's sensor sees lab traffic via a host-configured port mirror of `vmbr1`; its Elastic Agents on DC01/SRV02/WS01 ship host telemetry to it over the lab network.
- Security Onion is a **sink, not a gateway** — IP forwarding off, nothing leaves it.
- Because a live SIEM and two agents now sit in the lab, they are all reverted with every run (see Snapshots), and the residual risk is noted in Limits.

### Isolation checks (run before every session)

```bash
grep -H 'net[0-9]' /etc/pve/qemu-server/*.conf   # every NIC: bridge=vmbr1
ip -br addr show vmbr1                           # no inet address
ip -br link show master vmbr1                    # only VM tap interfaces
sysctl net.ipv4.ip_forward                       # 0
tcpdump -ni vmbr0 net 10.10.10.0/24              # zero packets while the lab is active
```

---

## Virtual machines

| VMID | Name | OS | vCPU | RAM | Disk | IP |
|---|---|---|---|---|---|---|
| 100 | GW01 | Ubuntu + REMnux | 1 | 2 GB | 20 GB | 10.10.10.1/24 |
| 101 | DC01 | Windows Server 2022 Core (eval) | 2 | 4 GB | 40 GB | 10.10.10.10/24 |
| 102 | SRV02 | Windows Server 2022 (eval) | 2 | 4 GB | 40 GB | 10.10.10.11/24 |
| 103 | WS01 | Windows 10 Enterprise LTSC 2021 (eval) | 2 | 4 GB | 40 GB | 10.10.10.20/24 |
| 110 | SO01 | Security Onion | 4 | 16–24 GB | 200 GB | 10.10.10.5/24 |
| 111 | AGENT01 | Ubuntu (defensive SOC agent) | 4 | 12 / 40 GB | 80 GB | 10.10.10.6/24 |
| 112 | RED01 | Ubuntu (offensive AI agents) | 4 | 12 / 40 GB | 80 GB | 10.10.10.7/24 |

**Common Proxmox settings:** machine `q35`, VirtIO SCSI single controller, VirtIO NIC on `vmbr1`, CPU type `host`, memory ballooning off, QEMU guest agent on (Windows). Windows VMs load VirtIO drivers from `virtio-win.iso` during install. None of these VMs has a default route off `vmbr1`.

### GW01 — fake internet
- REMnux on Ubuntu, with **INetSim** bound to `10.10.10.1`; every hostname resolves to GW01
- Answers DNS, HTTP/S, SMTP, FTP and more with fake responses; logs every request
- Booted only during runs

### GOAD-Light — the victim domain
- Reduced [GOAD](https://github.com/Orange-Cyberdefense/GOAD): a small vulnerable `range.lab` domain (DC01 + a member server, with WS01 domain-joined)
- Seeded with standard users, an IT admin, a helpdesk group, and a service account with an SPN — realistic targets for credential theft and lateral movement
- DNS forwarder → `10.10.10.1`, so external lookups reach INetSim
- Exact VM set and vulnerable configs per the GOAD-Light build; scales to full GOAD later

### WS01 — detonation target
- Domain-joined to `range.lab`; samples run as a **standard domain user**, not local admin
- Microsoft Defender **disabled** in the `clean-baseline` snapshot; an optional `defender-on` snapshot is kept for detection-focused runs
- Has 7-Zip, Sysmon, the Elastic Agent, and the Velociraptor offline collector staged locally

### SO01 — in-range SIEM
- Security Onion: **Suricata** (network IDS), **Zeek** (network metadata), **Elastic** stack, full PCAP, **Sigma** detections, and built-in **Cases**
- Collects endpoint telemetry from the Windows VMs (Elastic Agent) and a mirror of lab traffic on its sensor
- Accessed via the Proxmox/iDRAC console; forwards nothing off the box

### AGENT01 — the defensive SOC agent (blue)
- Runs the Hermes agent on a **local, open-weight** model (an "abliterated" build, chosen so it won't refuse to analyze malicious content). Local by design: no alert data leaves the range
- **Read-only**: it reads Security Onion alerts and the offline collection, then drafts triage notes, a timeline, IOCs, and candidate detections. A human reviews and approves everything
- Fully offline — the reason the model is local rather than an API

### RED01 — the offensive AI agents (red)
- Runs a **maintained, auditable** offensive agent — e.g. [PentAGI](https://github.com/vxcontrol/pentagi), [CAI](https://github.com/aliasrobotics/cai), or [Caldera](https://github.com/mitre/caldera) with an LLM plugin — on a local, uncensored open-weight model (aligned models refuse offensive tasks)
- Attacks **only GOAD-Light**, inside the air-gap. A human sets scope and launches each run; the agent's plan, reasoning, and command log are kept
- **Two jobs:** generate varied, realistic attack chains to test detections against, and provide a close-up study of how AI-driven attackers actually operate (recon → exploit → escalate) so detections can be built for that TTP class — a threat the FBI flagged in late 2026
- **Only ever run fully air-gapped** (no gateway, no NAT, no egress; out-of-band management; snapshot/revert each run). Reading the agent's own command log is the lesson

### Evaluation licensing
Windows VMs use Microsoft evaluation media (Server: 180 days, Windows 10 LTSC: 90 days). When an evaluation expires, the VM is rebuilt from the build guides and a new `clean-baseline` is taken.

---

## Telemetry

| Source | Host(s) | Captures |
|---|---|---|
| **Suricata** (ET Open) | Security Onion sensor | Network IDS alerts on lab traffic (exploitation, C2, lateral movement) |
| **Zeek** | Security Onion sensor | Connection, DNS, HTTP, SMB, Kerberos metadata |
| **Elastic Agent** | DC01, SRV02, WS01 | Live endpoint telemetry to Security Onion |
| **Sysmon** (sysmon-modular) | DC01, SRV02, WS01 | Process creation, network connections, file creates, registry, image loads, WMI, DNS |
| **Advanced audit policy** | DC01, SRV02, WS01 | Logons (4624/4625), special logons (4672), process creation with command line (4688), service installs (4697), scheduled tasks (4698), account/group changes |
| **Kerberos auditing** | DC01 | TGT/TGS requests (4768/4769) for Kerberoasting and ticket abuse |
| **PowerShell logging** | DC01, SRV02, WS01 | Script block (4104) and module logging |
| **Offensive agent logs** | RED01 | The agent's plan, tool calls, and commands — ground truth for what was attempted |
| **Packet capture** | Security Onion + Proxmox host on `vmbr1` | All lab traffic |
| **INetSim logs** | GW01 | Every fake service request the malware/agent made |
| **Velociraptor offline collector** | WS01 (DC01 if touched) | Post-run triage: event logs, prefetch, registry hives, persistence, processes, network state |

Windows logging is applied per machine with `auditpol` and registry settings rather than Group Policy, so the lab needs no RSAT or internet access. Event log sizes are raised so run activity isn't overwritten.

---

## Detection engineering loop

The range isn't only for malware — it's for building and proving detections, with two complementary attack sources.

1. Pick a MITRE ATT&CK technique (or let an offensive agent improvise a chain).
2. Attack:
   - **Offensive AI agents** — for novel, varied chains and for studying how an AI attacker sequences recon → exploit → escalate.
   - **Atomic Red Team / Caldera / Metasploit** — for *known, repeatable* attacks. Because the agent's runs aren't deterministic, this repeatable tooling is the ground truth when measuring detection coverage.
3. Check what fired in Security Onion — Suricata, Zeek, and the endpoint rules — and what didn't.
4. Write or convert the detection for the gap (Sigma, mapped to ATT&CK).
5. Re-run, confirm it fires, tune out the noise.
6. Log coverage against ATT&CK; publish the rule in [`detections/`](../detections/).

The offensive agent drives the attack and the TTP study; the SOC agent sits on the defensive side, triaging the result. A human runs the loop and owns every verdict.

---

## Data flows

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    subgraph IN["Into the lab"]
        SRC["Sample source<br/>e.g. MalwareBazaar"]
        TOOLS["Tools<br/>Sysmon, 7-Zip, collector"]
        ISO["Transfer ISO<br/>built on host"]
        SRC -->|"password-protected zip<br/>downloaded on host"| ISO
        TOOLS -->|"copied to host"| ISO
    end

    subgraph LABF["Lab"]
        REDA["Offensive AI agents"]
        WS1["WS01"]
        SOA["Security Onion<br/>live alerts"]
        AGT["SOC agent<br/>offline triage"]
        EDISK[("Evidence disk<br/>attached per case")]
        REDA -->|"attacks"| WS1
        WS1 -->|"telemetry"| SOA
        SOA -->|"alerts"| AGT
        WS1 -->|"collector output"| EDISK
    end

    subgraph OUT["Out of the lab"]
        HOSTC["Host case folder<br/>/root/cases/case-id"]
        DESKA["Analyst desktop<br/>offline analysis"]
        HOSTC -->|"7z archive + SHA256"| DESKA
    end

    ISO -->|"attached as virtual CD-ROM"| WS1
    EDISK -->|"VM off → disk detached<br/>→ mounted read-only on host"| HOSTC
    AGT -->|"draft notes exported with the case"| HOSTC
    PCAP["Host tcpdump on vmbr1"] --> HOSTC
```

### Into the lab
Nothing enters the lab over a network. Files are packed into an ISO on the Proxmox host (`genisoimage`) and attached to the VM as a virtual CD-ROM. No shared folders, clipboard, or USB passthrough is ever used.

### Out of the lab
1. A fresh 16 GB **evidence disk** is hot-attached to WS01 after a run.
2. The Velociraptor offline collector writes its archive to that disk; the agents' logs, drafts, and the exported Security Onion case go alongside.
3. WS01 is shut down and the disk is detached in Proxmox.
4. The host mounts the disk **read-only, noexec** and copies the collection into the case folder.
5. The evidence disk is deleted and the VMs are rolled back to `clean-baseline`.
6. The case folder (collection + PCAP + hashes + agent logs + draft) is archived with 7-Zip and copied to the analyst desktop.

The evidence disk is never attached when a baseline snapshot is taken, so a rollback can't erase or recycle it.

---

## Snapshots

| VM | Snapshot | Contents |
|---|---|---|
| GW01 | `clean-baseline` | REMnux configured, INetSim ready |
| DC01 / SRV02 | `clean-baseline` | Domain built, users seeded, logging on |
| WS01 | `clean-baseline` | Domain-joined, logging on, tools staged, Defender off |
| WS01 | `defender-on` *(optional)* | Same as above with Defender enabled |
| SO01 | `clean-baseline` | Security Onion configured, detections loaded |
| AGENT01 | `clean-baseline` | Defensive agent + local model configured |
| RED01 | `clean-baseline` | Offensive agent + local model configured |

All VMs roll back after every run — including the SIEM and both agents — since malware or an offensive agent may have touched them through the domain, the network, or the telemetry path.

---

## Limits of this design

| Limitation | Impact | Planned fix |
|---|---|---|
| Live SIEM + agents share the lab network | More exposed than offline-only collection was | Everything is a sink (no forwarding), reverted every run, reached only out-of-band; accepted tradeoff |
| Offensive agent is autonomous + uncensored | Could act out of scope | Scope enforced by the network, not the model: no gateway/NAT/egress, GOAD-Light only, snapshot/revert |
| AI-agent attacks are non-deterministic | Harder to use as detection ground truth | Pair with repeatable Atomic Red Team / Caldera for coverage measurement |
| Two local models contend for RAM/CPU | Can't always run both big models at once | 14B each coexist; run 35B models in separate attack/triage phases |
| Local model speed | No GPU, so agents are offline/overnight speed | MoE models keep it tolerable; CPU/GPU upgrade later |
| Fake internet only | Samples needing real C2 may stall | Documented per write-up; a separate VPN-egress design may come later |
| Evaluation licenses | VMs need periodic rebuilds | Accepted; rebuilds refresh the baseline |

## Future state

- Scale GOAD-Light to full **GOAD** (multi-domain AD) and rebuild as range-as-code with **Ludus**
- Add more workstations and member servers for richer lateral-movement scenarios
- Faster agent inference (CPU or a dedicated GPU) so agent-vs-agent runs move closer to real time
