# SRT205 Project — Presentation Script
**Group 3: Aidan Robins, Murad Ousmand, Sheryar Abbasi, Pobon**
**Total time: ~10 minutes**

---

## SLIDE 1 — Title (AIDAN) (~30 seconds)

Hi everyone, my name is Aidan Robins and I'm the team lead for Group 3. With me are Murad Ousmand, Sheryar Abbasi, and Pobon.

Our project is about automating CIS benchmark hardening across three operating systems using Ansible. CIS stands for Center for Internet Security — they publish security guides used by companies and governments to lock down their servers. Our job was to automate those controls so they apply consistently with a single command.

I'll hand it over to Murad to start.

---

## SLIDE 2 — Project Scope and Goals (MURAD) (~60 seconds)

Thanks Aidan. So the main goal was to automate security hardening across Ubuntu, Windows Server, and Amazon Linux 2.

Instead of manually configuring each server one by one, we wrote Ansible roles that do it automatically. Every time you run the playbook, it applies all the controls and puts the server in a hardened, consistent state.

We split the work by operating system. I handled Ubuntu. Sheryar handled Windows. Pobon handled Amazon Linux. And Aidan as team lead handled the compliance reporting and overall integration.

Each role is based on the official CIS benchmark — Ubuntu v2.0.0, Windows v1.0.0, and Amazon Linux v3.0.0. I'll hand it to Aidan to walk through the repo structure.

---

## SLIDE 3 — Architecture and Repository Structure (AIDAN) (~60 seconds)

Thanks Murad. So here's how the repository is laid out.

The entry point is `main.yml` — the master playbook. When you run it, Ansible goes through each role in order: cis_ubuntu, cis_windows, cis_amazon, and finally audit_compliance at the end.

`ansible.cfg` holds the configuration — inventory path, SSH key, and the vault password file so secrets get decrypted automatically at runtime.

The inventory folder has `hosts.ini` defining all three managed nodes, and `host_vars` for the Windows WinRM connection settings.

Each role lives in its own folder under `roles/`, which kept our work cleanly separated — no one was editing the same files.

You can see the repo structure and main.yml content in the screenshots on the right. I'll pass it to Murad for the Ubuntu controls.

---

## SLIDE 4 — CIS Ubuntu Controls (MURAD) (~90 seconds)

Thanks. So this is my role — `cis_ubuntu`. I implemented 14 controls based on the CIS Ubuntu 22.04 benchmark.

Let me walk through some of the key ones.

First, I disabled root SSH login by setting `PermitRootLogin no` in sshd_config. This means even if someone knows the root password, they can't SSH in directly as root.

I set `MaxAuthTries 4` — after 4 failed login attempts the connection gets dropped, which limits brute-force attacks.

For the firewall I used UFW — deny all incoming by default, only allow SSH. I also enabled ASLR, which randomizes where programs load in memory and makes it much harder to exploit vulnerabilities.

I installed and enabled `auditd` for security event logging, set password aging to expire every 90 days, and blacklisted the USB storage kernel module so USB drives can't auto-mount.

As you can see in the screenshot on the right, all the Ubuntu tasks came back green when we ran the playbook. I'll hand it to Sheryar for Windows.

---

## SLIDE 5 — CIS Windows Controls (SHERYAR) (~60 seconds)

Thanks Murad. My name is Sheryar and I handled the Windows Server role.

Windows Ansible is different from Linux — it uses WinRM for the connection instead of SSH, and all the modules are prefixed with `win_`.

I implemented 9 controls. The account lockout policy locks after 5 failed attempts for 15 minutes, which defends against password guessing. Password complexity is enforced, minimum length is 14 characters, and passwords expire every 60 days.

The Guest account is disabled to reduce the attack surface. Windows Firewall is enabled on all three profiles — Domain, Private, and Public. There's also a registry change that hides the last signed-in username on the login screen, which is a simple but effective privacy control.

The screenshot on the right shows all the Windows tasks completing successfully. I'll pass it to Pobon for Amazon Linux.

---

## SLIDE 6 — CIS Amazon Linux Controls (POBON) (~60 seconds)

Thanks Sheryar. My name is Pobon and I worked on the Amazon Linux 2 role.

Amazon Linux is similar to Ubuntu in some ways but it uses `yum` instead of `apt` and `firewalld` instead of UFW, so the tasks are written differently.

I implemented 10 controls — SSH hardening with root login disabled and MaxAuthTries set to 4, firewalld configured to allow only SSH, ASLR enabled, auditd installed and running, password aging set to 90 days, and USB storage blacklisted.

I also set correct permissions on `/etc/passwd` and `/etc/shadow` to make sure only root can read sensitive files.

One thing I added was an `assert` task at the end that validates the SSH hardening was actually applied. If it fails, the playbook stops and tells you exactly what went wrong.

The screenshot shows all 10 Amazon tasks passing. I'll hand it back to Aidan for the security section.

---

## SLIDE 7 — Security and Secret Management (AIDAN) (~60 seconds)

Thanks Pobon. So for secret management we used Ansible Vault to protect the Windows administrator password.

The password is stored in a file called `vault.yml` inside `group_vars/windows/`. It's encrypted with AES-256 using `ansible-vault encrypt`. When you look at the file in git, all you see is encrypted ciphertext — not the actual password. You can see that in the top screenshot.

In the Windows `host_vars` file, we reference the password as `{{ vault_win_password }}` — a variable Ansible resolves at runtime using the vault key. That's shown in the bottom screenshot.

The vault password file itself — `vault-pass.txt` — is in `.gitignore` so it never gets committed to GitHub. It stays only on the control node.

This means there are zero hardcoded credentials anywhere in the repository, which is how it should be done in a real environment.

---

## SLIDE 8 — Compliance Reporting (AIDAN) (~60 seconds)

After the hardening roles finish, my `audit_compliance` role runs and checks whether the controls actually applied correctly.

It uses the command module to check 5 things: Is root SSH login disabled? Is UFW active? Is auditd running? Is ASLR set to 2? And is MaxAuthTries set to 4?

Each check registers a return code. I use `set_fact` to convert those return codes into true or false variables. Then a Jinja2 template takes all those variables and renders a Markdown report with a pass/fail table.

The screenshot on the right shows the output — all 5 checks passing. The report is saved to `/tmp/compliance_report.md` on the Ubuntu node. In a real environment this kind of report would feed into an audit dashboard or a SIEM. I'll pass it to Sheryar for the errors section.

---

## SLIDE 9 — Error Handling and Troubleshooting (SHERYAR) (~60 seconds)

Thanks Aidan. So we ran into a few issues during the project.

The first was with WinRM on Windows. We kept getting an error — `invalid server_cert_validation mode: ignore`. The fix was to switch from HTTPS to HTTP on port 5985 and use NTLM transport instead, which resolved the connection problem.

On Amazon Linux, the `yum` Ansible module wasn't being detected correctly when installing `firewalld` and `audit`. Pobon fixed this by replacing it with `command: yum install -y` and wrapping it in a `block/rescue` so if the install fails, the playbook handles it gracefully instead of crashing.

For Windows, the `win_security_policy` module rejected the lockout duration setting. I replaced that task with `win_shell: net accounts /lockoutduration:15` which worked correctly.

And on the git side, pushing to the repo gave a refspec error — which Aidan fixed by using `git push origin master:main` explicitly. I'll hand it back to Aidan for the Git section.

---

## SLIDE 10 — Collaboration and Git Workflow (AIDAN) (~45 seconds)

Thanks Sheryar. For collaboration, I created the GitHub repo and shared the URL with the team. Everyone cloned it to their own ControlNode VM.

Because we each owned a separate role folder, there were almost no merge conflicts — our files didn't overlap at all. The screenshot on the right shows the commit history with everyone's contributions.

One important thing — `vault-pass.txt` is in `.gitignore` so it was never committed to GitHub. The README is also fully updated with the project structure, how to run the playbook, and all the controls documented. I'll pass it to Pobon for our final slide.

---

## SLIDE 11 — Lessons Learned and Next Steps (POBON) (~45 seconds)

Thanks Aidan. So a few things we took away from this project.

Cross-platform Ansible is harder than it looks. Windows and Linux use completely different connection methods and modules. You have to think about each OS separately and test each one individually.

Ansible Vault is non-negotiable. Even in a lab, committing a plaintext password to GitHub is a serious mistake. It only takes a few minutes to set up and it keeps your credentials safe.

The `block/rescue` pattern makes playbooks resilient. Instead of the whole run failing on one error, you can catch it and keep going.

And the Jinja2 compliance report gives you documented proof that the controls are active — exactly what an auditor would ask for in a real environment.

For next steps, we would want to expand to more CIS controls, and connect the compliance report to a dashboard that updates automatically after every run.

That's our project — thank you.

---

## Timing Guide

| Slide | Speaker | Target | Cumulative |
|-------|---------|--------|------------|
| 1 — Title | Aidan | 0:30 | 0:30 |
| 2 — Scope | Murad | 1:00 | 1:30 |
| 3 — Architecture | Aidan | 1:00 | 2:30 |
| 4 — Ubuntu | Murad | 1:30 | 4:00 |
| 5 — Windows | Sheryar | 1:00 | 5:00 |
| 6 — Amazon | Pobon | 1:00 | 6:00 |
| 7 — Vault | Aidan | 1:00 | 7:00 |
| 8 — Compliance | Aidan | 1:00 | 8:00 |
| 9 — Errors | Sheryar | 1:00 | 9:00 |
| 10 — Git | Aidan | 0:45 | 9:45 |
| 11 — Lessons | Pobon | 0:45 | 10:30 |
