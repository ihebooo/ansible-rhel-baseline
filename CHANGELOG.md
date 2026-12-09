# Changelog

All notable changes to this role are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the role uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-12-09

First release.

### Added

- OS check: the role runs only on RHEL-compatible systems, version 8 and 9.
- Admin users from `rhel_baseline_admins` with their SSH keys (the list replaces `authorized_keys`),
  `state: absent` to remove a user, and a sudoers drop-in for the admin group validated with
  `visudo -cf`.
- SSH hardening through `/etc/ssh/sshd_config.d/01-baseline.conf`: keys only, no root login, limited
  tries and login time, idle sessions dropped, optional `AllowGroups` and banner; every change
  validated with `sshd -t`; a lockout guard when passwords are turned off.
- firewalld: default zone, services and ports from variables (permanent and runtime), SSH always open,
  `cockpit` closed by default.
- chrony: own NTP servers first, pools as fallback, configuration checked with `chronyd -p`.
- journald: persistent storage with a size limit, free-space reserve and optional maximum age.
- auditd: rules with keys for logins, `sudo`, sudoers and changes in `/etc`, extra rules, optional
  immutable mode; rules installed but not loaded inside containers.
- Optional `dnf-automatic`: daily security (or all) updates, applied or only downloaded.
- CI: yamllint, ansible-lint, and Molecule on Rocky Linux 9 and AlmaLinux 9 with an idempotence test
  and a verify step that checks every setting on the running system.

[Unreleased]: https://github.com/ihebooo/ansible-rhel-baseline/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/ihebooo/ansible-rhel-baseline/releases/tag/v0.1.0
