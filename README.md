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
```

## Development

```bash
pip install ansible-core molecule "molecule-plugins[docker]"
molecule test        # Rocky Linux 9 container with systemd
```

## License

[MIT](LICENSE)
