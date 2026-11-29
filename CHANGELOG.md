# Changelog

## v1.1.0 — 2026-11-29

### Changed

- Controller-side profiles now save under
  `openvpn-clients/<inventory-hostname>/` so running the role against several
  servers no longer overwrites one server's profiles with another's.
- Full-tunnel mode now pushes a blackhole IPv6 configuration so dual-stack
  clients cannot leak IPv6 around the IPv4-only VPN. Opt out with
  `openvpn_block_ipv6: false`.
- `persist-key` is no longer written on OpenVPN 2.7+, where it is deprecated.

### Fixed

- Revoking a client now deletes its `.ovpn` profile and `tls-crypt-v2` key
  from the server and the fetched copy from the controller.
- Revocation detection matches certificate common names exactly instead of
  as a regex.
- Custom `openvpn_port` values are registered with SELinux on the Enterprise
  Linux family when the port is unlabeled; ports already labeled for another
  service produce a warning instead of a startup failure mystery.
- Galaxy import no longer warns about unresolved `containers.podman` modules
  in the Molecule test harness.

### Added

- Molecule now proves a revoked client cannot complete a connection, not
  just that its certificate index entry flipped to `R`.
- CI covers TCP mode end-to-end on Rocky Linux 9.
- Tags now trigger an automatic Galaxy import workflow (requires a
  `GALAXY_API_KEY` repository secret).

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
