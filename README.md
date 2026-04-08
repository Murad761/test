# SRT205 Automation Project — CIS Hardening with Ansible

**Course:** SRT205 — Deployment Automation  
**Institution:** Seneca Polytechnic  
**Team:** arobins4 (Team Lead), mousmand (Ubuntu Specialist), [Windows Specialist], [Amazon Specialist]

---

## Overview

This project automates CIS benchmark hardening across three operating systems using Ansible roles. It implements security controls for Ubuntu 22.04, Windows Server 2012 R2, and Amazon Linux 2, with automated compliance reporting generated via Jinja2 templates.

---

## Repository Structure

```
srt205-project/
├── main.yml                          # Master playbook — runs all roles
├── ansible.cfg                       # Ansible configuration
├── inventory/
│   ├── hosts.ini                     # Managed node definitions
│   ├── host_vars/
│   │   └── project_win01.yml         # Windows WinRM connection settings
│   └── group_vars/
│       └── windows/
│           └── vault.yml             # Ansible Vault encrypted credentials
├── roles/
│   ├── cis_ubuntu/                   # Ubuntu 22.04 CIS hardening
│   ├── cis_windows/                  # Windows Server 2012 R2 CIS hardening
│   ├── cis_amazon/                   # Amazon Linux 2 CIS hardening
│   └── audit_compliance/             # Compliance checks + Jinja2 report
├── report/                           # Generated compliance report artifacts
└── .gitignore
```

---

## Managed Nodes

| Host | OS | IP Address | User |
|------|----|------------|------|
| project_ubuntu01 | Ubuntu 22.04 LTS | 192.168.202.20 | mousmand |
| project_win01 | Windows Server 2012 R2 | 192.168.202.21 | administrator |
| project_amazon01 | Amazon Linux 2 | 192.168.202.22 | ec2-user |

---

## CIS Controls Implemented

### Ubuntu 22.04 — `cis_ubuntu` (CIS Benchmark v2.0.0)

| # | Control |
|---|---------|
| 1 | Disable root SSH login |
| 2 | Set SSH idle timeout (ClientAliveInterval 300) |
| 3 | Limit SSH authentication attempts (MaxAuthTries 4) |
| 4 | Enable and configure UFW firewall |
| 5 | Enable ASLR (kernel.randomize_va_space = 2) |
| 6 | Restrict ptrace scope |
| 7 | Install and enable auditd |
| 8 | Harden /etc/passwd and /etc/shadow permissions |
| 9 | Configure password aging (MAX 90, MIN 7, WARN 14) |
| 10 | Blacklist USB storage module |
| 11 | Set authorized use login banner |
| 12 | Disable Ctrl+Alt+Delete reboot |
| 13 | Restrict cron access to root only |
| 14 | Remove telnet |

### Windows Server 2012 R2 — `cis_windows` (CIS Benchmark v1.0.0)

| # | Control |
|---|---------|
| 1 | Set account lockout threshold to 5 attempts |
| 2 | Set lockout duration and reset window to 15 minutes |
| 3 | Disable Guest account |
| 4 | Enable password complexity requirements |
| 5 | Set maximum password age to 60 days |
| 6 | Set minimum password length to 14 characters |
| 7 | Enable Windows Firewall on all profiles |
| 8 | Set machine inactivity lock timeout to 15 minutes |
| 9 | Hide last signed-in username on login screen |

### Amazon Linux 2 — `cis_amazon` (CIS Benchmark v3.0.0)

| # | Control |
|---|---------|
| 1 | Disable root SSH login |
| 2 | Set SSH idle timeout |
| 3 | Limit SSH authentication attempts (MaxAuthTries 4) |
| 4 | Enable and configure firewalld |
| 5 | Enable ASLR |
| 6 | Install and enable auditd |
| 7 | Harden /etc/passwd permissions |
| 8 | Harden /etc/shadow permissions |
| 9 | Configure password aging (PASS_MAX_DAYS 90) |
| 10 | Blacklist USB storage module |

---

## Secret Management

Windows credentials are encrypted using **Ansible Vault**:

```bash
# Encrypt the vault file
ansible-vault encrypt inventory/group_vars/windows/vault.yml

# View encrypted content
ansible-vault view inventory/group_vars/windows/vault.yml
```

The vault password file (`vault-pass.txt`) is excluded from version control via `.gitignore`. Never commit it to the repository.

---

## Running the Playbook

### Prerequisites

```bash
pip install pywinrm
ansible-galaxy collection install community.windows
ansible-galaxy collection install ansible.posix
```

### Run Full Hardening

```bash
ansible-playbook -i inventory/hosts.ini main.yml
```

### Run a Single Role

```bash
# Ubuntu only
ansible-playbook -i inventory/hosts.ini main.yml --limit Ubuntu

# Windows only
ansible-playbook -i inventory/hosts.ini main.yml --limit windows

# Amazon only
ansible-playbook -i inventory/hosts.ini main.yml --limit Amazon
```

### Run Compliance Report Only

```bash
ansible-playbook -i inventory/hosts.ini main.yml --limit Ubuntu
```

The compliance report is saved to `/tmp/compliance_report.md` on the Ubuntu node.

---

## Compliance Reporting

The `audit_compliance` role checks 5 key controls on the Ubuntu node and generates a Markdown report using a Jinja2 template:

| Control Checked | Pass Condition |
|-----------------|----------------|
| SSH root login disabled | `PermitRootLogin no` in sshd_config |
| UFW firewall active | `ufw status` returns active |
| auditd running | `systemctl is-active auditd` returns active |
| ASLR enabled | `kernel.randomize_va_space = 2` |
| SSH MaxAuthTries set | `MaxAuthTries 4` in sshd_config |

---

## Error Handling

- The `cis_amazon` role uses `block/rescue` for firewalld installation to handle package manager failures.
- The `cis_amazon` role uses `assert` to validate SSH hardening was applied correctly.
- The `audit_compliance` role uses `ignore_errors: yes` so a single failed check does not stop report generation.

---

## Team Responsibilities

| Member | Role | Scope |
|--------|------|-------|
| arobins4 | Team Lead | audit_compliance, integration, vault, repo management |
| mousmand | Ubuntu Specialist | cis_ubuntu |
| [member 3] | Windows Specialist | cis_windows |
| [member 4] | Amazon Specialist | cis_amazon |
