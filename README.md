<p align="center"><img src="assets/shemar-marks-profile.svg" width="100%" alt="Shemar Marks" /></p>

I work in tech. I make videos and talk about just about anything that interests me. With that being said, I hope you stick around, like what I make, and enjoy.

[YouTube](https://www.youtube.com/@shemarhn) · [X](https://x.com/Shemarhn) · [LinkedIn](https://www.linkedin.com/in/shemar-marks-11ba4820b/)

## Infrastructure projects

**[Northstar Repairs: migration & recovery](https://github.com/Shemarhn/northstar-aws-recovery)**

Executed synthetic engagement: migrated a Python/SQLite workload from Proxmox to AWS with Terraform, S3 backups and CloudWatch/SNS. A replacement server started with zero jobs and recovered all six, including `DR-TEST`, with integrity and health `ok`. One operator-observed recovery took **12 minutes exactly**, **2026-10-04 20:32:16–20:44:16 UTC**, including CloudShell recycling and Terraform reinstallation. AWS resources were destroyed after evidence preservation.

[Case study](https://github.com/Shemarhn/northstar-aws-recovery/blob/main/docs/CASE-STUDY.md) · [Recovery timeline](https://github.com/Shemarhn/northstar-aws-recovery/blob/main/evidence/disaster-recovery/recovery-timeline.md) · [Evidence](https://github.com/Shemarhn/northstar-aws-recovery/tree/main/evidence)

**[Cedarfield: Linux hardening & operations](https://github.com/Shemarhn/cedarfield-linux-operations)**

Executed synthetic Ubuntu/WSL2 engagement: assessed a working application host, reduced peer-visible tested ports from two to one, replaced root app execution with a dedicated service identity, restricted private configuration to `0600`, verified key-only SSH and firewall denial, and triggered a real Fail2ban ban with safe failed-key events. The three-record workload remained healthy. Backup integrity, rollback and final re-hardening checks passed.

[Case study](https://github.com/Shemarhn/cedarfield-linux-operations/blob/main/docs/CASE-STUDY.md) · [Evidence](https://github.com/Shemarhn/cedarfield-linux-operations/tree/main/evidence) · [Operations runbook](https://github.com/Shemarhn/cedarfield-linux-operations/blob/main/docs/RUNBOOK.md)

**[Harborlight: operations automation & recurring maintenance](https://github.com/Shemarhn/harborlight-operations-automation)**

Executed synthetic Ubuntu engagement: built six repeatable operating checks, verified online backups, an isolated restore drill, incident transitions and a guarded restart workflow. All **15 live acceptance scenarios** and **19 boundary tests** passed. A recovered app served the same five orders; two automatic systemd audits ran. Drift, corrupt backups, overlapping operations and cooldown correctly blocked unsafe actions; final health and rollback passed.

[Case study](https://github.com/Shemarhn/harborlight-operations-automation/blob/main/docs/CASE-STUDY.md) · [Retained evidence](https://github.com/Shemarhn/harborlight-operations-automation/tree/main/evidence) · [Operations runbook](https://github.com/Shemarhn/harborlight-operations-automation/blob/main/docs/RUNBOOK.md)

All three engagements use synthetic business data. They demonstrate executed lab work, not paid-client delivery or production uptime. Northstar's duration is one observation, not a repeatability guarantee or measured RPO. Cedarfield ran locally in isolated WSL2 namespaces, not on Proxmox; its local backup is not independent disaster recovery. Harborlight ran on a disposable free GitHub-hosted runner; local events do not prove external alert delivery or continuous monitoring.

### Infrastructure tools

Linux, AWS, Terraform, Proxmox, Bash and Python. Practical work spans deployment, access controls, systemd services, monitoring, backup and recovery. The case studies identify which controls were designed, configured and actually observed.

## Software projects

- [GitHub Ranked](https://github.com/Shemarhn/Github_Ranked): Next.js/TypeScript contribution dashboard and embeddable badges with GitHub API integration and caching.
- [ClearLedger](https://github.com/Shemarhn/ClearLedger): Flutter personal-finance application project with a FastAPI backend and Supabase.
