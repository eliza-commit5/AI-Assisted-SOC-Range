# Architecture

> 🚧 **Under construction.** This is the target design. Values marked *TBD* are filled in as the host is finalized and each build phase is completed.

## Overview

The range is a single Proxmox VE host running an isolated enterprise-style Active Directory environment, an in-range SIEM, and a local-model SOC agent. A REMnux box pretends to be the internet, GOAD-Light provides a small vulnerable AD domain with a domain-joined detonation workstation, Security Onion watches the lab in real time, and an offline agent triages what it sees. Evidence is also collected offline and can be analyzed on a separate desktop that never touches the lab network.

The original build targeted a 12 GB box with no in-range SIEM and offline-only analysis. A free Dell R720xd with 96 GB of RAM replaced it, which is what makes the live SIEM and the local agent possible.

| Design goal | How it's met |
|---|---|
| Realistic enough for IR practice | GOAD-Light AD, domain-joined workstation, standard Windows logging |
| Contained | Lab bridge has no physical port and no host IP; SIEM and agent run inside the range with no egress |
| Real-time detection | Security Onion (Suricata + Zeek + Elastic Agent) inside the range, not reconstruction after the fact |
| Air-gapped analysis | SOC agent runs a **local** open-weight model — no prompts or alert data leave the box |
| Repeatable | Every VM reverts to a `clean-baseline` snapshot after each detonation |
| Portfolio-ready | Every detonation produces a case folder, detections, and a write-up |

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
| SOC agent + local model | 12 GB (14B) / ~40 GB (35B) | MoE model, CPU-only |
| **Everything at once, 14B brain** | **~55–60 GB** | ~35 GB headroom |
| **Everything at once, 35B brain** | **~85–90 GB** | tight; run the 35B for deep/scheduled passes, or power GOAD down while it runs |

The 14B model is the everyday brain; the larger model is spun up for deeper passes. No GPU, so model speed rides on the (TBD) CPUs — fine for overnight/offline triage, not live.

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
            GW["GW01 · 10.10.10.1"]
            DC["DC01 · 10.10.10.10"]
            SRV["SRV02 · 10.10.10.11"]
            WS["WS01 · 10.10.10.20"]
            SO["Security Onion · 10.10.10.5<br/>sensor + Elastic ingest"]
            AG["SOC agent · 10.10.10.6"]
        end
        NIC --- VMBR0
        GW --- VMBR1
    end

    HUB --- NIC
    VMBR1 --x|"no bridge port, no routing"| VMBR0
```

### Bridges

| Bridge | Physical port | Host IP | Attached | Purpose |
|---|---|---|---|---|
| `vmbr0` | Onboard NIC → home hub | Yes (static, home LAN) | Host only | Proxmox web UI from the analyst desktop |
| `vmbr1` | **None** | **None** | GW01, DC01, SRV02, WS01, Security Onion, SOC agent | Isolated lab network |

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
- Every lab VM — including Security Onion and the agent — has its NICs only on `vmbr1`.
- GW01 has no default route, so even it can't send traffic out.
- **The SIEM and the agent stay inside the range.** Their UIs are reached out-of-band through the Proxmox/iDRAC console, not over any path to the home network. The local model means the agent needs no internet to work.

### Monitoring without breaking isolation
- Security Onion's sensor sees lab traffic via a host-configured port mirror of `vmbr1`; its Elastic Agents on DC01/SRV02/WS01 ship host telemetry to it over the lab network.
- Security Onion is a **sink, not a gateway** — IP forwarding off, no second interface to anywhere, nothing leaves it.
- Because a live SIEM now sits in the lab, Security Onion and the agent are reverted with every detonation too (see Snapshots), and the residual risk is noted in Limits.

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
| 111 | AGENT01 | Ubuntu (Hermes + local model) | 4 | 12 / 40 GB | 80 GB | 10.10.10.6/24 |

**Common Proxmox settings:** machine `q35`, VirtIO SCSI single controller, VirtIO NIC on `vmbr1`, CPU type `host`, memory ballooning off, QEMU guest agent on (Windows). Windows VMs load VirtIO drivers from `virtio-win.iso` during install. None of these VMs has a default route off `vmbr1`.

### GW01 — fake internet
- REMnux on Ubuntu, with **INetSim** bound to `10.10.10.1`; every hostname resolves to GW01
- Answers DNS, HTTP/S, SMTP, FTP and more with fake responses; logs every request
- Booted only during detonations

### GOAD-Light — the victim domain
- Reduced [GOAD](https://github.com/Orange-Cyberdefense/GOAD): a small vulnerable `range.lab` domain (DC01 + a member server, with WS01 domain-joined)
- Seeded with standard users, an IT admin, a helpdesk group, and a service account with an SPN — realistic targets for credential theft and lateral movement
- DNS forwarder → `10.10.10.1`, so external lookups reach INetSim
- Exact VM set and vulnerable configs per the GOAD-Light build; scales to full GOAD later

### WS01 — detonation target
- Domain-joined to `range.lab`; samples run as a **standard domain user**, not local admin
- Microsoft Defender **disabled** in the `clean-baseline` snapshot; an optional `defender-on` snapshot is kept for detection-focused runs
- Has 7-Zip (to open `infected`-protected archives), Sysmon, the Elastic Agent, and the Velociraptor offline collector staged locally

### SO01 — in-range SIEM
- Security Onion: **Suricata** (network IDS), **Zeek** (network metadata), **Elastic** stack, full PCAP, **Sigma** detections, and built-in **Cases**
- Collects endpoint telemetry from the Windows VMs (Elastic Agent) and a mirror of lab traffic on its sensor
- Replaces the old offline-only model; no separate case tool needed in the range
- Accessed via the Proxmox/iDRAC console; forwards nothing off the box

### AGENT01 — the SOC agent
- Runs the Hermes agent on a **local, open-weight** model (an "abliterated" build, chosen so it won't refuse to analyze malicious content). Local by design: no alert data leaves the range
- **Read-only**: it reads Security Onion alerts and the offline collection, then drafts triage notes, a timeline, IOCs, and candidate detections. A human reviews and approves everything
- Fully offline — the reason the model is local rather than an API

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
| **Packet capture** | Security Onion + Proxmox host on `vmbr1` | All lab traffic |
| **INetSim logs** | GW01 | Every fake service request the malware made |
| **Velociraptor offline collector** | WS01 (DC01 if touched) | Post-detonation triage: event logs, prefetch, registry hives, persistence, processes, network state |

Windows logging is applied per machine with `auditpol` and registry settings rather than Group Policy, so the lab needs no RSAT or internet access. Event log sizes are raised so detonation activity isn't overwritten.

---

## Detection engineering loop

The range isn't only for malware — it's for building and proving detections.

1. Pick a MITRE ATT&CK technique.
2. Fire a **known** attack — Atomic Red Team, Caldera, or Metasploit against GOAD-Light. (Known-and-repeatable is the point: it's the ground truth for what *should* alert.)
3. Check what fired in Security Onion — Suricata, Zeek, and the endpoint rules — and what didn't.
4. Write or convert the detection for the gap (Sigma, mapped to ATT&CK).
5. Re-run, confirm it fires, tune out the noise.
6. Log coverage against ATT&CK; publish the rule in [`detections/`](../detections/).

Attacks are driven by purpose-built, repeatable tooling — not the SOC agent — so each run's ground truth is known. The agent sits on the **defensive** side of the loop.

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
        WS1["WS01"]
        SOA["Security Onion<br/>live alerts"]
        AGT["SOC agent<br/>offline triage"]
        EDISK[("Evidence disk<br/>attached per case")]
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
1. A fresh 16 GB **evidence disk** is hot-attached to WS01 after detonation.
2. The Velociraptor offline collector writes its archive to that disk; the agent's draft notes and exported Security Onion case go alongside.
3. WS01 is shut down and the disk is detached in Proxmox.
4. The host mounts the disk **read-only, noexec** and copies the collection into the case folder.
5. The evidence disk is deleted and WS01 is rolled back to `clean-baseline`.
6. The case folder (collection + PCAP + hashes + agent draft) is archived with 7-Zip and copied to the analyst desktop.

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
| AGENT01 | `clean-baseline` | Agent + local model configured |

All VMs roll back after every detonation — including the SIEM and the agent — since malware may have touched them through the domain, the network, or the telemetry path.

---

## Limits of this design

| Limitation | Impact | Planned fix |
|---|---|---|
| Live SIEM shares the lab network | A live, dual-purpose SIEM in a malware lab is more exposed than offline-only collection was | SIEM is a sink (no forwarding), reverted every run, reached only out-of-band; accepted tradeoff for real-time detection |
| Single box | SIEM, agent, and victims contend for one host | 96 GB covers it; scale to a second box only if GOAD grows |
| Fake internet only | Samples that need real C2 responses may stall | Documented per write-up; a separate VPN-egress design may come later |
| Local model speed | No GPU, so the agent is offline/overnight speed, not live | MoE model keeps it tolerable; CPU upgrade possible |
| Evaluation licenses | VMs need periodic rebuilds | Accepted; rebuilds also refresh the baseline |

## Future state

- Scale GOAD-Light to full **GOAD** (multi-domain AD) and rebuild as range-as-code with **Ludus**
- Add more workstations and member servers for richer lateral-movement scenarios
- **Agentic-attack research (gated, isolated).** Study how AI attack agents actually operate — their recon → exploit → escalate chains — by running a maintained, auditable offensive agent against GOAD-Light, purely to build detections for that TTP class (the FBI flagged this threat class in late 2026). Only with the range fully isolated: internal-only network, **no gateway, no NAT, no internet egress for the agent ever**, out-of-band management, snapshot/revert each run. Reading the agent's own reasoning and command log is the lesson. No rush — detection work comes first.
