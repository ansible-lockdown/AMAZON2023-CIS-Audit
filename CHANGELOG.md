# Amazon 2023 CIS Audit - 26th June 2023

## CIS Benchmark 1.0.0
## 1.3.2 based on v1.0.0

- run_audit.sh: syver default, minimum version 0.16.0
- README: syver requirements and links, contributing section
- CONTRIBUTING.md replaces CONTRIBUTING.rst
- meta: NIST800-53R5 key
- 1.1.3.x-1.1.7.x: mount option tests skipped when the partition is absent
- 1.1.1.x, 1.1.9, 3.1.2-3.1.5: install /bin/true or /bin/false accepted
- 1.2.4: repo file test skipped unless amzn2023cis_enable_repogpg
- 1.3.2: commented AIDE cron lines ignored
- 1.4.1: all grub2 files checked, EFI options checked separately
- 1.6.1.2: BLS kernel arguments checked with grubby
- 1.7.1-1.7.3: banner negations are regexes, escape sequences checked
- 2.2.8: httpd, nginx and nginx-plus each gated on their own variable
- 2.2.15: skipped on mail servers
- 4.2.x: sshd tests read amzn2023cis_sshd_config_file
- 4.2.3: key file globs quoted
- 4.2.16, 4.2.18, 4.2.20: MaxAuthTries, MaxSessions and ClientAlive anchored
- 4.3.3, 5.2.3.3: sudo log path from the role
- 4.3.4: commented !authenticate ignored
- 4.3.5: timestamp_timeout checked in every sudoers file
- 4.5.1: minlen and minclass anchored
- 4.5.3: remember 5 and above accepted
- 4.6.1.5: future change dates checked per account
- 4.6.3: TMOUT checked in every profile file
- 4.6.5: symbolic umask accepted
- 5.1.1.4: rsyslog.d drop-ins checked
- 5.1.1.7, 5.1.2.1.x: skipped on log servers, module() syntax checked
- 5.1.2.1.2: certificate regexes closed
- 5.1.2.5: journald forward test typed
- 5.2.3.x: commented rules no longer pass
- 5.2.3.20: -e 2 matched exactly
- 5.2.4.1-5.2.4.4: whole audit log directory checked
- 5.2.4.8-5.2.4.10: each audit tool checked
- 6.1.1-6.1.9: typed file tests, shadow files mode 0000
- 6.1.12: unowned or ungrouped files found
- 6.1.13: SUID and SGID files reviewed against rpm
- 6.2.4-6.2.7: duplicates sorted before the check
- 6.2.10: interactive user homes only
- 6.2.11: dot file access checked when the role manages it
- 1.4.1: grub.cfg 0600 or more restrictive accepted
- 1.6.1.3, 1.6.1.4: SELinux config patterns anchored
- 1.7.1-1.7.3: banner content checked
- 2.2.18: rsyncd service and rsync-daemon package tested
- 3.2.x, 3.3.x: persisted sysctl values checked
- 3.2.1, 3.3.1, 3.3.2, 3.3.9: IPv6 tests skipped when the kernel has no IPv6
- 4.2.2, 4.2.3: find errors fail the test
- 4.2.5-4.2.20: effective sshd values checked with sshd -T
- 4.6.1.1-4.6.1.3: per-user shadow values checked
- 5.2.1.2, 5.2.1.3: boot entries checked with grubby
- 5.2.3.17: chacl rule key perm_chng
- journald keep-free values 500M and 50M
- README typos and variable names fixed
- .gitignore: vagrant added

## 1.3.1 based on v1.0.0

- 5.1.3: lastlog typo fixed, lastlog/wtmp/btmp checked against benchmark modes
- 4.6.1.4: flags only accounts with no, negative or over-30 inactive value; INACTIVE default range fixed
- 4.6.5: checks login.defs and every shell initialization file for weak umask
- 2.2.17: masked rpcbind.socket accepted (is-enabled exits 1)
- 6.2.2: checks empty password fields, not locked accounts
- 6.1.11: symlinks excluded, sticky-bit directories allowed
- 6.2.10: no false fail without interactive users, pwck exit codes accepted
- 4.3.3: broken sudoers.d check removed
- 4.4.1: skipped unless custom profile create and select are enabled
- 1.6.1.x: goss files renamed to match their control IDs
- 1.7.x, 3.2.x, 5.1.1.1-2: split into one file per control
- 1.7.3: stray "& 6" removed from title
- 2.2.9: cyrus-imapd package name typo, package parent no longer gated on dovecot
- 5.1.1.2: own rule gate and CIS_ID
- 4.2.3: perms test variable typo and 0133 mask
- 4.6.2: benchmark audit commands, exec no longer calls /awk
- 3.4.2.7: exit-status accepts 1 when grep -v returns nothing
- 3.1.1: grub ipv6.disable tests removed, sysctl method only
- 5.2.3.5, 5.2.3.9, 5.2.3.13, 5.2.3.19: rule file patterns accept -k and filtered syscall lists
- 5.2.3.13: b64 rule checked
- 1.6.1.4: getenforce output pattern
- 2.1.2: grep -h so server anchors match
- 4.2.4: directive patterns without colon, gated per variable
- 5.1.1.6: gated on remote_log_server, omfwd target matched
- 2.2.1, 2.2.4, 2.3.3: package names xorg-x11-server-common, dhcp-server, ftp
- 1.1.7.1, 1.2.4, 2.2.1: level_2 gates
- 6.1.10: rpm -Va output piped instead of redirected
- run_audit.sh: os-release fallback for report metadata
- LICENSE: MindPoint Group - A Quantum Sky Company
- 1.1.7.2, 1.1.7.3, 1.6.1.5: blank line after document start
- 1.3.3, 1.4.1, 1.9, 2.1.1-2, 4.2.14, 4.3.5-6, 4.6.1.5, 4.6.6, 5.1.1.1-7, 5.1.2.x, 5.1.3: level_1 gates
- 1.1.3.2-3, 1.1.7.2-3, 1.6.1.5, 4.2.13: meta server level matches benchmark profile
- 1.3.3, 4.2.4, 4.2.14, 4.3.5, 4.4.1-2, 4.6.6, 5.1.2.x, 5.1.3, 5.2.1.4: meta workstation NA
- 1.2.2, 1.2.4: repo file checks work across multiple .repo files
- 1.2.2, 1.2.4: dnf.conf must set the key to 1
- 4.2.14: any CRYPTO_POLICY line fails
- 4.2.19: effective sshd -T value, 1-60 seconds
- 4.3.2: broken sudoers.d check replaced with !use_pty check
- 4.3.2: use_pty accepted in /etc/sudoers or /etc/sudoers.d
- 5.2.4.5-7: benchmark find commands, any non-compliant file fails
- 6.2.1: non-shadowed password fields detected
- 6.2.8: benchmark root PATH checks
- 6.2.9: UID 0 accounts other than root fail
- 6.2.11: .forward, .rhost(s) and loose .netrc files found
- Aug26_align branch
  - 4.4.2: pam_failock -> pam_faillock, repointed to /etc/pam.d files
  - 1.1.7.3: nonosuid -> nosuid
  - 4.5.4: stray space in md5 negation regex
  - 4.3.4: sudoers.d check had 4.3.3 rule ID and title
  - 15 titles realigned to v1.0.0 benchmark, including 6.1.3-6.1.9 and 6.1.11-6.1.12 off-by-one
  - 1.1.9 and 3.1.1 retitled from legacy short forms
  - 6.1.13: SUID and SGID sub-checks disambiguated
  - 4.5.2: faillock.conf deny and unlock_time checks added
  - 4.5.4: libuser.conf and login.defs checks added
  - 4.2.14: /etc/sysconfig/sshd added to exec
  - 1.2.4: yum.conf -> dnf.conf
  - .yamllint: invalid indent-spaces key replaced, repo now lints
  - vars/CIS.yml: comment spacing
  - goss links updated
  - 1.4.1 and 3.3.3: removed blank line before the --- document start
  - .gitignore: secrets, QA artefact and .ansible patterns added

## 2026_MAY_QA2

- 2026 May follow-up QA pass
  - Fixed amzn2023cis_warning_banner typo in vars/CIS.yml: "Authorized uses" -> "Authorized users"
  - Aligned with remediation repo 2026_MAY_QA2

## 1.3.0 based on v1.0.0 - Branch 2026_MAY_QA

- 2026_MAY_QA branch
  - Added missing toggle: amzn2023cis_rule_6_1_13 to vars/CIS.yml
  - Fixed run_audit.sh container OS detection: added /etc/os-release fallback for Amazon Linux
  - Fixed LICENSE company name casing: MindPoint Group (capital P)
  - Aligned with remediation repo v1.3.0 QA pass
  - Fixed cis_4.2.20: ClientAliveInterval/CountMax variable references were swapped
  - Reverted cis_1.7.x permission check paths back to /etc/issue and /etc/issue.net per CIS benchmark (remediation now removes symlinks and writes regular files)
  - Fixed 6.1.x off-by-one: renumbered audit tests cis_6.1.2-12 to cis_6.1.3-13, added new cis_6.1.2 for CIS duplicate /etc/passwd entry (addresses #162)
