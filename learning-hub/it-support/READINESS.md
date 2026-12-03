# Readiness ledger and interview preparation

[← Hub](README.md) · [Requirement map](REQUIREMENTS.md) · [Roadmap](ROADMAP.md)

## Baseline diagnostic

Closed book, preferably two sessions of 45 minutes. No copying answers. Afterward, attempt the real lab tasks independently.
1. Given 192.168.20.0/24, divide it into four equal subnets; identify ranges and gateway choices.
2. Explain ARP, DHCP, DNS, TCP, NAT, VLAN, routing, ACL and VPN in one end-to-end example.
3. A client can reach an IP but not hostname. Name checks, commands and evidence; distinguish client/server problems.
4. Explain domain controller, OU, groups, GPO, Kerberos and SMB permissions; diagnose failed domain login.
5. Write a PowerShell approach to inventory AD users safely (including failure handling).
6. Linux: explain file ownership, modes, sudo, systemd, logs, disk usage, package updates and SSH; give a troubleshooting sequence for a failed service.
7. Compare virtual machine, hypervisor, virtual switch, snapshot and independent backup.
8. A printer and other USB devices misbehave after an update. Explain how to isolate driver, peripheral, OS and hardware causes.
9. Write an incident ticket, escalation and nontechnical update for a fictional WAN outage; explain SLA clock and verification.
10. Explain which items you can prove today and which need practical work.

Rate each answer 0–3: 0 unknown, 1 theoretical, 2 correct and independently explained, 3 demonstrated with reproducible proof. Reading is not proof. Use lowest-scoring primary requirements first.

## Evidence checklist
All entries start **unassessed**. Check an item only when actual owner-lab evidence exists. Existing professional duties may be documented separately; do not fabricate completion.

| ID | Readiness evidence | Status | Evidence link/date |
|---|---|---|---|
| N01 | Subnets, addressing, DNS, DHCP | Unassessed | — |
| N02 | Routing/switching, wireless, firewall, VPN | Unassessed | — |
| N03 | Network monitoring and timed diagnosis | Unassessed | — |
| W01 | Server setup, domain and identity lifecycle | Unassessed | — |
| W02 | GPO, permissions, security and maintenance | Unassessed | — |
| W03 | Tested PowerShell automation | Unassessed | — |
| L01 | Linux admin, packages and storage | Unassessed | — |
| L02 | Linux services, shell and security | Unassessed | — |
| V01 | VM setup, resource management and restore | Unassessed | — |
| H01 | Hardware, peripherals, storage diagnosis | Unassessed | — |
| H02 | Software, compatibility, updates and licensing | Unassessed | — |
| S01 | Incident queue and SLA | Unassessed | — |
| S02 | ISP escalation and continuity | Unassessed | — |
| S03 | KB, communication and handover | Unassessed | — |
| S04 | Experience, shift readiness and current qualifications verified privately | Unassessed | — |

Allowed maturity: unassessed → studying → source authored → owner-lab demonstrated → independently reviewed; professional experience is a separate evidence category. A lab does not satisfy a years-of-experience requirement. See [career evidence standard](../../systems-infrastructure/CAREER_EVIDENCE_SYSTEM.md).

### Lab record template
- Requirement ID, lab date, OS/version and environment (fictional)
- Goal and expected result; architecture/dependencies
- Commands/configs, actual observations, failure and hypothesis
- Remediation, rollback, positive/negative validation
- Limitations, what was independent, source references, retest date
- Redact secrets and private information; link to a relevant existing systems workbench project, not duplicated course notes.

## Mock interview assessment (proposed; not employer questions)

| Station | Points | Test |
|---|---:|---|
| Networking | 30 | Diagnose incorrect DNS/gateway, wrong VLAN, DHCP exhaustion; explain firewall/VPN paths and isolate WAN issue. |
| Windows Server | 25 | Find login/GPO/share-permission fault, implement safe PowerShell task, explain patch rollback. |
| Linux | 20 | Restore service, fix permissions and storage issue, prove successful reboot. |
| VM/hardware/software | 15 | Explain resource pressure, restore backup, diagnose driver or peripheral failure and distinguish license/compatibility. |
| Service management | 10 | Prioritize, document diagnosis, escalate and verify; communicate with affected user. |

Scoring: 90/100 independently, no unsafe changes, no unauthorized access, no false evidence, and all primary requirement checks done. If any safety gate fails, retest. Repeat two weeks later with changed faults.

## When another job opens
- [ ] Capture exact new public job URL, location, date and status; compare required vs preferred skills to the historical map.
- [ ] Check experience, degree, certification, location, shift and internal transfer requirements independently; note unknowns and confirm through appropriate recruitment channels.
- [ ] Update this map for genuinely new requirements instead of treating the old description as a guarantee.
- [ ] Prepare role-aligned CV using only verified experience; point to two to three personally completed projects.
- [ ] Refresh high-priority topics and rehearse STAR examples on genuine prior support incidents, without sensitive detail.
- [ ] Apply through authorized channels as soon as eligible; continuing learning is not a reason to delay.
- [ ] Track interview outcomes privately and use feedback to improve the lab.

**First credential recommendation:** CCNA after practical readiness, not a condition for applying unless the new vacancy specifies it. [Official CCNA](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html). RHCSA objective-based Linux practice is useful; consider the exam only after mastery and clear hiring value. Verify costs before purchase.
