# ansible-openvpn

[![Molecule](https://github.com/holms/ansible-openvpn/actions/workflows/molecule.yml/badge.svg)](https://github.com/holms/ansible-openvpn/actions/workflows/molecule.yml)
[![Galaxy](https://img.shields.io/badge/dynamic/json?label=galaxy&url=https%3A%2F%2Fgalaxy.ansible.com%2Fapi%2Fv1%2Froles%2F43755%2F&query=summary_fields.versions%5B0%5D.name&logo=ansible)](https://galaxy.ansible.com/holms/openvpn)
[![Galaxy downloads](https://img.shields.io/badge/dynamic/json?label=downloads&url=https%3A%2F%2Fgalaxy.ansible.com%2Fapi%2Fv1%2Froles%2F43755%2F&query=download_count&logo=ansible)](https://galaxy.ansible.com/holms/openvpn)

OpenVPN server that works out of the box: install the role on a fresh Linux
VM, cloud server, or Raspberry Pi OS host and get a running modern OpenVPN
server plus a ready-to-import `.ovpn` client profile.

The role reproduces the validated defaults of
[docker-openvpn](https://github.com/holms/docker-openvpn) directly on the host:

- automatic EasyRSA PKI, CA, server certificate and initial client
- per-client `tls-crypt-v2` keys
- TLS 1.2 minimum and AEAD cipher negotiation
- no compression and no legacy BF-CBC fallback
- certificate revocation list checking
- declarative additional clients and revocations
- IPv4 forwarding and nftables masquerade
- firewalld integration when firewalld is active
- generated `.ovpn` files copied back to the Ansible controller

OpenVPN 2.5 or newer is required because `tls-crypt-v2` is used. The tested
platform matrix below already satisfies that requirement.

## Quick start

```yaml
- hosts: vpn
  become: true
  roles:
    - holms.openvpn
```

After the run, the default profile is available on the controller at:

```text
openvpn-clients/<inventory-hostname>/client.ovpn
```

Profiles are stored per target host, so running the role against several
servers never overwrites one server's profiles with another's.

Import that file into OpenVPN Connect or another OpenVPN 2.5+ client. Open or
forward UDP port `1194` in the cloud security group, router, or external
firewall. For a cloud VM the role uses `ansible_host` as the client endpoint;
prefer setting a stable DNS name explicitly:

```yaml
vars:
  openvpn_server_address: vpn.example.com
```

## Supported platforms

| Platform | Versions tested |
|---|---|
| Debian | 12 Bookworm, 13 Trixie |
| Ubuntu | 24.04 Noble |
| Rocky Linux / EL | 9, 10 |
| Fedora | 42 |

Raspberry Pi OS is Debian-based and is expected to follow the corresponding
Debian Bookworm/Trixie support path. IPv4 is supported; IPv6 VPN transport is
currently out of scope.

## Common configuration

| Variable | Default | Description |
|---|---|---|
| `openvpn_server_address` | `{{ ansible_host }}` | DNS name or public IP written to client profiles. |
| `openvpn_proto` | `udp` | `udp` or `tcp`. UDP is recommended. |
| `openvpn_port` | `1194` | Public OpenVPN port. |
| `openvpn_clients` | `[client]` | Active clients to create. One certificate/profile per person or device. |
| `openvpn_revoked_clients` | `[]` | Clients to revoke. Revocation updates the CRL. |
| `openvpn_subnet` | `10.8.0.0/24` | IPv4 VPN subnet, `/8` through `/30`. |
| `openvpn_dns_servers` | `[1.1.1.1, 1.0.0.1]` | DNS servers pushed to clients. |
| `openvpn_full_tunnel` | `true` | Push `redirect-gateway` so client Internet traffic uses the VPN. |
| `openvpn_block_ipv6` | `true` | In full-tunnel mode, blackhole client IPv6 inside the tunnel so dual-stack clients cannot leak IPv6 around the IPv4-only VPN. |
| `openvpn_push_routes` | `[]` | Extra pushed routes such as `192.168.1.0 255.255.255.0`. |
| `openvpn_client_to_client` | `false` | Allow VPN clients to reach each other. |
| `openvpn_enable_nat` | `true` | Enable IPv4 forwarding and nftables masquerade. |
| `openvpn_manage_firewall` | `true` | Configure firewalld when it is active. |
| `openvpn_egress_interface` | default route interface | Interface used for masquerade. Normally auto-detected. |
| `openvpn_key_size` | `3072` | RSA key size. Existing PKI is not regenerated when changed. |
| `openvpn_cert_days` | `3650` | Server/client certificate lifetime. |
| `openvpn_ca_days` | `3650` | CA certificate lifetime. |
| `openvpn_crl_days` | `3650` | Certificate revocation list lifetime. |
| `openvpn_ca_name` | `OpenVPN-CA` | CA common name. |
| `openvpn_fetch_profiles` | `true` | Copy `.ovpn` profiles back to the controller. |
| `openvpn_profile_dir` | `{{ playbook_dir }}/openvpn-clients` | Controller-side profile directory. |
| `openvpn_server_extra_options` | `[]` | Extra raw server configuration lines. |
| `openvpn_client_extra_options` | `[]` | Extra raw client profile lines. |
| `openvpn_disable_dco` | `true` | Disable kernel data-channel offload on OpenVPN 2.6+ for maximum compatibility. Set `false` after verifying kernel DCO support. |

## Client lifecycle

Create clients declaratively:

```yaml
vars:
  openvpn_clients:
    - laptop
    - phone
```

Each profile is generated as `openvpn-clients/<inventory-hostname>/<name>.ovpn`
on the controller and `/etc/openvpn/clients/<name>.ovpn` on the server. Use a
distinct client certificate for every simultaneous device; reusing one
certificate causes sessions to displace each other.

Revoke access explicitly:

```yaml
vars:
  openvpn_clients:
    - laptop
  openvpn_revoked_clients:
    - phone
```

Removing a name from `openvpn_clients` alone does not revoke it. Revocation
blocks new certificate authentication; it does not force-drop an already
connected session. Restarting the OpenVPN service drops active sessions.
The revoked client's `.ovpn` profile and `tls-crypt-v2` key are deleted from
the server, and the fetched copy is deleted from the controller.

## Example playbook

```yaml
- hosts: vpn
  become: true
  vars:
    openvpn_server_address: vpn.example.com
    openvpn_clients:
      - laptop
      - phone
    openvpn_dns_servers:
      - 9.9.9.9
      - 149.112.112.112
  roles:
    - holms.openvpn
```

Split tunnel example:

```yaml
vars:
  openvpn_full_tunnel: false
  openvpn_push_routes:
    - "192.168.10.0 255.255.255.0"
```

## Networking notes

### IPv6

In full-tunnel mode the role pushes a blackhole IPv6 configuration
(`ifconfig-ipv6` plus `redirect-gateway ipv6` with server-side `block-ipv6`)
so dual-stack clients cannot leak IPv6 traffic around the IPv4-only tunnel.
Clients receive ICMPv6 "no route to host" for IPv6 destinations. Set
`openvpn_block_ipv6: false` to disable this. Native IPv6 VPN transport is out
of scope.

### Firewalls

The role installs an independent `ip openvpn` nftables table containing NAT
and forwarding rules and persists it through `openvpn-nftables.service`. It
does not replace or flush other firewall tables. If you manage a host firewall
yourself, allow the OpenVPN port and forwarding to/from the VPN subnet. When
firewalld is active, the role adds the OpenVPN port, places `tun0` in the
trusted zone and enables masquerade.

If you manage the host firewall with the sibling
[holms.nftables](https://galaxy.ansible.com/holms/nftables) role, note that
its input policy is `drop` and a drop in any netfilter hook wins over accepts
in this role's table. Allow the VPN port there:

```yaml
nftables_rules:
  - { name: openvpn, port: 1194, protocol: udp }
```

### SELinux

On the Enterprise Linux family with SELinux enabled, port 1194 udp/tcp works
out of the box because the reference policy already labels it
`openvpn_port_t`. A custom `openvpn_port` is automatically registered with
`semanage` when it is unlabeled. If the port is already labeled for another
service (for example 443/tcp as `http_port_t`), the role leaves the label
untouched and warns, because stealing it would break that service.

IP forwarding is enabled in `/etc/sysctl.d/60-openvpn.conf`. NAT covers the
IPv4 VPN subnet only.

## Security notes

- Keys are passphrase-less because the server is intended to bootstrap
  unattended. Protect the host, root access, backups and fetched profile
  directory. Every `.ovpn` file contains a private key.
- Profiles require OpenVPN 2.5+ clients because `tls-crypt-v2` is used.
- The role does not enable compression or legacy BF-CBC compatibility.
- The EasyRSA CA remains on the server for convenient client lifecycle
  management. High-assurance environments should use an offline CA instead.
- Keep the CA days and certificate validity aligned with your operational
  rotation policy. The role intentionally does not regenerate an existing PKI
  when those variables change.

## Backup and reset

Back up these directories:

```text
/etc/openvpn/easy-rsa
/etc/openvpn/server
/etc/openvpn/clients
```

To completely rebuild the PKI, stop OpenVPN, remove those directories and run
the role again. This invalidates every existing client profile. Do not do it
casually on a production VPN.

## Requirements

- ansible-core 2.16 or newer
- systemd on the managed host
- a Linux kernel with TUN/TAP and nftables support
- EPEL on EL 9/10 (installed automatically when `openvpn_install_epel` is true)

## Development

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r molecule/default/requirements.yml
molecule test
```

Run one platform locally:

```bash
MOLECULE_PLATFORM=molecule-debian12 molecule test
```

## License

MIT
