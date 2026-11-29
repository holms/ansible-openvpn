# Changelog

## v1.0.0 (2026-11-29)

- Initial Galaxy-ready OpenVPN server role.
- Automatic EasyRSA PKI, server/client certificates, CRL and per-client
  tls-crypt-v2 keys.
- Modern OpenVPN security defaults matching docker-openvpn.
- nftables NAT/forwarding and firewalld integration.
- Compatibility-first kernel data-channel offload handling, with DCO disabled
  by default on OpenVPN 2.6+ and an opt-out for verified capable hosts.
- Molecule coverage for Debian 12/13, Ubuntu 24.04, Rocky Linux 9/10 and
  Fedora 42.
