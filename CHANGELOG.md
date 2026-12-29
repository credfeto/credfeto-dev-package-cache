# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Host egress firewall (`egress/configure`, `inet dpc_egress`) in observation mode until enforced
- Ingress nftables table (`inet dpc_ingress`) so only the reverse proxies reach the published ports
- Hardened containers in docker-compose.yml with read-only root filesystems and tmpfs scratch mounts
- Hardened containers by dropping all capabilities and setting no-new-privileges, bar devpkg-nginx
- Switched devpkg-nginx to nginxinc/nginx-unprivileged and re-applied cap_drop / no-new-privileges
- Pinned an explicit 1777 mode on devpkg-nginx's tmpfs mounts so they are writable on all hosts
### Added
### Fixed
- Egress refresh asks every fleet DNS server so rotating Akamai NuGet addresses are allowed (#82)
- Egress refresh runs every minute; resolved addresses expire 2 h after last seen (nft timeout, #85)
- FunFair NuGet proxies also rewrite the legacy dash-style S3 endpoint so clients stay on the cache
- install runs the update and prune services as the checkout owner, fixing 200/CHDIR under /root
- Fixed OpenSSL 3.x PKCS12 passphrase compatibility with -legacy in certs/generate; new certs
- Nginx cache directory not given correct ownership on install, causing permission denied errors
- Increased nginx proxy timeouts to 99s on the NuGet/npm cache vhosts, fixing cold-cache 504 errors
- Trimmed trailing whitespace in committed local-dev TLS cert comments so pre-commit passes
- update script failing every run with 'Could not set npm conf permissions' (chmod without sudo)
- certs/generate exports pfx with AES-256-CBC and a SHA-256 MAC, not legacy RC2; pfx re-exported
### Changed
- Cache image pins its apk packages to minor versions (hadolint DL3018)
- Moved sample nuget.config to client-config/nuget.config
- Disabled nginx proxy caching as upstream services handle their own caching
- update script no longer prunes the docker builder or system cache on buildagent-* hosts
- Push development container images to ghcr.io/credfeto and point docker-compose at them.
- Image pruning during update now keeps the latest and highest version tag of each image
- Added watchtower image cleanup and a WATCHTOWER_SCHEDULE cron (replacing WATCHTOWER_POLL_INTERVAL)
- Pinned GitHub Actions uses: references to commit SHAs; enabled Dependabot github-actions updates
- Update egress ranges workflow to use the shared commit action instead of git-auto-commit-action
- Replaced Watchtower with devpkg-update.timer, an hourly ./update at UPDATE_MINUTE (#87)
### Deprecated
### Removed
- devpkg-dozzle viewer, redundant with VictoriaLogs; `./update` removes it, `firewall` closes 8080
### Deployment Changes
- Run `sudo ./install` (or `sudo egress/configure`) once per cache to install the egress firewall

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created