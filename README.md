# ansible-rhel-baseline

[![CI](https://github.com/ihebooo/ansible-rhel-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/ihebooo/ansible-rhel-baseline/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An Ansible role that turns a fresh RHEL-compatible server (RHEL, Rocky Linux, AlmaLinux 8 and 9)
into a hardened, ready-to-use baseline: the settings I apply to every new server, in one role.

**Status:** [`v0.1.0`](https://github.com/ihebooo/ansible-rhel-baseline/releases/tag/v0.1.0), the first
release. Every setting is tested with Molecule in CI on Rocky Linux 9 and AlmaLinux 9.
What changed between versions: [CHANGELOG](CHANGELOG.md).

## Requirements

- Ansible (`ansible-core`) 2.15 or newer on the control node
- the `ansible.posix` collection (firewalld): `ansible-galaxy collection install -r requirements.yml`
- target: RHEL, Rocky Linux or AlmaLinux 8 or 9; the role stops on anything else
- `become: true`: every task changes system files

## Install

```yaml
# requirements.yml in your project
roles:
  - name: rhel_baseline
    src: https://github.com/ihebooo/ansible-rhel-baseline.git
    scm: git
    version: v0.1.0
collections:
  - name: ansible.posix
```

```bash
ansible-galaxy install -r requirements.yml
```

## Usage

```yaml
- hosts: new_servers
  become: true
  roles:
    - role: rhel_baseline
      vars:
        rhel_baseline_admins:
          - name: alice
            ssh_keys: ["ssh-ed25519 AAAA... alice@laptop"]
          - name: bob
            ssh_keys: ["ssh-ed25519 AAAA... bob@laptop"]
          - name: carol          # left the team
            state: absent
        rhel_baseline_sudo_nopasswd: true
        rhel_baseline_firewall_services: [https]
        rhel_baseline_chrony_servers: [ntp1.example.com, ntp2.example.com]
```

Run it on a test server first with `--check --diff` to see every file it would change.

## What it does

Each section below lists **every** variable of that part, its default and what it changes. All of
them are in [`defaults/main.yml`](defaults/main.yml), with a comment on each.

### Admin users and sudo

- one admin group (`admins` by default) that may use sudo, through `/etc/sudoers.d/90-baseline-admins`,
  checked with `visudo -cf` before it is installed (a broken sudoers file can lock you out of root)
- each admin in `rhel_baseline_admins` is created in that group with their SSH keys; the list
  **replaces** their `authorized_keys`, so a removed key really stops working
- `state: absent` removes a user who left (their home directory is kept for review)
- users are handled **before** SSH, so the keys are in place before passwords are turned off

| Variable | Default | Meaning |
|---|---|---|
| `rhel_baseline_admin_group` | `admins` | group allowed to use sudo |
| `rhel_baseline_admins` | `[]` | `name`, `ssh_keys`, optional `password_hash`, `state` |
| `rhel_baseline_sudo_nopasswd` | `false` | sudo without a password (needed when admins have keys but no password) |

CI logs in as the test admin **over SSH with her key** and runs `sudo`, checks that a password login
is refused, and that the removed user is gone.

### SSH

A drop-in file, `/etc/ssh/sshd_config.d/01-baseline.conf`, read before the distribution's own
settings. Each change is checked with `sshd -t` before sshd reloads, so a typo never takes SSH down.

- no root login, no password or keyboard-interactive login: **keys only**
- 3 authentication tries, 30 s to log in, idle sessions dropped after 15 min without an answer
- no X11 forwarding; optional `AllowGroups` and login banner
- on EL8, adds the `Include` line that RHEL 9 already has

**Lockout guard:** with passwords off, the role stops unless at least one admin in
`rhel_baseline_admins` has `ssh_keys`, or you set `rhel_baseline_ssh_keys_in_place: true` to confirm
that the people who need access already have a key.

| Variable | Default | Meaning |
|---|---|---|
| `rhel_baseline_ssh_port` | `22` | SSH port |
| `rhel_baseline_ssh_permit_root_login` | `"no"` | `no`, `prohibit-password` or `yes` |
| `rhel_baseline_ssh_password_authentication` | `false` | allow passwords |
| `rhel_baseline_ssh_keys_in_place` | `false` | you confirm keys are in place (lockout guard) |
| `rhel_baseline_ssh_allow_groups` | `[]` | only these groups may log in; empty = everyone |
| `rhel_baseline_ssh_max_auth_tries` | `3` | tries per connection |
| `rhel_baseline_ssh_login_grace_time` | `30` | seconds to finish logging in |
| `rhel_baseline_ssh_client_alive_interval` / `_count_max` | `300` / `3` | drop dead sessions |
| `rhel_baseline_ssh_x11_forwarding` | `false` | X11 forwarding |
| `rhel_baseline_ssh_banner` | `""` | text shown before login |

CI checks the settings sshd **really uses**, with `sshd -T`.

### Firewall (firewalld)

- firewalld installed, enabled and running; the default zone set from a variable
- services and ports opened from variables, **permanent and runtime at once**, so a reboot or a
  `firewall-cmd --reload` gives the same rules
- SSH (on `rhel_baseline_ssh_port`) is **always** opened first, before anything is closed, so the run
  never cuts off the session it is using
- `cockpit`, which RHEL opens by default, is closed unless you list it

| Variable | Default | Meaning |
|---|---|---|
| `rhel_baseline_firewall_enabled` | `true` | manage firewalld |
| `rhel_baseline_firewall_default_zone` | `public` | default zone |
| `rhel_baseline_firewall_services` | `[]` | services to open, e.g. `[https, postgresql]` |
| `rhel_baseline_firewall_ports` | `[]` | ports to open, e.g. `["8443/tcp"]` |
| `rhel_baseline_firewall_remove_services` | `[cockpit]` | services to close |

The role needs the `ansible.posix` collection: `ansible-galaxy collection install -r requirements.yml`.

### Time sync (chrony)

- `/etc/chrony.conf` written from a template and checked with `chronyd -p` before it is installed
- your own NTP servers first (`prefer`), the public pool as a fallback; the role stops if both are empty
- the clock is stepped right after boot when it is far off, then only slewed; `rtcsync` keeps the
  hardware clock in step

| Variable | Default | Meaning |
|---|---|---|
| `rhel_baseline_chrony_enabled` | `true` | manage chrony |
| `rhel_baseline_chrony_servers` | `[]` | your NTP servers, e.g. `[ntp1.example.com]` |
| `rhel_baseline_chrony_pools` | `[pool.ntp.org]` | fallback pools |
| `rhel_baseline_chrony_makestep_threshold` | `1.0` | seconds off before the clock is stepped |

CI checks the zone, services and ports firewalld **really applies** (runtime and permanent must match),
and that chronyd runs with the configured server listed before the pool.

### Journal (systemd-journald)

- a drop-in, `/etc/systemd/journald.conf.d/50-baseline.conf`: `Storage=persistent`, so the logs from
  before a crash or reboot are still in `/var/log/journal`
- a size limit (1 GB by default) and a minimum of free space it always leaves on `/var`; optional
  maximum age

| Variable | Default | Meaning |
|---|---|---|
| `rhel_baseline_journald_enabled` | `true` | manage journald |
| `rhel_baseline_journald_system_max_use` | `1G` | most disk space the journal may use |
| `rhel_baseline_journald_system_keep_free` | `2G` | free space the journal always leaves |
| `rhel_baseline_journald_max_retention` | `""` | e.g. `3month`; empty = limited by size only |

### Audit rules (auditd)

`/etc/audit/rules.d/50-baseline.rules`, loaded with `augenrules --load` (auditd refuses
`systemctl restart`). Each rule has a key, so `ausearch -k <key> -i` finds the events:

| Key | What is recorded |
|---|---|
| `logins` | writes to `lastlog`, `wtmp` and `btmp`: logins and failed logins |
| `sudo` | every command a real user (auid >= 1000) runs through `sudo` |
| `sudoers` | changes to `/etc/sudoers` and `/etc/sudoers.d/` |
| `etc_changes` | every write or attribute change under `/etc` |

| Variable | Default | Meaning |
|---|---|---|
| `rhel_baseline_auditd_enabled` | `true` | install auditd and the rules |
| `rhel_baseline_auditd_load_rules` | `true`, `false` in containers | start auditd and load the rules now |
| `rhel_baseline_auditd_extra_rules` | `[]` | more rule lines |
| `rhel_baseline_auditd_immutable` | `false` | add `-e 2`: rules locked until the next reboot |

In a container the kernel's audit system belongs to the host, so auditd cannot run there; the role
detects this, installs the rules and enables auditd, and they load on a real boot.

### Automatic updates (dnf-automatic), optional

Off by default. When on, the daily `dnf-automatic.timer` downloads and applies **security** updates
(or every update with `rhel_baseline_auto_updates_type: default`). Nothing reboots the server.

| Variable | Default | Meaning |
|---|---|---|
| `rhel_baseline_auto_updates_enabled` | `false` | install and enable dnf-automatic |
| `rhel_baseline_auto_updates_type` | `security` | `security` or `default` (every update) |
| `rhel_baseline_auto_updates_apply` | `true` | `false`: only download them |

CI checks that journal files really land in `/var/log/journal`, that the rules file has every rule
and auditd is enabled, and that the dnf-automatic timer is active with security updates applied.

## Why these defaults

The defaults are the safe choice for a server that is reachable over the network; each one can be
relaxed with its variable when a server really needs it.

| Default | Why |
|---|---|
| keys only, no root login | passwords can be guessed or reused; a key cannot be brute-forced, and with no direct root login every action is tied to a named admin (and to `auid` in the audit log) |
| validate before install (`sshd -t`, `visudo -cf`, `chronyd -p`) | a typo in `sshd_config` or `sudoers` can lock everyone out of a remote server; a file that fails the check is never written |
| lockout guard | turning passwords off before anyone has a key is the classic way to lose a server; the role refuses until it sees a key or you confirm |
| users before SSH, SSH port opened before anything is closed | the run must never cut off the connection it is using |
| `authorized_keys` replaced, not appended | a key removed from the list must stop working, otherwise old keys stay valid forever |
| `cockpit` closed | RHEL opens it by default even when nothing listens; every open port is attack surface |
| own NTP servers first, pool as fallback | correct time is needed for logs, Kerberos, TLS and database replication; internal servers often cannot reach the internet |
| persistent journal with a size limit | the logs from before a crash are the ones you need; the limit keeps `/var` from filling up |
| audit rules with keys | "who changed this file in `/etc`, who ran this `sudo` command" must have an answer after the fact |
| automatic updates **off** | applying updates is a change; on database servers it belongs in a maintenance window. Turn it on for servers where security fixes matter more than control |
| immutable audit rules **off** | `-e 2` needs a reboot for every rule change; turn it on when the rules are final |

## Development

```bash
pip install ansible-core molecule "molecule-plugins[docker]"
ansible-galaxy collection install -r requirements.yml
molecule test        # Rocky Linux 9 container with systemd
MOLECULE_IMAGE=almalinux/9-init:latest molecule test   # the same on AlmaLinux 9
```

`molecule test` applies the role, applies it a second time and fails if anything changed
(idempotence), then `verify.yml` checks every setting on the running system: the effective sshd
configuration (`sshd -T`), an SSH login with a key and with a password, owners and modes of every
file the role writes, firewalld runtime = permanent, chrony sources, journald, audit rules and the
dnf-automatic timer. CI runs it on Rocky Linux 9 and AlmaLinux 9.

## License

[MIT](LICENSE)
