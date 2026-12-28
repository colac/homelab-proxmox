# [2.6.0](https://github.com/colac/homelab-proxmox/compare/v2.5.1...v2.6.0) (2026-12-28)

### Bug Fixes

* **dns:** end the ntfy and doorbell checks cleanly on a fresh Pi ([1f636fd](https://github.com/colac/homelab-proxmox/commit/1f636fd7ee83c04d3ac77844317d5fb7d1c529bd))

### Features

* **ansible:** add agent_access, a limited account for AI agents ([91391ce](https://github.com/colac/homelab-proxmox/commit/91391cee3f8c505aabcccf12f497ca5bf4f6f697))
* **dns:** add the Raspberry Pi's first-boot files ([f1474d5](https://github.com/colac/homelab-proxmox/commit/f1474d532e2f1297e906413f5e3072f34d40b83f))
* **dns:** deploy the Pi's notification services and the agent account ([f9bc41a](https://github.com/colac/homelab-proxmox/commit/f9bc41a5bc1ff9072b3f610fa752cf21b56a2511))
* **dns:** generate the ntfy credentials ([8f5b232](https://github.com/colac/homelab-proxmox/commit/8f5b2329de051e25c49caf9fe9ea1648a8bc97ea))
* **proxmox:** replace mcp@pve with homelab-agent@pve ([9802cd6](https://github.com/colac/homelab-proxmox/commit/9802cd628bca0560421a2f48f5695948a70a9b4e))
* **truenas:** resolve through the Raspberry Pi first ([455818b](https://github.com/colac/homelab-proxmox/commit/455818b052afd8a27b21b15cf0c4700847ca2614))
* **update:** cover the Raspberry Pi and refuse risky removals ([4a64013](https://github.com/colac/homelab-proxmox/commit/4a640133ad3ca297258eab5fd2861f3d9286dd77))

## [2.5.1](https://github.com/colac/homelab-proxmox/compare/v2.5.0...v2.5.1) (2026-11-10)


### Bug Fixes

* **truenas:** run site.yml when truenas:play is given no playbook ([cfb337e](https://github.com/colac/homelab-proxmox/commit/cfb337e342645e3ef3b929559fbe72c5f29de842))

# [2.5.0](https://github.com/colac/homelab-proxmox/compare/v2.4.0...v2.5.0) (2026-11-10)


### Features

* **truenas:** declare system settings and issue the web UI's certificate ([b8f8d89](https://github.com/colac/homelab-proxmox/commit/b8f8d893ae5b0cbece741baae56aa72b2e9c1f02))

# [2.4.0](https://github.com/colac/homelab-proxmox/compare/v2.3.0...v2.4.0) (2026-11-08)


### Features

* **update:** reboot the Proxmox host; add TrueNAS updates and update skills ([e531437](https://github.com/colac/homelab-proxmox/commit/e5314378af30b78fa5c66b748a989bf991c4deec))

# [2.3.0](https://github.com/colac/homelab-proxmox/compare/v2.2.3...v2.3.0) (2026-10-28)


### Features

* **base-vm:** start vms when the proxmox node boots ([68d5ffe](https://github.com/colac/homelab-proxmox/commit/68d5ffe6a614235facfea191d1f6a7d44219c85c))

## [2.2.3](https://github.com/colac/homelab-proxmox/compare/v2.2.2...v2.2.3) (2026-10-24)


### Bug Fixes

* **truenas:** take daily snapshots even when media is unchanged ([49e24c4](https://github.com/colac/homelab-proxmox/commit/49e24c4a8814c63987eaa55e24525deac15837e9))

## [2.2.2](https://github.com/colac/homelab-proxmox/compare/v2.2.1...v2.2.2) (2026-10-23)


### Bug Fixes

* **ansible:** don't count apt's phased or kept-back packages as pending ([a1b0311](https://github.com/colac/homelab-proxmox/commit/a1b0311a49e51febaddecc5c186df5430bc94c0e))
* **ansible:** keep the update plan and guest list when --limit is used ([8158bb9](https://github.com/colac/homelab-proxmox/commit/8158bb90cf1bc498784d2f12c89ebaaae87c1ae6))
* **packer:** write unattended-upgrades' origins as real placeholders ([f8c2bae](https://github.com/colac/homelab-proxmox/commit/f8c2baee0c411098ad0d4b43a7b05e02fe379be2))

## [2.2.1](https://github.com/colac/homelab-proxmox/compare/v2.2.0...v2.2.1) (2026-10-23)


### Bug Fixes

* **ansible:** never sudo on the controller in the update playbook ([fddaab7](https://github.com/colac/homelab-proxmox/commit/fddaab725a60fdc040d58bf2b2080568f3fd7589))

# [2.2.0](https://github.com/colac/homelab-proxmox/compare/v2.1.0...v2.2.0) (2026-10-23)


### Bug Fixes

* **scripts:** report a disk with smart disabled as unknown, not failed ([149dffa](https://github.com/colac/homelab-proxmox/commit/149dffa3a6d6f87c1062f3f265e2d34075310182))


### Features

* **ansible:** add the update procedure every repo runs for its machines ([f6101bc](https://github.com/colac/homelab-proxmox/commit/f6101bc6d31f471b4d8acc577e3ce9f9d410a332))
* **dns:** give the pi-hole container 1 gb and list it as an agent target ([3262cfb](https://github.com/colac/homelab-proxmox/commit/3262cfb883cb4669208a3720bc21df58c70afb4a))
* **proxmox:** script the node's api identities, media and config backup ([a90b728](https://github.com/colac/homelab-proxmox/commit/a90b72827aa3b525582464408e9eedb10d4ce25b))
* **truenas:** declare users, shares and the usb backup in ansible ([b700695](https://github.com/colac/homelab-proxmox/commit/b70069551b4f0e6d2b68a999cba11552e66462b3))

# [2.1.0](https://github.com/colac/homelab-proxmox/compare/v2.0.1...v2.1.0) (2026-10-07)


### Bug Fixes

* **packer:** point new templates at the Pi-hole at 192.168.1.153 ([a764071](https://github.com/colac/homelab-proxmox/commit/a76407186f1378d28d802d508bc563013ff8b514))


### Features

* **dns:** run the LAN's Pi-hole as code in core ([9c90aee](https://github.com/colac/homelab-proxmox/commit/9c90aee76605931f634e047570de9357a128880f))

## [2.0.1](https://github.com/colac/homelab-proxmox/compare/v2.0.0...v2.0.1) (2026-10-07)


### Bug Fixes

* **base-vm:** declare Proxmox's unset startup_shutdown values ([95af56d](https://github.com/colac/homelab-proxmox/commit/95af56d3bbdc8c882b63c4b7980304a3b55192c5))
* **base-vm:** move cores and sockets into the cpu block ([a3afce7](https://github.com/colac/homelab-proxmox/commit/a3afce78f4f45faf367d20990b0d33c3b5bb71a0))

# [2.0.0](https://github.com/colac/homelab-proxmox/compare/v1.3.1...v2.0.0) (2026-10-06)


### Code Refactoring

* split monitoring and workloads into their own repos ([aa07fd6](https://github.com/colac/homelab-proxmox/commit/aa07fd6144f82c33759b9562cfb66e93ec445647))


### BREAKING CHANGES

* the Elastic stack moved to homelab-proxmox-monitoring
and Nextcloud/k3s to homelab-proxmox-workloads. Consumers use base-vm
via git::...//terraform/modules/base-vm?ref=vX.Y.Z and colac.homelab
via ansible/requirements.yml at the same tag.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## [1.3.1](https://github.com/colac/homelab-proxmox/compare/v1.3.0...v1.3.1) (2026-09-30)


### Bug Fixes

* **docker_data:** keep containerd images on the data disk ([b7a2742](https://github.com/colac/homelab-proxmox/commit/b7a2742d96a8f8c0db5ee4d0975631d564e1beeb))

# [1.3.0](https://github.com/colac/homelab-proxmox/compare/v1.2.0...v1.3.0) (2026-09-25)


### Features

* single-VM Elastic monitoring stack, SOPS secrets, Ubuntu 26.04 template ([d60dfa9](https://github.com/colac/homelab-proxmox/commit/d60dfa9e340e6a3dbca0f652da2c17f8d8917df9))

# [1.2.0](https://github.com/colac/homelab-proxmox/compare/v1.1.0...v1.2.0) (2026-08-02)


### Features

* deployed nextcloud+TrueNAS(manual) ([e4cc9d7](https://github.com/colac/homelab-proxmox/commit/e4cc9d7ae4e4ad614efafc9f0f585745bbef1bdc))

# [1.1.0](https://github.com/colac/homelab-proxmox/compare/v1.0.0...v1.1.0) (2025-12-08)


### Features

* convert tf to module & docs ([9aaa752](https://github.com/colac/homelab-proxmox/commit/9aaa752200417eab0e0eba4a7d0f4f32cbf12cd0))

# 1.0.0 (2025-12-02)


### Features

* packer+terraform working ([83ce14d](https://github.com/colac/homelab-proxmox/commit/83ce14dfc7e062e05885951aeae762edccf11947))
