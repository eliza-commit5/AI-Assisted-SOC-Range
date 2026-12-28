# Detections

Detections authored from range activity. **Sigma is the source of truth**; the Defender KQL and Splunk SPL versions are translations so the same logic runs in the stacks I use day to day.

> 🚧 Under construction. Until the range is live, the rules here are **reference examples** showing the format and the translation workflow. Each one is marked *pending* in the coverage table until it's been fired and confirmed in the range.

## Why it's organized this way

Security Onion (the range SIEM) runs on the Elastic stack, so it executes **Sigma** rules and **Suricata/Zeek** signatures natively — not Splunk SPL and not Microsoft Defender's KQL. So the workflow is:

1. **Author in Sigma** against what actually fired in the range (Sysmon, Elastic Agent, Zeek, Suricata), mapped to MITRE ATT&CK.
2. **Run it in Security Onion** to validate it fires and tune out the noise.
3. **Translate** the keepers to **Defender KQL** (Advanced Hunting) and **Splunk SPL** so they carry over to a Microsoft/Splunk SOC.

Conversion is done with [`sigma-cli`](https://github.com/SigmaHQ/sigma-cli) / pySigma backends:

```bash
# Splunk SPL
sigma convert -t splunk detections/sigma/<rule>.yml

# Microsoft 365 Defender / Sentinel KQL
sigma convert -t kusto detections/sigma/<rule>.yml
```

The KQL/SPL files here are the reviewed, hand-finished output of that step — table/field names depend on the target schema, so the conversions are always checked, not shipped raw.

## Layout

```
detections/
├── README.md
├── sigma/        # source-of-truth rules (what Security Onion runs)
│   ├── TEMPLATE.yml
│   └── win_powershell_encoded_command.yml
├── kql/          # Microsoft Defender XDR / Advanced Hunting translations
│   └── win_powershell_encoded_command.kql
└── spl/          # Splunk SPL translations
    └── win_powershell_encoded_command.spl
```

**Naming:** `<platform>_<short-description>.<ext>` — e.g. `win_powershell_encoded_command`. The same stem is reused across `sigma/`, `kql/` and `spl/` so the three versions of one detection line up.

## ATT&CK coverage

| Technique | Name | Sigma | Defender KQL | Splunk SPL | Validated in range |
|---|---|:--:|:--:|:--:|:--:|
| [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | PowerShell encoded command | ✅ | ✅ | ✅ | ⏳ pending |

Rows are added as detections are written; the last column flips to ✅ once the rule has fired against a real attack (Atomic Red Team / Caldera / an offensive-agent run) in the range.
