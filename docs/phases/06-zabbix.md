# Phase 6 — Infrastructure monitoring with Zabbix

## 1. Goal

## 2. Prerequisites

## 3. Step by step

## 4. Validation

![Zabbix dashboard](../images/zabbix-dash.png)

## 5. Issues found and how they were solved

- Vault password prompt: `ansible-vault` run outside `ansible/`, so `ansible.cfg` was not read
- `vault.yml` not a dict: missing space after `:`
- Lint `line-length`: long repository URL moved to a variable
- Lint `var-naming[no-role-prefix]`: role variables renamed to `zabbix_server_*`
- `No package matching 'zabbix-server-pgsql'`: missing `update_cache: true` after adding the repository
- Lint `unknown-module`: `community.postgresql` installed with `ansible-galaxy` (pipx lint did not see the PPA collections)
- Lint `partial-become`: `become: true` next to every `become_user`
- `zabbix_server_db_password is undefined`: `group_vars` still used the old name
- `/var/lib/zabbix` temporary directory warning: harmless, Ansible falls back to `/tmp`

## 6. Future improvements

- `zabbix.conf.php` as a role template (no web wizard)
- Migrate `apt_repository` to `deb822_repository` in `k8s_prereqs`