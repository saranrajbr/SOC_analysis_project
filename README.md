# Operation DarkLeaf — SOC Threat Analysis

A SOC threat analysis and digital forensic investigation completed as the final shortlisting challenge of the **TEKLOOMY Cyber Security Internship**.

The investigation reconstructs a simulated intrusion against **BrightLeaf Organics** using three evidence sources: a network packet capture, authentication logs and a forensic disk image. Findings were correlated into an attack timeline, mapped to **MITRE ATT&CK**, and turned into a prioritized risk register, a detection rule and an incident response playbook.

> **Author:** Saran Raj B R

## The challenge

BrightLeaf Organics has been breached and the threat group **DarkLeaf** is suspected. As the incoming analyst, the task was to investigate three evidence files — a packet capture, an SSH authentication log and a disk image — prove what happened, connect the evidence into one story, and report it professionally.

This was a solo, graded, five-phase shortlisting challenge (100 points + 10 bonus):

| Phase | Focus | Points |
| --- | --- | --- |
| 1 | Network forensics — attacker, open ports, plaintext FTP login, C2 beacon and encoded domain | 25 |
| 2 | Log analysis — password spray, compromised account, privilege escalation and persistence | 20 |
| 3 | Disk forensics — verify hash, recover the deleted file, extract staged files and flag | 20 |
| 4 | Connect the attack — one timeline and MITRE ATT&CK / kill-chain mapping | 20 |
| 5 | Report & defend — executive summary, risk register and priority control | 15 |

The full problem statement, evidence list, scoring and rules are in [`challenge/CHALLENGE.md`](challenge/CHALLENGE.md). The original challenge brief and supplied evidence files are in [`challenge/`](challenge/).

> **Spoiler warning:** the `challenge/` folder contains the original lab evidence, including the credential and the challenge flag. Do not open it if you are attempting the challenge.

## Investigation summary

BrightLeaf Organics suffered a confirmed service-account compromise followed by root-level command execution. Evidence links a plaintext FTP credential, an SSH password-spraying attack and recurring outbound HTTP requests to a common external address. Root access raised the incident to critical priority.

A deleted staging note named customer records, payroll data and VPN keys as intended targets. Actual exfiltration was **not confirmed**.

## Attack chain

1. **Reconnaissance** — TCP SYN scan of 12 ports; FTP (21), SSH (22) and SMB (445) identified.
2. **Credential exposure** — Plaintext FTP `USER`/`PASS` captured in transit.
3. **Initial access** — SSH password spraying using ten distinct accounts, followed by a successful login as the `backup_svc` service account.
4. **Privilege escalation** — `backup_svc` obtained a root shell via `sudo`.
5. **Persistence** — Malicious root cron job repeatedly fetched and executed a remote script.
6. **Command and control** — Recurring HTTP beacons to the C2 address at a mean interval of ~20 seconds, with a Base64-encoded Host/header hiding the intended domain.
7. **Collection / staging** — A deleted note recovered from the disk image listed three sensitive files staged for potential exfiltration.

## Key findings

| Item | Finding |
| --- | --- |
| Attacker / C2 IP | `45.77.201.9` |
| Compromised account | `backup_svc` |
| Beaconing interval | ~20 seconds (15 HTTP GET requests) |
| Persistence | Malicious root cron job via `crontab -e` |
| Data exposure | Three files staged; successful exfiltration not confirmed |
| Evidence integrity | SHA-256 of the supplied disk image verified against the issued value |

## MITRE ATT&CK mapping

| Tactic | Technique |
| --- | --- |
| Discovery | T1046 — Network Service Discovery |
| Credential Access | T1110.003 — Password Spraying |
| Initial Access | T1078 — Valid Accounts |
| Privilege Escalation | T1548.003 — Sudo and Sudo Caching |
| Persistence | T1053.003 — Cron |
| Command and Control | T1071.001 — Web Protocols |
| Collection | T1074 — Data Staged |

## Deliverables

- Prioritized risk register (likelihood × impact scoring)
- Detection rule for SSH password spraying (rolling 60-second window, ≥5 distinct failed usernames, severity raised on a subsequent success)
- Incident response playbook covering triage, containment, eradication, recovery and closure
- Evidence handling with SHA-256 verification

## Tools used

`Wireshark` · `Autopsy` · `Windows CMD` · `PowerShell` · `MITRE ATT&CK`

## Skills demonstrated

SOC analysis · network forensics · log analysis · digital forensics · threat detection · incident response · risk assessment · professional security reporting

## Repository contents

```text
challenge/
  CHALLENGE.md                       Full problem statement, phases, scoring and rules
  Operation_DarkLeaf_Challenge_Brief.pdf   Original issued brief
  evidence_network.pcap              Original packet capture
  evidence_auth.log                  Original SSH authentication log
  evidence_disk.img                  Original disk image (SHA-256 verified)
  SHA256SUMS.txt                     Hashes of the supplied evidence
reports/
  Operation_DarkLeaf.pdf             Full investigation report (redacted public copy)
evidence/
  network/                           Wireshark screenshots (recon, open ports, FTP, C2 beacons, headers)
  log/                               Authentication / sudo evidence and cron excerpt
  disk/                              Autopsy and independent FAT12 findings, recovered staging note
```

## Scope and responsible disclosure

This is an offline, simulated training case. No live infrastructure was contacted and no real systems were affected. The actor name is the suspected group used in the exercise and is not independently attributed.

The investigation report under `reports/` and the curated evidence screenshots under `evidence/` are **redacted**: the lab credential, the recovered challenge flag and screenshots containing them are masked or withheld. The original `pcap`, `log` and disk image are kept separately under `challenge/` together with the problem statement, and are marked with a spoiler warning. Editable report sources are not published because they embed the same restricted material.
