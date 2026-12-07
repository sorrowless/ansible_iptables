sbog/iptables
=============

Role to install and configure iptables (with optional external SNAT).

#### Requirements

Ansible 2.9

#### Role Variables

```yaml
iptables:
  # Enable whole role
  enabled: yes
  # Flush all rules before adding role ones
  flush_all: yes
  # Allow NTP
  ntp_allowed: yes
  # List of allowed TCP ports
  default_allowed_tcp_ports: [22, 80, 443]
  group_allowed_tcp_ports: []
  host_allowed_tcp_ports: []
  # List of allowed UDP ports
  default_allowed_udp_ports: []
  group_allowed_udp_ports: []
  host_allowed_udp_ports: []
  # Any raw rules can be added
  default_raw_rules: []
  raw_rules: []
  # Deny all which were not explicitly allowed
  deny_all_unallowed: yes
  # Allow ICMP
  icmp_allowed: yes
```

#### External SNAT (optional)

SNAT for VMs behind an external gateway. Disabled by default.

Why: SNAT kept inline in `POSTROUTING` is wiped by `flush_all: yes` (VMs lose
internet), and it clashes with Docker/libvirt/VPN rules. The `20-external-snat`
netfilter-persistent plugin avoids this: it keeps SNAT in its own chain
`EXTERNAL_SNAT` with a single jump from `POSTROUTING`, and re-applies it on
`save`/`start`/`flush`, so SNAT survives `flush_all` and reboot.

For detailed architecture, variable validation, chunking model, and plugin
lifecycle, see [docs/users/external-snat.md](docs/users/external-snat.md) (in Russian).

```yaml
external_snat_enabled: true        # default: false
external_snat_chain: EXTERNAL_SNAT
external_snat_vms_per_ip: 5        # VM addresses per external IP (chunk size)

# Provided by the external gateway role / group_vars / host_vars:
external_interface: enp1s0f0
external_ip: [203.0.113.10, 203.0.113.11]
external_subnet_mask: 28
external_gateway: 203.0.113.1
external_vm_private_subnet: 198.51.100.0/24
external_vm_private_gateway: 198.51.100.1
external_vm_dhcp_start: 198.51.100.10
```

Run it after the network (Netplan) is applied — a separate play, so Netplan
handlers run first:

```yaml
- hosts: hypervisors
  roles: [jony321.foreign_gateway]
- hosts: hypervisors
  roles:
    - role: sorrowless.iptables
      when: [external_interface is defined, external_ip is defined]
```

#### Dependencies

None

#### Example Playbook

```yaml
- name: Run and configure Iptables
  hosts: all
  remote_user: root

  roles:
    - iptables
```

#### License

Apache 2.0

#### Author Information

Stanislaw Bogatkin (https://sbog.ru)
