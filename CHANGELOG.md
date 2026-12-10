# Changelog

## [0.2.0](https://github.com/zyx1121/pve/compare/v0.1.0...v0.2.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* a version 1 profile is refused. Move the node keys under `nodes.<name>` and add `default_node`.

### Features

* manage several standalone Proxmox nodes (0.2.0) ([#7](https://github.com/zyx1121/pve/issues/7)) ([7580e1d](https://github.com/zyx1121/pve/commit/7580e1d1ef861b6f18a092a162c679aff70569cf))


### Bug fixes

* **dns:** refuse edits dnsmasq would not serve and verify each change (0.1.1) ([#3](https://github.com/zyx1121/pve/issues/3)) ([823b6c5](https://github.com/zyx1121/pve/commit/823b6c5a9de18bff3f3025e395e6d70aa6abdee3))
* **dns:** validate hosts, write the hosts file in place, verify destroy (0.1.2) ([#5](https://github.com/zyx1121/pve/issues/5)) ([7acbf3e](https://github.com/zyx1121/pve/commit/7acbf3e188308cc0d61e343e0da3f0ec0efc98c3))
* name the configured host in the node status hint ([#1](https://github.com/zyx1121/pve/issues/1)) ([8ffa96b](https://github.com/zyx1121/pve/commit/8ffa96b8fed22c800a3198809a032a3a41fed982))


### Continuous integration

* align with the house repo standard ([#8](https://github.com/zyx1121/pve/issues/8)) ([de71320](https://github.com/zyx1121/pve/commit/de71320557d07d49b393b2d40aae74ecca2e7463))
