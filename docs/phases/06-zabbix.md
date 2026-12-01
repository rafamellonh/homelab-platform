# Phase 6 — Infrastructure monitoring with Zabbix

## 1. Goal

Monitor the whole lab infrastructure with Zabbix 8.0 LTS, installed and configured as code with Ansible:

| What | How | Where |
|---|---|---|
| Zabbix Server, frontend and database | Role `zabbix_server` | `zbx-01` |
| Every VM | Role `zabbix_agent` + autoregistration | all VMs |
| Proxmox cluster, nodes, VMs and storage | Template *Proxmox VE by HTTP* (API, read-only token) | host `CL-QBC` |
| Proxmox nodes (OS, disk health, CPU temperature) | Role `zabbix_agent` + SMART + user parameter | `srv01`, `srv02` |

Kubernetes monitoring starts in [Phase 7](07-kubernetes.md), and Prometheus/Grafana in [Phase 10](10-observability.md).
Zabbix covers hosts, VMs and hardware.

## 2. Prerequisites

- [Phase 4](04-terraform.md): `zbx-01` (`192.168.2.181`, 2 vCPU, 4 GB RAM, 50 GB disk)
- [Phase 5](05-ansible.md): Ansible on `mgmt-01`, roles `common` and `ssh_hardening` applied to every VM
- [Phase 3](03-first-vm.md): Technitium DNS and NetBox on `tools-01`

### References

| Topic | Link |
|---|---|
| Zabbix 8.0 installation from packages | https://www.zabbix.com/documentation/8.0/en/manual/installation/install/packages |
| Zabbix autoregistration | https://www.zabbix.com/documentation/8.0/en/manual/discovery/auto_registration |
| Ansible Vault | https://docs.ansible.com/ansible/latest/vault_guide/index.html |
| `community.postgresql` collection | https://docs.ansible.com/ansible/latest/collections/community/postgresql/index.html |
| Proxmox user management (`pveum`) | https://pve.proxmox.com/wiki/User_Management |

## 3. Step by step

### 3.1 Version: Zabbix 8.0 LTS

Zabbix 8.0 LTS was released in November 2026, during this phase. It was chosen instead of 7.0 LTS:
full support until November 2029 and limited support until November 2031, while the full support of 7.0
ends in mid-2027. The upgrade practice of the project happens with Kubernetes in Phase 7.

The version lives in one variable per role (`zabbix_server_version`, `zabbix_agent_version`), and only the
repository URL depends on it.

### 3.2 Ansible Vault

The role needs one secret, the database password. It is stored encrypted in the repository with Ansible Vault.

The Vault password stays outside the repository, on mgmt-01, and in the password manager:

```bash
mkdir -p ~/.ansible
openssl rand -base64 32 > ~/.ansible/vault_pass
chmod 600 ~/.ansible/vault_pass
```

`ansible.cfg`:

```ini
[defaults]
inventory = inventories/lab/hosts.yml
remote_user = rafael
interpreter_python = auto_silent
vault_password_file = ~/.ansible/vault_pass
```

The encrypted file, created from `ansible/` (where `ansible.cfg` is read):

```bash
mkdir -p inventories/lab/group_vars/monitoring
ansible-vault create inventories/lab/group_vars/monitoring/vault.yml
```

```yaml
vault_zabbix_db_password: "<openssl rand -base64 24>"
```

`inventories/lab/group_vars/monitoring/vars.yml` (plain text):

```yaml
zabbix_server_db_password: "{{ vault_zabbix_db_password }}"
```

- `group_vars/monitoring/` applies to every host in the `monitoring` group, that is, `zbx-01`.
- The `vault_` prefix is a convention: `vars.yml` shows that the variable exists, and only the value is encrypted.
- `vault.yml` is committed: without the Vault password its content cannot be read.

### 3.3 DNS

In Technitium, a CNAME `zabbix.rafaelmellonh.com.br` → `zbx-01.rafaelmellonh.com.br`.
The service name is separate from the VM name: if Zabbix moves to another VM, only the CNAME changes.

### 3.4 Structure

```
ansible/
├── ansible.cfg
├── requirements.yml
├── site.yml
├── inventories/
│   └── lab/
│       ├── hosts.yml
│       └── group_vars/
│           ├── monitoring/
│           │   ├── vars.yml
│           │   └── vault.yml        # encrypted
│           └── proxmox/
│               └── vars.yml
└── roles/
    ├── zabbix_server/
    │   ├── defaults/main.yml
    │   ├── handlers/main.yml
    │   ├── tasks/main.yml
    │   └── templates/zabbix.conf.php.j2
    └── zabbix_agent/
        ├── defaults/main.yml
        ├── handlers/main.yml
        └── tasks/main.yml
```

`community.postgresql` was added to `requirements.yml` and installed with
`ansible-galaxy collection install -r requirements.yml` (see section 5).

### 3.5 Role `zabbix_server`

`roles/zabbix_server/defaults/main.yml`:

```yaml
zabbix_server_version: "8.0"
zabbix_server_db_name: zabbix
zabbix_server_db_user: zabbix
zabbix_server_name: zabbix.rafaelmellonh.com.br
zabbix_server_repo_url: "https://repo.zabbix.com/zabbix/{{ zabbix_server_version }}/release/ubuntu/pool/main/z/zabbix-release"
zabbix_server_frontend_name: homelab-platform
```

Every variable starts with the role name (`ansible-lint` rule `var-naming[no-role-prefix]`): all variables share
one namespace, and the prefix avoids collisions between roles.

`roles/zabbix_server/tasks/main.yml`, in four parts.

**Repository and packages:**

```yaml
- name: Install zabbix repo
  ansible.builtin.apt:
    deb: "{{ zabbix_server_repo_url }}/zabbix-release_latest+ubuntu{{ ansible_facts['distribution_version'] }}_all.deb"

- name: Install Zabbix server, frontend and postgresql
  ansible.builtin.apt:
    name:
      - postgresql
      - zabbix-server-pgsql
      - zabbix-frontend-php
      - php8.3-pgsql
      - zabbix-nginx-conf
      - zabbix-sql-scripts
      - python3-psycopg2
      - acl
      - zabbix-get
    update_cache: true
```

- `deb:` installs the `zabbix-release` package straight from the URL. It only adds the official repository.
- `update_cache: true` runs `apt update` before installing, so apt sees the new repository (see section 5).
- `python3-psycopg2` is used by the `community.postgresql` modules. `acl` lets Ansible become an unprivileged
  user (`postgres`, `zabbix`). `zabbix-get` tests agents from the command line.

**Database:**

```yaml
- name: Create zabbix database user
  community.postgresql.postgresql_user:
    name: "{{ zabbix_server_db_user }}"
    password: "{{ zabbix_server_db_password }}"
  become: true
  become_user: postgres
  no_log: true

- name: Create zabbix database
  community.postgresql.postgresql_db:
    name: "{{ zabbix_server_db_name }}"
    owner: "{{ zabbix_server_db_user }}"
  become: true
  become_user: postgres

- name: Check if zabbix schema is imported
  ansible.builtin.command: psql -d {{ zabbix_server_db_name }} -tAc "SELECT to_regclass('public.users')"
  become: true
  become_user: postgres
  register: zabbix_server_schema
  changed_when: false

- name: Import Zabbix schema
  ansible.builtin.shell: |
    set -o pipefail
    zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | psql -q -d {{ zabbix_server_db_name }}
  args:
    executable: /bin/bash
  become: true
  become_user: zabbix
  when: zabbix_server_schema.stdout == ""
  changed_when: true
```

- `no_log: true` keeps the password out of the output.
- The schema import is a `shell` task, so it is made idempotent by hand: it only runs when the `users` table does
  not exist yet.
- The import runs as the OS user `zabbix`, which PostgreSQL maps to the database user `zabbix` (*peer*
  authentication), so the tables are created with the right owner.
- `set -o pipefail`: without it, a failure of `zcat` would be hidden by the exit code of `psql`.

**Configuration and services:**

```yaml
- name: Configure zabbix server database connection
  ansible.builtin.lineinfile:
    path: /etc/zabbix/zabbix_server.conf
    regexp: "^#?\\s*{{ item.key }}="
    line: "{{ item.key }}={{ item.value }}"
  loop:
    - { key: DBName, value: "{{ zabbix_server_db_name }}" }
    - { key: DBUser, value: "{{ zabbix_server_db_user }}" }
    - { key: DBPassword, value: "{{ zabbix_server_db_password }}" }
  no_log: true
  notify: Restart zabbix-server

- name: Configure Nginx
  ansible.builtin.lineinfile:
    path: /etc/zabbix/nginx.conf
    regexp: "{{ item.regexp }}"
    line: "{{ item.line }}"
  loop:
    - { regexp: '^#?\s*listen\s', line: '        listen          80;' }
    - { regexp: '^#?\s*server_name\s', line: '        server_name     {{ zabbix_server_name }};' }
  notify: Restart nginx

- name: Remove nginx default site
  ansible.builtin.file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: Restart nginx

- name: Enable and start Zabbix services
  ansible.builtin.service:
    name: "{{ item }}"
    state: started
    enabled: true
  loop:
    - zabbix-server
    - nginx
    - php8.3-fpm
```

- `lineinfile` + `regexp` matches the commented line of the package file (`# DBPassword=`) and the configured
  line, so it never duplicates it.
- The Nginx default site also listens on port 80. Without it, `http://192.168.2.181` also reaches Zabbix.

**Frontend:**

```yaml
- name: Configure Zabbix Frontend
  ansible.builtin.template:
    src: zabbix.conf.php.j2
    dest: /etc/zabbix/web/zabbix.conf.php
    owner: www-data
    group: www-data
    mode: "0600"
    backup: true
  no_log: true
```

`roles/zabbix_server/templates/zabbix.conf.php.j2` (only the active lines of the file created by the web
installer):

```php
<?php
// {{ ansible_managed }}

$DB['TYPE']                = 'POSTGRESQL';
$DB['SERVER']              = 'localhost';
$DB['PORT']                = '0';
$DB['DATABASE']            = '{{ zabbix_server_db_name }}';
$DB['USER']                = '{{ zabbix_server_db_user }}';
$DB['PASSWORD']            = '{{ zabbix_server_db_password }}';
$DB['SCHEMA']              = '';

$DB['ENCRYPTION']          = false;
$DB['KEY_FILE']            = '';
$DB['CERT_FILE']           = '';
$DB['CA_FILE']             = '';
$DB['VERIFY_HOST']         = false;
$DB['CIPHER_LIST']         = '';

$DB['VAULT']               = '';
$DB['VAULT_URL']           = '';
$DB['VAULT_PREFIX']        = '';
$DB['VAULT_DB_PATH']       = '';
$DB['VAULT_TOKEN']         = '';
$DB['VAULT_APP_ROLE_ID']   = '';
$DB['VAULT_APP_SECRET_ID'] = '';
$DB['VAULT_CERT_FILE']     = '';
$DB['VAULT_KEY_FILE']      = '';

$ZBX_SERVER_NAME           = '{{ zabbix_server_frontend_name }}';
$IMAGE_FORMAT_DEFAULT      = IMAGE_FORMAT_PNG;

$SSO['CERT_STORAGE']       = 'database';

$ZBX_SERVER_TLS['ACTIVE']              = false;
$ZBX_SERVER_TLS['CA_FILE']             = '';
$ZBX_SERVER_TLS['KEY_FILE']            = '';
$ZBX_SERVER_TLS['CERT_FILE']           = '';
$ZBX_SERVER_TLS['CERTIFICATE_ISSUER']  = '';
$ZBX_SERVER_TLS['CERTIFICATE_SUBJECT'] = '';
```

- The first install used the web installer once. Its file was then turned into this template, so a rebuild
  ([Phase 13](13-rebuild.md)) does not depend on the browser, and the database password lives in one place (Vault).
- Owner `www-data` and mode `0600` are the same as the installer's: only PHP reads the file.
- The time zone and theme chosen in the installer are stored in the database, not in this file.

`roles/zabbix_server/handlers/main.yml`:

```yaml
- name: Restart zabbix-server
  ansible.builtin.service:
    name: zabbix-server
    state: restarted

- name: Restart nginx
  ansible.builtin.service:
    name: nginx
    state: restarted
```

### 3.6 First login

`http://zabbix.rafaelmellonh.com.br`, user `Admin`, password `zabbix`. The password was changed right away
(*User settings → Profile*) and stored in the password manager.

### 3.7 Role `zabbix_agent`

Zabbix Agent 2 on every host. It works in two directions:

| | Passive (`Server`) | Active (`ServerActive`) |
|---|---|---|
| Who connects | the server | the agent |
| Port | 10050 on the host | 10051 on `zbx-01` |
| The parameter says | who may ask for data | where to send data |

The lab uses the **active** templates: the agent sends its data, and it also announces itself to the server,
which is what autoregistration needs. `Server` is kept for `zabbix_get` tests.

`roles/zabbix_agent/defaults/main.yml`:

```yaml
zabbix_agent_version: "8.0"
zabbix_agent_os: "{{ ansible_facts['distribution'] | lower }}"
zabbix_agent_os_version: "{{ ansible_facts['distribution_version'] if zabbix_agent_os == 'ubuntu' else ansible_facts['distribution_major_version'] }}"
zabbix_agent_repo_url: "https://repo.zabbix.com/zabbix/{{ zabbix_agent_version }}/release/{{ zabbix_agent_os }}/pool/main/z/zabbix-release"
zabbix_agent_server: zabbix.rafaelmellonh.com.br
zabbix_agent_host_metadata: linux
zabbix_agent_smart: false
zabbix_agent_cpu_temperature: false
```

- The same role serves the Ubuntu VMs and the Debian Proxmox nodes. The repository file names differ:
  `zabbix-release_latest+ubuntu24.04_all.deb` (full version) and `zabbix-release_latest+debian13_all.deb`
  (major version only; the fact `distribution_version` is `13.7` on the nodes).
- `zabbix_agent_server` is the service name, not an IP: the agent resolves it at start.
- `zabbix_agent_smart` and `zabbix_agent_cpu_temperature` are off by default and enabled only for the Proxmox
  nodes (section 3.11).

`roles/zabbix_agent/tasks/main.yml` (first part; SMART and temperature in section 3.11):

```yaml
- name: Install Zabbix repository
  ansible.builtin.apt:
    deb: "{{ zabbix_agent_repo_url }}/zabbix-release_latest+{{ zabbix_agent_os }}{{ zabbix_agent_os_version }}_all.deb"

- name: Install Zabbix agent 2
  ansible.builtin.apt:
    name: zabbix-agent2
    update_cache: true

- name: Configure zabbix agent 2
  ansible.builtin.lineinfile:
    path: /etc/zabbix/zabbix_agent2.conf
    regexp: "^#?\\s*{{ item.key }}="
    line: "{{ item.key }}={{ item.value }}"
  loop:
    - { key: Server, value: "{{ zabbix_agent_server }}" }
    - { key: ServerActive, value: "{{ zabbix_agent_server }}" }
    - { key: Hostname, value: "{{ inventory_hostname }}" }
    - { key: HostMetadata, value: "{{ zabbix_agent_host_metadata }}" }
  notify: Restart zabbix-agent2

- name: Enable and start zabbix agent 2
  ansible.builtin.service:
    name: zabbix-agent2
    state: started
    enabled: true
```

- `Hostname` is the inventory name, the same name the host gets in Zabbix.
- `HostMetadata` is the label the agent sends when it announces itself; autoregistration filters on it.
- The regex `^#?\s*Server=` does not match `ServerActive=`, and `^#?\s*HostMetadata=` does not match
  `HostMetadataItem=`: both require the `=` right after the name.

`roles/zabbix_agent/handlers/main.yml`:

```yaml
- name: Restart zabbix-agent2
  ansible.builtin.service:
    name: zabbix-agent2
    state: restarted
```

### 3.8 Playbook

`site.yml`:

```yaml
- name: Base configuration
  hosts: all:!proxmox
  become: true
  roles:
    - common
    - ssh_hardening

- name: Kubernetes prerequisites
  hosts: k8s
  become: true
  roles:
    - k8s_prereqs

- name: Zabbix Server
  hosts: monitoring
  become: true
  roles:
    - role: zabbix_server
      tags: zabbix_server

- name: Zabbix agent
  hosts: all
  become: true
  roles:
    - role: zabbix_agent
      tags: zabbix_agent
```

- `all:!proxmox`: every host except the Proxmox nodes (section 3.11). `common` and `ssh_hardening` must not change
  SSH, time sync and automatic upgrades on the hypervisors.

```bash
ansible-lint
ansible-playbook site.yml --limit zbx-01 --tags zabbix_server
ansible-playbook site.yml --limit zbx-01 --tags zabbix_agent
ansible-playbook site.yml --tags zabbix_agent
```

### 3.9 Autoregistration

The agent does not create anything in Zabbix by itself. Instead of adding every host by hand, an
autoregistration action creates them when the agents announce themselves.

*Alerts → Actions → Autoregistration actions → Create action*:

| Tab | Setting | Value |
|---|---|---|
| Action | Name | `Linux autoregistration` |
| Action | Condition | *Host metadata* contains `linux` |
| Operations | Operation 1 | *Add host* |
| Operations | Operation 2 | *Add to host group*: `Linux servers` |
| Operations | Operation 3 | *Link template*: `Linux by Zabbix agent active` |

After the agents restarted with `HostMetadata=linux`, the six VMs appeared in *Data collection → Hosts* within
two minutes, with the interface `192.168.2.18x:10050` taken from the connection.

The default host **Zabbix server** (`127.0.0.1`) was deleted: the agent only accepts connections from the
`Server` address, and `zbx-01` registers itself under its own name. That host also carried the template
**Zabbix server health** (internal metrics: caches, queues, processes), which was linked again to `zbx-01`.
The dashboard widgets that pointed to the deleted host were changed to `zbx-01`.

### 3.10 Proxmox API

The template *Proxmox VE by HTTP* reads the cluster, nodes, VMs and storage from the Proxmox API.
On `srv01` (permissions are cluster-wide):

```bash
pveum user add zabbix@pve --comment "Zabbix - homelab-platform"
pveum aclmod / -user zabbix@pve -role PVEAuditor
pveum user token add zabbix@pve monitoring --privsep 0
pveum user permissions zabbix@pve --path /
```

- A dedicated user, as for Terraform, with the built-in read-only role `PVEAuditor`.
- The token secret is shown only once; it is kept in the password manager.

In Zabbix, one host for the whole cluster, without interfaces (the items are *HTTP agent* items run by the server):

| Setting | Value |
|---|---|
| Host name | `CL-QBC` |
| Template | `Proxmox VE by HTTP` |
| Host group | `Hypervisors` |
| `{$PVE.URL.HOST}` | `srv01.rafaelmellonh.com.br` |
| `{$PVE.URL.PORT}` | `8006` |
| `{$PVE.TOKEN.ID}` | `zabbix@pve!monitoring` |
| `{$PVE.TOKEN.SECRET}` | token secret, macro type *Secret text* |

Low-level discovery then created one set of discovery rules per node (`Node [srv01]`, `Node [srv02]`) and the
items of every VM and storage.

### 3.11 Agent on the Proxmox nodes

The API shows Proxmox from the outside. The agent on the nodes adds the operating system, disk health and CPU
temperature. Differences from the VMs: Debian 13 instead of Ubuntu, no `sudo`, no `rafael` user.

**SSH from mgmt-01**, with the root password once:

```bash
ssh-copy-id root@srv01.rafaelmellonh.com.br
ssh-keyscan -H srv01 srv02 >> ~/.ssh/known_hosts
ssh root@srv01 hostname && ssh root@srv02 hostname
```

`/root/.ssh/authorized_keys` is a link to `/etc/pve/priv/authorized_keys`, which is shared by the cluster:
adding the key on `srv01` is enough for both nodes.

**Inventory** (`hosts.yml`, at the same level as the other groups):

```yaml
    proxmox:
      hosts:
        srv01:
        srv02:
```

`inventories/lab/group_vars/proxmox/vars.yml`:

```yaml
ansible_user: root
zabbix_agent_smart: true
zabbix_agent_cpu_temperature: true
```

Before running anything, the targets of every play were checked:

```bash
ansible-playbook site.yml --list-hosts
```

Only the play *Base configuration* used `hosts: all`, and it was changed to `all:!proxmox` (section 3.8).

**SMART and CPU temperature** (end of `roles/zabbix_agent/tasks/main.yml`):

```yaml
- name: Install SMART tools
  ansible.builtin.apt:
    name:
      - smartmontools
      - sudo
  when: zabbix_agent_smart

- name: Allow zabbix agent to run smartctl
  ansible.builtin.copy:
    dest: /etc/sudoers.d/zabbix-smartctl
    content: "zabbix ALL=(ALL) NOPASSWD: /usr/sbin/smartctl\n"
    owner: root
    group: root
    mode: "0440"
    validate: visudo -cf %s
  when: zabbix_agent_smart

- name: Add CPU temperature user parameter
  ansible.builtin.copy:
    dest: /etc/zabbix/zabbix_agent2.d/cpu-temperature.conf
    content: |
      UserParameter=cpu.temperature,for z in /sys/class/thermal/thermal_zone*; do [ "$(cat $z/type)" = x86_pkg_temp ] && awk '{print $1/1000}' $z/temp; done
    owner: root
    group: root
    mode: "0644"
  when: zabbix_agent_cpu_temperature
  notify: Restart zabbix-agent2
```

- **SMART:** the Agent 2 SMART plugin calls `smartctl`, which needs root. The agent runs as `zabbix`, so a
  `sudoers` rule allows that single command, without a password.
- `validate: visudo -cf %s` checks the file before it is written: a broken `sudoers` file can lock `sudo`.
- **CPU temperature:** there is no built-in item. The user parameter reads the sensor `x86_pkg_temp` (Intel
  package temperature) and converts millidegrees to °C. The zone is found by type, not by number: the
  number (`thermal_zone3` today) can change after a kernel or BIOS update.

**Zabbix side:**

- Both nodes registered themselves through the same autoregistration action (`HostMetadata=linux`).
- Template **SMART by Zabbix agent 2 active** linked to `srv01` and `srv02`.
- Own template **CPU temperature by Zabbix agent active**, group `Templates/homelab-platform`:

| Setting | Value |
|---|---|
| Item name / key | `CPU package temperature` / `cpu.temperature` |
| Item type | Zabbix agent (active), Numeric (float), units `°C`, interval `1m` |
| Trigger | `min(/CPU temperature by Zabbix agent active/cpu.temperature,5m)>85`, severity High |

`min(...,5m)>85` only fires when the temperature stayed above 85 °C for five minutes, so short peaks are ignored.
Both CPUs (i5-7500T, i3-9100T) throttle close to 100 °C.

### 3.12 NetBox

*IPAM → Service templates*: `Zabbix agent`, TCP `10050`, applied to the six VMs and the two Proxmox nodes.

*IPAM → Services* on `zbx-01` (`192.168.2.181`):

| Name | Protocol | Port | Description |
|---|---|---|---|
| Zabbix web | TCP | 80 | Zabbix 8.0 frontend (Nginx) - zabbix.rafaelmellonh.com.br |
| Zabbix server | TCP | 10051 | Receives data from active agents |
| PostgreSQL | TCP | 5432 | Zabbix database (local connections only) |

NetBox has no CNAME field, so the service name is recorded in the description.

## 4. Validation

### Zabbix Server

```bash
ansible zbx-01 -b -m command -a "grep -E '^DB(Name|User)=' /etc/zabbix/zabbix_server.conf"
ansible zbx-01 -b -m command -a "nginx -t"
ansible zbx-01 -m command -a "systemctl is-active zabbix-server nginx php8.3-fpm"
curl -sI http://zabbix.rafaelmellonh.com.br | head -1
```

`HTTP/1.1 200 OK`. Before the frontend was configured, the answer was `302 Found` to `setup.php` (the web installer).

Dashboard: *Zabbix server is running: Yes*, server and frontend `8.0.0`.

![Zabbix dashboard](../images/zabbix-dash.png)

### Database

```bash
ansible zbx-01 -b --become-user postgres -m command -a "psql -c '\du zabbix'"
ansible zbx-01 -b --become-user postgres -m command -a "psql -c '\l zabbix'"
```

### Agents

```bash
ansible all -m command -a "systemctl is-active zabbix-agent2"
ansible all -b -m command -a "grep -E '^(Server|ServerActive|Hostname|HostMetadata)=' /etc/zabbix/zabbix_agent2.conf"
ansible zbx-01 -m shell -a 'for h in mgmt-01 zbx-01 tools-01 k8s-cp-01 k8s-worker-01 k8s-worker-02 srv01 srv02; do echo "$h: $(zabbix_get -s $h -k agent.hostname)"; done'
```

Every host answers with its own name: the agent listens on 10050, accepts the server and has the right `Hostname`.

*Host availability* shows the hosts as *Unknown*: that widget measures passive checks, which the active templates
do not use. The data arrives (*Latest data*, *Top hosts by CPU utilization*).

### Proxmox nodes

```bash
ansible proxmox -m command -a "smartctl --scan"
ansible proxmox -m command -a "su -s /bin/sh zabbix -c 'sudo -n /usr/sbin/smartctl --scan'"
ansible zbx-01 -m command -a "zabbix_get -s srv01 -k smart.disk.discovery"
ansible zbx-01 -m shell -a 'for h in srv01 srv02; do echo "$h: $(zabbix_get -s $h -k cpu.temperature)"; done'
```

`smartctl` finds `/dev/nvme0` on `srv01` and `/dev/sda` on `srv02`, also as user `zabbix` through `sudo -n`.

### Failure test

`k8s-worker-02` (no workload yet) was stopped and started again from `srv02`:

```bash
qm shutdown 184
qm status 184
qm start 184
```

The problems appeared in *Monitoring → Problems* for `k8s-worker-02` (agent) and `CL-QBC` (VM not running), and
were resolved automatically after the VM started again (*Show → History*). The API detects a stopped VM faster
than the active agent, whose triggers wait for missing data before firing.

### Summary

| Check | Expected | Result |
|---|---|---|
| Lint | `Passed` | ✅ |
| Vault | `vault.yml` encrypted, password outside the repository | ✅ |
| Services on `zbx-01` | `zabbix-server`, `nginx`, `php8.3-fpm` active | ✅ |
| Frontend | `200 OK`, no web installer | ✅ |
| Zabbix server running | `Yes`, version 8.0.0 | ✅ |
| Agents | `active` and `zabbix_get` on 8 hosts | ✅ |
| Autoregistration | 8 hosts created without manual steps | ✅ |
| Proxmox API | `CL-QBC` with nodes, VMs and storage discovered | ✅ |
| SMART | disks discovered on both nodes | ✅ |
| CPU temperature | value in °C on both nodes | ✅ |
| Failure test | problem raised and resolved automatically | ✅ |
| NetBox | services on `zbx-01`, agent on 8 hosts | ✅ |
| Idempotency | `changed=0` on the second run | ✅ |

## 5. Issues found and how they were solved

### `ansible-vault` asked for a new Vault password

**Cause:** the command ran from the home directory, so `ansible.cfg` (and `vault_password_file`) was not read,
and the relative path would have created the file outside the repository.

**Solution:** `Ctrl+C`, then run every Ansible command from `ansible/`.
`ansible-config dump --only-changed` shows which configuration is in use.

### `expected dicts but got a 'dict' and a '_AnsibleTaggedStr'`

**Cause:** `vault.yml` held a plain string instead of `key: value`.

**Solution:** `ansible-vault edit` with `vault_zabbix_db_password: "<password>"` (space after `:`, value in
quotes because base64 can contain `+`, `/` and `=`).

### `'zabbix_server_db_password' is undefined`

**Cause:** after the role variables were renamed with the role prefix, `group_vars` still defined the old name.

**Solution:** renamed the variable in `group_vars/monitoring/vars.yml`. `ansible-lint` does not catch this, since it
checks the role without the inventory. A quick check before running:
`ansible zbx-01 -m assert -a "that='zabbix_server_db_password | length > 0'"`.

### `No package matching 'zabbix-server-pgsql' is available`

**Cause:** the repository was installed, but `apt update` did not run before the packages.

**Solution:** `update_cache: true` on the package task. The `deb:` task itself does not need it: it downloads the
file directly from the URL.

### `couldn't resolve module/action 'community.postgresql.postgresql_user'`

**Cause:** same as in Phase 5: the `pipx` ansible-lint does not see the collections bundled with the PPA package.

**Solution:** `community.postgresql` in `requirements.yml` and `ansible-galaxy collection install -r requirements.yml`.

### `partial-become` and `no-changed-when`

**Cause:** `become_user` without `become` at the same level, and a `shell` task with no `changed_when`.

**Solution:** `become: true` next to every `become_user` (the play value is not visible from the task), and
`changed_when: true` on the schema import, which only runs when there is something to change.

### `Unable to use '/var/lib/zabbix/.ansible/tmp' as temporary directory`

**Cause:** the home directory of the `zabbix` user is not writable by it.

**Solution:** none needed. Ansible falls back to `/tmp` and the task works. The warning only appears when the
schema import runs.

### `Zabbix agent is not available` on the default host

**Cause:** the default host *Zabbix server* polls `127.0.0.1`, and the agent only accepts the `Server` address.

**Solution:** deleted the default host; `zbx-01` registers itself through autoregistration.

### Missing internal metrics and broken widgets after deleting the default host

**Symptom:** dashboard widgets with *No permissions to referred object or it does not exist!*, and *Values per
second* without data.

**Cause:** the default host carried the template *Zabbix server health*, and the dashboard widgets pointed to it.

**Solution:** linked *Zabbix server health* to `zbx-01` and changed every widget to `zbx-01`.

### Technitium admin password forgotten

**Solution:** stopped the container, renamed `auth.config` to `resetadmin.config` in the Technitium volume and
started it again: the `admin` user is reset to the default password, which was changed right away. Zones and
records are not affected. The lab DNS is down while the container is stopped.

### Agent role: Ubuntu-only repository URL

**Cause:** the Proxmox nodes run Debian 13, and the repository layout differs (`debian13` vs `ubuntu24.04`).

**Solution:** `zabbix_agent_os` and `zabbix_agent_os_version` built from the facts. An ad-hoc
`ansible ... -m debug` cannot show them, because role `defaults` only exist while the role runs: the facts were
checked with `ansible srv02,zbx-01 -m setup -a "filter=ansible_distribution*"`.

### Typos caught by `ansible-lint` or by the first run

| Symptom | Cause | Solution |
|---|---|---|
| Role not found / `role-name` | Folder `zabbix-server` with a hyphen | Renamed to `zabbix_server` |
| `yaml[line-length]` | Repository URL over 160 characters | Base URL moved to a variable |
| `var-naming[no-role-prefix]` | Role variables without the role prefix | Renamed to `zabbix_server_*` / `zabbix_agent_*` |
| `yaml[trailing-spaces]` | Spaces at the end of a line | `sed -i 's/[[:space:]]*$//'` |
| Nothing ran, `changed=0` | Tag typed as `zabbx_server` | `--list-tags` shows the existing tags |
| `'zabbix_version' is undefined` | Old name left inside the URL variable | `grep -rn` for old names after a rename |
| `zabbix_agent_version` undefined | Line deleted while editing `defaults` | Restored the variable |
| `No package matching 'zabbix_server_pgsql'` | Underscores in a package name | Package names use hyphens |
| `mapping values are not allowed` | Extra `:` at the end of a `when` line | Removed it |
| `Unsupported parameters ... when` | `when` indented inside the module | `when` at task level (2 spaces) |
| `No such file or directory: /bib/bash` | Typo in `executable` | `/bin/bash` |
| `No such file or directory: visduo` | Typo in `validate` | `visudo`; nothing was written |

## 6. Future improvements

- Autoregistration action, own templates and dashboards as code: export to `zabbix/templates/` in the repository,
  or manage them through the API with the `community.zabbix` collection
- NetBox services created by Ansible (`netbox.netbox` collection) instead of by hand
- Zabbix database on a dedicated `community.postgresql` configuration (`pg_hba.conf`, tuning)
- Proxmox API through both nodes (today only `srv01`; if it is down, the cluster view is lost)
- HTTPS on the frontend (local CA), as for the other internal consoles
- Alert delivery (e-mail or chat) for High and Disaster problems
- Separate metadata per group (for example `linux k8s`) to link extra templates automatically
- Migrate `apt_repository` to `deb822_repository` in `k8s_prereqs` (deprecated in ansible-core 2.25)
