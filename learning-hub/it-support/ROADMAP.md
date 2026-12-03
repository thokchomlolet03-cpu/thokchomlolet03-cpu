# Twelve-week study and practical lab plan

[← Hub](README.md) · [Learning resources by requirement](REQUIREMENTS.md) · [Readiness checks](READINESS.md)

## Operating model
Target 6–9 focused hours/week, adjusted around shift work. For each week: read the linked primary material, predict the outcome, build, break one thing in a disposable authorized environment, restore and log evidence. Use the bus commute for passive review only if helpful. The timeline is a target, not proof of competence.

## Safe lab prerequisites
- Personal computer; Packet Tracer for networking simulation; suitable hypervisor with architecture-compatible guest OS images. Read vendor licensing and resource requirements before download. If using an Apple Silicon Mac, x86 Windows Server may require supported separate hardware or emulation; do not promise Hyper-V on macOS or an unsupported guest. Start with Packet Tracer and an ARM-compatible Linux VM if needed.
- Windows Server evaluation or properly licensed instance and eligible Windows client; Ubuntu/RHEL-family lab guest with legitimate access. If Windows machine resources are unavailable, mark those tests blocked rather than pretending they passed.
- Isolated virtual network, NAT as needed for updates, no inbound internet exposure. Use a reserved fictional domain such as studio.test and fictional accounts, not any real employer names, VLANs or IP plan.
- Use only virtual/disposable disks for destructive experiments; snapshot before safe tests; keep independent backup and verify recovery. No work systems, live camera systems, unknown networks or real identities.
- No cloud charges or purchases assumed. Use local simulations first.

## Week 1 — network foundations
N01: learn binary/subnetting, OSI/TCP-IP, Ethernet, ARP, DHCP, DNS from the [networking section](REQUIREMENTS.md#networking). Build two networks in Packet Tracer and a third subnet on paper. Document host/gateway/mask and five predictions. Deliberately misconfigure a gateway; confirm scope and fix. Test: 10 subnetting problems, explain ARP/DNS/DHCP from a packet-flow diagram.

## Week 2 — enterprise switching and wireless
N02: create three VLANs (studio, office, server), access/trunk ports, inter-VLAN routing and an example AP VLAN. Verify isolation and intended connectivity. Inject VLAN mismatch and trunk allowed-list fault. Evidence: diagram, sanitized configs and positive/negative test matrix. Explain loops, STP and redundant links.

## Week 3 — routing, firewall and VPN concepts
N02: configure static routes, NAT and ACLs; verify each intended access decision and deny cross-segment access by default where appropriate. Use simulation for VPN concepts or an authorized local VPN lab; distinguish authentication, routes and DNS. Inject wrong route and ACL error. Evidence: route table, connectivity matrix, rollback and security rationale.

## Week 4 — troubleshooting and monitoring
N03, S02: analyze your own DHCP, DNS, TCP and ICMP traffic with Wireshark; record timing/loss against baseline; reproduce wrong DNS and unreachable WAN. Draft synthetic ISP escalation with impact, timestamps, diagnostics, next update and fallback; avoid credentials. Pass five timed network faults (15 minutes each) with evidence.

## Week 5 — Windows Server, identity and DNS
W01: deploy lab domain controller and DNS; create fictional OU/users/groups; join properly licensed client and test login. Diagnose lockout and wrong client DNS. Reuse [P04](../../systems-infrastructure/projects/p04-windows-infrastructure/README.md). Evidence: sanitized commands, group membership and domain-join checks.

## Week 6 — GPO, file shares, security and PowerShell
W02/W03: create GPO, validate with gpresult, configure least-privileged SMB share and verify denied access, plan patch/maintenance. Build script for safe account inventory and controlled provisioning with validation/error path; test invalid input and rerun. Explain rollback and AD delegation. Reference [Windows Server track](REQUIREMENTS.md#windows-server).

## Week 7 — Linux administration
L01: create groups/users, set permissions, package updates, filesystem and virtual disk mount; inspect processes and resources. Fix one permissions fault and ensure mount persists across reboot. Reuse [P01](../../systems-infrastructure/projects/p01-linux-diagnostics/README.md). Evidence: input/expected/actual for allowed and denied access; df, lsblk and process observations.

## Week 8 — Linux services and automation
L02: configure local SSH with proper key security, firewall, service and health-check script; only test on isolated VMs. Diagnose stopped service, incorrect config, port conflict and disk pressure without deleting unknown files. Reuse [P03 service fault lab](../../systems-infrastructure/projects/p03-service-failure-lab/README.md). Record log excerpts, recovery and repeatable tests.

## Week 9 — virtualization, storage and recovery
V01: build VM topology; observe CPU/memory/storage allocation, practice snapshot vs backup, simulate a guest outage and recover from independent backup. Reuse [P13](../../systems-infrastructure/projects/p13-virtualization-recovery/README.md). Evidence: checksum restoration, measured recovery time and actual limitations. Do not claim production hypervisor administration.

## Week 10 — hardware and software support
H01/H02: study driver/device and printer troubleshooting, components, cables, storage and OS install/update/licensing. Reproduce one safe driver or software issue, one peripheral/virtual storage problem and verify fix; document safe replacement, ESD precautions and licensing inventory. No live electrical work or dismantling employer equipment. Mark physical skills separately if no hardware is available.

## Week 11 — incident ownership and communication
S01–S04: create 10 fictional incidents for DNS, DHCP, VPN, AD, GPO, Linux permissions, service failure, guest failure, disk pressure and printer/software. Define severity by impact and urgency; use synthetic SLA targets (not company SLAs). Manage queue, escalation, verification, handover, three KB guides and one postmortem. Prepare two genuine professional STAR stories privately; no confidential details.

## Week 12 — capstone and readiness
Create a fictional studio infrastructure demonstration. Include network diagram, AD/Windows and Linux services, virtualized compute, least privilege, alerting or periodic health checks, an independent backup and tested recovery. Integrate a simulated WAN fault, domain login failure and Linux service fault. Show evidence, priority decisions and communications. Record missing features honestly.

### Capstone acceptance criteria
- Network addressing and segmentation tests all pass; prohibited access denied.
- Successful domain join/authentication and GPO results; permissions tested with different identities.
- Linux service stays functional after reboot and has observable health check.
- Backup recovery validated independently by checksum; time recorded.
- At least 10 documented support cases and 3 user-friendly guides; escalation and verification demonstrated.
- Reproduce critical faults independently without step-by-step AI; write safe rollback, assumptions and limitations.
- [Readiness](READINESS.md) records evidence and actual dates; 90/100 mock assessment plus all safety criteria.
