# ansible-rhel-baseline

[![CI](https://github.com/ihebooo/ansible-rhel-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/ihebooo/ansible-rhel-baseline/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An Ansible role that turns a fresh RHEL-compatible server (RHEL, Rocky Linux, AlmaLinux 8 and 9)
into a hardened, ready-to-use baseline: the settings I apply to every new server, in one role.

**Status:** work in progress, built one small step a day. Every step is tested with Molecule in CI.

## Usage

```yaml
- hosts: new_servers
  become: true
  roles:
    - role: rhel_baseline
      vars:
        rhel_baseline_ssh_keys_in_place: true   # see "SSH" below
```

## What it does

### SSH

A drop-in file, `/etc/ssh/sshd_config.d/01-baseline.conf`, read before the distribution's own
settings. Each change is checked with `sshd -t` before sshd reloads, so a typo never takes SSH down.

- no root login, no password or keyboard-interactive login: **keys only**
- 3 authentication tries, 30 s to log in, idle sessions dropped after 15 min without an answer
- no X11 forwarding; optional `AllowGroups` and login banner
- on EL8, adds the `Include` line that RHEL 9 already has

**Lockout guard:** with passwords off, the role stops unless you set
`rhel_baseline_ssh_keys_in_place: true`, so you confirm that the people who need access have a key.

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

## Development

```bash
pip install ansible-core molecule "molecule-plugins[docker]"
molecule test        # Rocky Linux 9 container with systemd
```

## License

[MIT](LICENSE)
