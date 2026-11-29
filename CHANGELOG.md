# Changelog

## 1.0.0 — unreleased

- Initial Galaxy-ready OpenVPN server role.
- Automatic EasyRSA PKI, server/client certificates, CRL and per-client
  tls-crypt-v2 keys.
- Modern OpenVPN security defaults matching docker-openvpn.
- nftables NAT/forwarding and firewalld integration.
- Molecule coverage for Debian 12/13, Ubuntu 24.04, Rocky Linux 9/10 and
  Fedora 42.
