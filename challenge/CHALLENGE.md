# Operation DarkLeaf — Challenge Problem Statement

> **SPOILER WARNING:** This folder contains the original challenge evidence. The packet capture, authentication log and disk image include the lab credential and the `FLAG{...}` answer. If you are currently attempting the Tekloomy challenge, do not read further — solve it from the evidence yourself.

## Background

**TEKLOOMY Cyber Security Internship · Final Shortlisting Challenge**

| Format | Duration | Total | Purpose |
| --- | --- | --- | --- |
| Solo, individual | 5 days | 100 points | Shortlisting |

This is a selection challenge. Everything learned across 20 days is tested end to end. It is harder than the daily labs and must be done **entirely on your own**. Work only on the provided evidence files and on lab machines you own; never touch a real system.

## The scenario

BrightLeaf Organics has been breached. Their security team pulled three pieces of evidence off the affected network before shutting it down and handed them to you, the incoming analyst. A threat group calling itself **DarkLeaf** is suspected.

Your job is to investigate the evidence, reconstruct exactly what happened, prove it, and report it like a professional — then recommend how to stop it happening again.

## Evidence files

| File | Description | Tool |
| --- | --- | --- |
| `evidence_network.pcap` | Packet capture from the affected subnet | Wireshark |
| `evidence_auth.log` | SSH authentication log from a server | grep / Splunk |
| `evidence_disk.img` | Disk image from a shared drive | Autopsy |

Issued disk image SHA-256:

```text
048d855597d5345e58498caa71e8959862c694f38b7392ead7aac342998162de
```

Verify it before starting — a mismatch means a corrupted download. The hash of the supplied image is also recorded in `SHA256SUMS.txt`.

## The five phases (100 points)

Capture a screenshot as evidence for every finding — unproven claims score nothing.

### Phase 1 — Network forensics (25 pts)

| # | Task | Pts |
| --- | --- | --- |
| 1.1 | Identify the attacker's IP and which internal server it port-scanned. | 5 |
| 1.2 | List every OPEN port on the scanned server (SYN-ACK replies). | 5 |
| 1.3 | A plaintext protocol leaked a login. Find the username AND password. | 8 |
| 1.4 | One host is beaconing to an external C2 IP. Identify the host, the C2 IP, the interval, and decode the hidden Base64 value in the request headers to reveal the real C2 domain. | 7 |

### Phase 2 — Log analysis (20 pts)

| # | Task | Pts |
| --- | --- | --- |
| 2.1 | Identify the attack type in the log (hint: one password, many usernames). | 5 |
| 2.2 | Which account was successfully compromised, and from which IP? | 6 |
| 2.3 | Find the privilege escalation and the persistence mechanism the attacker set up. | 9 |

### Phase 3 — Disk forensics (20 pts)

| # | Task | Pts |
| --- | --- | --- |
| 3.1 | Verify the image hash matches the issued SHA-256. State the result. | 4 |
| 3.2 | List the visible files; one has been deleted — recover it. | 8 |
| 3.3 | From the recovered file, state the staged files, the C2 IP, and the `FLAG{...}` value. | 8 |

### Phase 4 — Connect the attack (20 pts)

| # | Task | Pts |
| --- | --- | --- |
| 4.1 | Show how the FTP credentials (Phase 1) and the log compromise (Phase 2) are linked. | 5 |
| 4.2 | Show how the C2 IP appears in more than one evidence file. | 5 |
| 4.3 | Build a single attack timeline (recon → access → escalation → persistence → exfil), mapping each step to its evidence. | 6 |
| 4.4 | Map at least four stages to the cyber kill chain or MITRE ATT&CK tactics. | 4 |

### Phase 5 — Report & defend (15 pts)

| # | Task | Pts |
| --- | --- | --- |
| 5.1 | Write a one-page executive summary for non-technical management. | 5 |
| 5.2 | Give a prioritised risk register (at least 5 risks, scored likelihood × impact, with fixes). | 6 |
| 5.3 | Recommend the single most important control that would have stopped this attack, and justify it. | 4 |

## Submission & scoring

Submit a single PDF report (10–20 pages) answering all five phases, with a screenshot of evidence for every finding. The report must be your own work.

| Phase | Focus | Points |
| --- | --- | --- |
| 1 | Network forensics (Wireshark) | 25 |
| 2 | Log analysis (spray → compromise → persistence) | 20 |
| 3 | Disk forensics (recover the deleted file) | 20 |
| 4 | Connecting the attack (timeline, kill chain) | 20 |
| 5 | Report & defence (summary, risk register, control) | 15 |
| — | **Total** | **100** |

### Bonus points (+10 tie-breaker)

| Bonus | Pts |
| --- | --- |
| Decode the C2 domain AND explain the technique used to hide it | +3 |
| Write a working detection rule (Sigma/Splunk/plain English) that catches the password spray | +3 |
| Produce a professional incident-response playbook for this exact attack | +4 |

Candidates are ranked by total score, then by how well the evidence was connected and the clarity of the report.

## Rules

- Solo work only. Identical reports will both be disqualified.
- Tools and the internet are allowed; copying another person's analysis is not.
- Attack only the provided evidence and your own lab VMs — never a real system.
- Ask clarifying questions in the group, but not for answers.
