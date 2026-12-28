# AI Assisted SOC Architecture Build Log

Dated notes on building the range's architecture — what was built, what was decided and why, and the problems that shaped the design. Scoped to the range itself (hardware, hypervisor, network, VMs, SIEM, agents, detonation workflow), not repo or documentation housekeeping. Newest entries go at the top of **Entries**.

---

## Status

| Phase | Description | Status | Started | Completed |
|---|---|---|---|---|
| 0 | Hardware secured, BIOS/firmware ready | 🟡 In progress | 2026-12-02 | |
| 1 | Proxmox installed (replacing ESXi) and hardened | ⚪ Not started | | |
| 2 | Isolated `vmbr1` network verified | ⚪ Not started | | |
| 3 | GW01 + GOAD-Light deployed | ⚪ Not started | | |
| 4 | Security Onion in-range; agents onboarded | ⚪ Not started | | |
| 5 | Telemetry + detection baseline | ⚪ Not started | | |
| 6 | Detection loop (Atomic Red Team → Sigma, ATT&CK coverage) | ⚪ Not started | | |
| 7 | AI agents deployed (offensive red-team + defensive SOC, local models, air-gapped) | ⚪ Not started | | |
| 8 | Agent-vs-agent runs + first live-sample write-up | ⚪ Not started | | |

**Legend:** ⚪ Not started · 🟡 In progress · 🟢 Done · 🔴 Blocked

---

## Hardware inventory

| Item | Value | Verified |
|---|---|---|
| Make / model | Dell PowerEdge R720xd (2U, iDRAC) | ✅ |
| CPU | *TBD* — sets local-model speed (no GPU) | ☐ |
| Virtualization (VT-x) | *TBD* | ☐ |
| RAM | 96 GB | ✅ |
| Storage | PERC H710 Mini; RAID 1 ~1.1 TB (OS/VMs) + RAID 1 ~5.6 TB (data) | ✅ |
| Storage type | *TBD* (SSD / HDD) | ☐ |
| NIC | Onboard (management only) | ☐ |
| Out-of-band mgmt | iDRAC | ☐ |
| Operating system | ESXi 8.0.3 (to be replaced by Proxmox VE) | ✅ |

---

## Decisions

Major design choices and why they were made. Changing one means adding a new entry here, not editing the old one.

| # | Date | Decision | Why | Alternatives considered |
|---|---|---|---|---|
| D1 | 2026-12-02 | Build on existing 12 GB / 256 GB box | Zero cost; get started now | Used 64 GB workstation, postponed due to 2026 RAM pricing |
| D2 | 2026-12-02 | Proxmox VE bare metal | ~1.5 GB host overhead; snapshots; web UI; same platform Ludus uses | VMware/VirtualBox on Windows |
| D3 | 2026-12-02 | Virtual-only isolation (`vmbr1`, no port, no IP) | Home network is a single hub with no VLANs/firewall; isolation on the host | Physical segmentation, deferred |
| D4 | 2026-12-02 | Minimal lab: 1 DC + 1 workstation + REMnux | Fit 12 GB | GOAD-Light, didn't fit then |
| D5 | 2026-12-02 | Windows Server 2022 **Core** for DC01 | Saves ~2 GB RAM over Desktop Experience | Server with GUI |
| D6 | 2026-12-02 | Windows 10 Enterprise **LTSC 2021** eval for WS01 | Standard Win10 Enterprise eval no longer reliably downloadable | Windows 11 eval (needs vTPM, more RAM) |
| D7 | 2026-12-02 | No in-range SIEM; offline collection + host PCAP | No RAM for a SIEM; forwarding to the desktop's Wazuh would break isolation | Wazuh agent forwarding through a firewall rule |
| D8 | 2026-12-02 | Files enter only via transfer ISO; evidence leaves only via a detachable disk | No network path, shared folders, or clipboard | Shared folders, SCP from a lab VM |
| D9 | 2026-12-02 | Evidence extracted **before** rollback, VM powered off | Rollback would wipe evidence on attached disks | Revert first, extract after |
| D10 | 2026-12-27 | Build on a free Dell R720xd, **96 GB RAM** (supersedes D1) | Free hardware removed the RAM ceiling; makes a live SIEM + local agents possible | Keep the 12 GB box; buy a 64 GB tower |
| D11 | 2026-12-27 | **Security Onion** as an in-range SIEM (supersedes D7) | 96 GB now allows it; real-time detection + Suricata/Zeek + Sigma + Cases in one platform; stays a sink, reverted each run, reached out-of-band | Wazuh + separate Suricata; staying offline-only |
| D12 | 2026-12-27 | Scale to **GOAD-Light** (supersedes D4) | RAM now allows a real multi-host AD with lateral-movement targets | Keep the single-DC minimal lab |
| D13 | 2026-12-27 | Add a **defensive SOC agent** on a local open-weight model, read-only | Air-gapped agentic triage; local model so no alert data leaves the range; human approves every action | Cloud LLM (breaks isolation); no agent |
| D14 | 2026-12-27 | Detection-loop ground truth comes from **Atomic Red Team / Caldera / Metasploit** | A detection loop needs known, repeatable attacks to measure coverage | Rely only on an AI agent, whose runs vary |
| D15 | 2026-12-27 | **Offensive AI agents as a core capability** (updates D14) — maintained/auditable agents (PentAGI, CAI, Caldera+LLM) on local models, run fully air-gapped against GOAD-Light | Study how AI attackers actually operate and generate varied attack chains, then build detections for them; repeatable tooling (D14) kept for ground-truth coverage | Leave offensive agents as a gated, future-only footnote |

---

## Open questions

| # | Question | Blocking | Notes |
|---|---|---|---|
| Q1 | What CPUs are in the R720xd, and how fast is CPU-only model inference? | Phase 7 | iDRAC → System → Processor; sets agent speed (no GPU) |
| Q2 | Are the RAID arrays SSD or HDD? | Phase 3 | HDD will make Windows VMs and Elastic slow |
| Q3 | Keep the shipped ESXi or go straight to Proxmox? | Phase 1 | Plan is Proxmox (snapshots, Ludus-compatible); confirm before wiping |
| Q4 | Exact GOAD-Light VM set and whether to use Ludus now or hand-build | Phase 3 | Check GOAD / GOAD-Light docs |
| Q5 | Security Onion standalone sizing for light lab traffic | Phase 4 | Budget 16–24 GB; confirm against SO hardware guidance |
| Q6 | 14B or 35B model as the everyday brain | Phase 7 | 14B lets both agents coexist; 35B means running attack/triage in separate phases |
| Q7 | Which offensive agent (PentAGI / CAI / Caldera+LLM) and which local model for it | Phase 7 | Must be maintained + auditable; runs only air-gapped |

---

## Entries

<!--
ENTRY TEMPLATE — copy above the newest entry

### YYYY-MM-DD — Short title
**Phase:** N · **Time spent:** ~Xh

**Done**
-

**Decisions** (add to the Decisions table if major)
-

**Problems & fixes**
| Problem | Cause | Fix |
|---|---|---|
| | | |

**Next**
-
-->

### 2026-12-27 — Offensive AI agents added to the design
**Phase:** 0 · **Time spent:** planning

**Done**
- Promoted offensive AI agents from a gated future item to a **core** part of the range: autonomous red-team agents (PentAGI / CAI / Caldera+LLM) on local models attack GOAD-Light, the defensive SOC agent triages, and detections come from both. This makes the range an agent-vs-agent purple team.
- Held the hard rule: offensive agents run **only** fully air-gapped (no gateway/NAT/egress ever, out-of-band management, snapshot/revert each run) — scope is enforced by the network, since an uncensored local model won't keep itself in scope. This is why the range stays offline after setup.
- Kept repeatable tooling (Atomic Red Team / Caldera) alongside, since AI-agent attacks aren't deterministic enough to be the sole detection ground truth.

**Decisions**
- D15 above (updates D14)

**Next**
- Pick the offensive agent + its local model (Q7)
- Size RAM for two local models (both 14B coexist; run 35B in separate attack/triage phases)

---

### 2026-12-27 — Hardware upgrade and redesign to an agentic SOC
**Phase:** 0 · **Time spent:** planning

**Done**
- Secured a free Dell PowerEdge R720xd with **96 GB RAM** and large RAID 1 storage, replacing the 12 GB box. This removes the constraint that drove most of the original design.
- Redesigned the range around a **self-contained agentic SOC**: in-range Security Onion for real-time detection, and a local-model SOC agent for offline, read-only triage.
- Reframed the project focus from "detonate and reconstruct offline" to "detonate, detect live, triage with an agent, and build detections as code."
- Chose repeatable attack tooling (Atomic Red Team / Caldera / Metasploit) for the detection loop.
- Kept the core isolation model intact (`vmbr1`, no uplink, ISO-in / evidence-out, snapshot/revert) and extended snapshot/revert to the SIEM and agent.

**Decisions**
- D10 – D14 above (supersede D1, D4, D7)

**Problems & fixes**
| Problem | Cause | Fix |
|---|---|---|
| A live in-range SIEM reintroduces exposure the offline design avoided | SIEM must see lab traffic and host telemetry | Keep it a sink (no forwarding), single lab network, reached out-of-band, reverted every run (D11); accepted and documented in Limits |
| Agentic SOC pattern usually needs internet (cloud LLM, Discord alerts) | Range has no egress | Use a **local** open-weight model; agent output is reviewed in-range or exported with the case, no Discord from the range (D13) |

**Next**
- Confirm CPUs and drive type (Q1, Q2)
- Decide ESXi vs Proxmox and back up anything needed off the shipped install (Q3)
- Make the Proxmox USB installer
- Download ISOs: Server 2022 eval, Win10 LTSC 2021 eval, virtio-win, Security Onion, REMnux

---

### 2026-12-02 — Project kickoff and design
**Phase:** 0 · **Time spent:** planning

**Done**
- Researched lab platforms: Ludus + GOAD (best fit long-term), DetectionLab (archived, ruled out), Splunk Attack Range (cloud-based, ruled out for live malware)
- Confirmed the entire software stack is free: Ludus community edition, GOAD, Proxmox (no-subscription), Sysmon, Velociraptor, REMnux/INetSim; Windows via evaluation media
- Priced hardware upgrades. 64 GB workstations were ~$450–600+ on eBay due to the 2026 RAM price spike, so the upgrade was postponed.
- Settled on starting with the existing 12 GB / 256 GB box (no OS installed)
- Wrote architecture, safety rules, write-up template, and this log
- Created the GitHub repo

**Decisions**
- D1 – D9 above

**Problems & fixes**
| Problem | Cause | Fix |
|---|---|---|
| Home network is one hub; no way to segment | No managed switch / firewall yet | Isolation done virtually with `vmbr1` (D3) |
| Win10 Enterprise eval ISO unavailable | Microsoft redirects to Windows 11 | Use Win10 Enterprise LTSC 2021 eval (D6) |

**Next**
- Identify the CPU and model (Q1, Q2, Q3)
- Enable virtualization in the BIOS
- Make the Proxmox USB installer
- Download ISOs: Server 2022 eval, Win10 LTSC 2021 eval, virtio-win
