# Ansible Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. Essential Commands
3. Inventory
4. Playbooks
5. Roles
6. Common Modules
7. Variables & Templates
8. Real-World Scenarios

---

## 1. Mental Model

Ansible is like a remote control for servers. You write instructions (playbooks), point them
at servers (inventory), and Ansible SSHs into each one and runs the tasks. No agent needed on
the target servers — just SSH access.

- **Control node** — your machine (where you run Ansible)
- **Managed nodes** — the servers you're configuring
- **Inventory** — the list of servers
- **Playbook** — a YAML file describing what to do
- **Task** — a single action (install a package, copy a file, restart a service)
- **Module** — the tool that performs the action (`apt`, `copy`, `service`, etc.)
- **Role** — a reusable package of tasks, files, and templates (like a Terraform module)

## 2. Essential Commands

```bash
# Test connectivity
ansible all -m ping                        # ping all hosts in inventory
ansible webservers -m ping                 # ping a specific group

# Run ad-hoc commands
ansible all -m shell -a "uptime"           # check uptime on all hosts
ansible all -m apt -a "name=nginx state=present" --become  # install nginx

# Run playbooks
ansible-playbook playbook.yml              # run a playbook
ansible-playbook playbook.yml --check      # dry run (don't actually change anything)
ansible-playbook playbook.yml --diff       # show what changed
ansible-playbook playbook.yml -v           # verbose (add more v's: -vvv)
ansible-playbook playbook.yml --limit web1 # only run on specific host
ansible-playbook playbook.yml --tags setup # only run tagged tasks

# Inventory
ansible-inventory --list                   # show inventory as JSON
ansible-inventory --graph                  # show inventory as tree

# Vault (secrets)
ansible-vault create secrets.yml           # create encrypted file
ansible-vault edit secrets.yml             # edit encrypted file
ansible-vault encrypt existing.yml         # encrypt a plain file
ansible-vault decrypt secrets.yml          # decrypt (careful!)
ansible-playbook playbook.yml --ask-vault-pass  # prompt for vault password
```

## 3. Inventory

### Static inventory (INI format)
```ini
# inventory/hosts
[webservers]
web1 ansible_host=10.0.1.10
web2 ansible_host=10.0.1.11

[dbservers]
db1 ansible_host=10.0.2.10

[production:children]
webservers
dbservers

[all:vars]
ansible_user=deploy
ansible_ssh_private_key_file=~/.ssh/deploy_key
```

### Static inventory (YAML format)
```yaml
# inventory/hosts.yml
all:
  children:
    webservers:
      hosts:
        web1:
          ansible_host: 10.0.1.10
        web2:
          ansible_host: 10.0.1.11
    dbservers:
      hosts:
        db1:
          ansible_host: 10.0.2.10
  vars:
    ansible_user: deploy
```

## 4. Playbooks

### Basic playbook
```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes                          # run as root (sudo)

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600         # don't update if refreshed in last hour

    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Copy nginx config
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/default
      notify: Restart nginx              # trigger handler if this changes

    - name: Ensure nginx is running
      service:
        name: nginx
        state: started
        enabled: yes                     # start on boot

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

### Handlers
Handlers only run when notified (when a task actually changes something). They run once at
the end of the play, even if notified multiple times. Perfect for restarting services only
when config files change.

### Conditionals and loops
```yaml
tasks:
  # Only run on Ubuntu
  - name: Install packages (Debian/Ubuntu)
    apt:
      name: "{{ item }}"
      state: present
    loop:
      - nginx
      - certbot
      - htop
    when: ansible_os_family == "Debian"

  # Only run on RHEL/CentOS
  - name: Install packages (RHEL)
    yum:
      name: "{{ item }}"
      state: present
    loop:
      - nginx
      - certbot
      - htop
    when: ansible_os_family == "RedHat"
```

## 5. Roles

Roles organize tasks, templates, variables, and handlers into reusable units.

### Role structure
```
roles/
└── webserver/
    ├── tasks/
    │   └── main.yml         # tasks to execute
    ├── handlers/
    │   └── main.yml         # handlers
    ├── templates/
    │   └── nginx.conf.j2    # Jinja2 templates
    ├── files/
    │   └── index.html       # static files to copy
    ├── vars/
    │   └── main.yml         # role variables
    ├── defaults/
    │   └── main.yml         # default variable values (lowest priority)
    └── meta/
        └── main.yml         # role dependencies
```

### Using roles in a playbook
```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  roles:
    - common              # base config for all servers
    - webserver           # nginx + app setup
    - monitoring-agent    # install prometheus node exporter
```

## 6. Common Modules

| Module | What it does | Example |
|--------|-------------|---------|
| `apt` / `yum` | Install packages | `apt: name=nginx state=present` |
| `copy` | Copy files to remote | `copy: src=app.conf dest=/etc/app/` |
| `template` | Copy + variable substitution | `template: src=app.conf.j2 dest=/etc/app/` |
| `service` | Start/stop/restart services | `service: name=nginx state=restarted` |
| `file` | Create dirs, set permissions | `file: path=/var/log/app state=directory` |
| `user` | Manage user accounts | `user: name=deploy groups=sudo` |
| `lineinfile` | Edit a single line in a file | `lineinfile: path=/etc/ssh/sshd_config regexp='^PermitRootLogin' line='PermitRootLogin no'` |
| `shell` / `command` | Run arbitrary commands | `shell: "docker compose up -d"` |
| `git` | Clone/update repos | `git: repo=https://... dest=/opt/app` |
| `cron` | Manage cron jobs | `cron: name="backup" minute="0" hour="2" job="/opt/backup.sh"` |
| `docker_container` | Manage Docker containers | `docker_container: name=app image=myapp:latest` |

## 7. Variables & Templates

### Variable precedence (simplified, low to high)
1. Role defaults (`defaults/main.yml`)
2. Inventory variables
3. Playbook variables
4. Role variables (`vars/main.yml`)
5. Extra vars (`-e "var=value"`) — highest priority, always wins

### Jinja2 templates
```nginx
# templates/nginx.conf.j2
server {
    listen {{ nginx_port | default(80) }};
    server_name {{ server_name }};

    location / {
        proxy_pass http://{{ app_host }}:{{ app_port }};
    }

    {% if enable_ssl %}
    listen 443 ssl;
    ssl_certificate {{ ssl_cert_path }};
    ssl_certificate_key {{ ssl_key_path }};
    {% endif %}
}
```

## 8. Real-World Scenarios

### "Configure a new server from scratch"
1. Add the server to your inventory
2. Test connectivity: `ansible new-server -m ping`
3. Run the common role (users, SSH hardening, packages)
4. Run the application-specific role
5. Verify: `ansible new-server -m shell -a "systemctl status nginx"`

### "Update config across all servers"
1. Update the template or variable
2. Run in check mode first: `ansible-playbook site.yml --check --diff`
3. Review the diff output
4. Apply: `ansible-playbook site.yml`
5. Handlers will restart services only where config actually changed

### "I need to run a one-off command on all servers"
```bash
# Check disk space everywhere
ansible all -m shell -a "df -h /"

# Restart a service on web servers
ansible webservers -m service -a "name=nginx state=restarted" --become
```
