# credfeto-dev-package-cache

Development package cache

## Install

* Clone repo

```bash
./install
```

Starts the following services

* npm cache using [Verdaccio](https://verdaccio.org/) at <https://npm.local:5555>
* nuget proxy cache using [NuGet Proxy](https://github.com/credfeto/credfeto-nuget-proxy) at <https://api.nuget.local:5555/v3/index.json>
* dotnet install cache using [Cache Proxy](https://github.com/credfeto/credfeto-cache-proxy) at <https://builds.dotnet.local:5555>

## Configuration

Settings are read from a `.env` file in the repository root. Copy [.env.example](.env.example) to `.env` and edit it to override the defaults:

```bash
cp .env.example .env
```

If `update` has already created a `.env`, add the variables you want to override to it instead.

* `UPDATE_MINUTE` - the minute past each hour (`0`-`59`) at which `devpkg-update.timer` runs `update`. Default: the minute of an old `WATCHTOWER_SCHEDULE` in `.env`, else `6`. See [Scheduled updates](#scheduled-updates).

## Scheduled updates

`update` installs and enables `devpkg-update.timer`, which runs `update` as root through `devpkg-update.service` once an hour, at a fixed minute with no random delay. Nothing else updates the containers. It replaces the old `credfeto-package-cache.timer`, which ran `update` every 5 minutes; `update` removes that timer.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new `update` once.
2. When run by hand, or when the pull brought new commits, sets the ownership of the cache directories and the permissions of the mounted files, and creates the docker volumes.
3. Pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`, which recreates only the containers whose image or config changed, then prunes old images (`docker_prune_keep_latest`) and, except on `buildagent-*` hosts, the builder and system caches. A run with nothing new recreates nothing.
4. After a pull that brought new commits, starts `devpkg-firewall-sync.service`, so a firewall change applies straight away.
5. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `update` and the timer both hold `/run/devpkg-update.lock`, so they never overlap: a manual run while the timer's run is active stops with an error, and a timer run while a manual one is active is skipped. As root, `update` runs git as the checkout's owner, so the scheduled pull leaves no root-owned files in the checkout.

| Variable        | Required | Default                              | Description                                                           |
|-----------------|----------|--------------------------------------|-----------------------------------------------------------------------|
| `UPDATE_MINUTE` | No       | minute of `WATCHTOWER_SCHEDULE`, `6` | Minute past each hour (`0`-`59`) at which `devpkg-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old `WATCHTOWER_SCHEDULE` still in `.env` (`0 15 * * * *` or `15 * * * *` gives minute `15`), so a host keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs at 6 minutes past the hour, the old Watchtower default. The two caches are redundant, so give each its own minute (dev-cache-01 `15`, dev-cache-02 `45`): they must never update at the same time. After changing `UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer:

```bash
./update
systemctl list-timers devpkg-update.timer
journalctl -u devpkg-update.service --since -1d
```

## Egress firewall

`install` runs `egress/configure`, which loads one nftables table, `inet dpc_egress`, limiting what the host (`host_out`) and the containers (`docker_fwd`) may connect to: the package upstreams the proxies are configured with (api.nuget.org, the NuGet search host azuresearch-ussc.nuget.org built into the NuGet proxy, the FunFair S3 feeds, registry.npmjs.org, builds.dotnet.microsoft.com), GitHub, ghcr.io and Docker Hub, the reverse proxies, DNS, NTP and central logging. CDN-fronted names are resolved every minute by `devpkg-egress-refresh.timer`, asking every fleet DNS server as well as the host's resolver, because the servers hand out different CDN addresses (api.nuget.org comes from two Akamai pools) and a container may use a different server from the host; each address stays allowed for 2 hours after it was last seen, as an nftables element timeout (the same window as `/var/lib/credfeto-dev-package-cache/egress-resolved.json`, which restores the elements when the table is reloaded), so rotated Akamai addresses age out instead of piling up, and a refresh replaces the resolved sets' elements in one transaction; GitHub, Cloudflare and AWS S3 eu-west-1 use their published ranges, refreshed daily by the `Repo: Update egress ranges` workflow. `devpkg-firewall-sync.timer` re-applies the firewall when `egress/` changes (it does not pull: `update` does, hourly, and starts the sync after a pull that brought new commits).

By default it only observes: anything not on the allow-list still flows and is logged. Review it with:

```bash
sudo journalctl -k --since -1d | grep -E 'devpkg-egress(-docker)?-unmatched'
```

then set `DEVPKG_FIREWALL_ENFORCE=true` in `.env` and run `sudo egress/configure` to drop it.

## Ingress firewall

firewalld cannot filter Docker-published ports (Docker DNATs them, and firewalld accepts DNATed forwarded traffic before its zones and policies run), so the rich rules `firewall` adds never see that traffic. `egress/configure` therefore also runs `ingress/configure`, which loads an nftables table of its own, `inet dpc_ingress`, through `devpkg-ingress-firewall.service` (ordered before `docker.service`, so a reboot never leaves the ports unfiltered). It only looks at new connections to the published ports (TCP 5554, 5555, 8081-8085; UDP 5555, 8081-8083) arriving from outside the Docker bridges, and accepts them from the two reverse proxies, `192.168.140.250`/`.251` and `2a02:8010:61d5:140::250`/`::251`. Clients reach the caches through `*.markridgwell.com`, so nothing else needs a rule. Loopback, the host's own connections and container-to-container traffic never pass through the table.

Anything else is logged (30 a minute) with the prefix `dpc-ingress-unmatched:`. Review it with:

```bash
sudo journalctl -k --since -1d | grep dpc-ingress-unmatched
```

`DEVPKG_FIREWALL_ENFORCE` is the one knob for both tables. **If it is already `true` for egress, the ingress table drops unmatched connections from the moment it is first loaded**, so check the log and a package restore through the proxies straight after deploying it. Inspect the live table with `sudo nft list table inet dpc_ingress`. `devpkg-firewall-sync.timer` re-applies it when `ingress/` changes.

## Setting up NPM

```bash
npm config set registry https://npm.local:5555
npm config set cafile $PWD/certs/npm.local.crt
```

also useful to adjust retries:

```bash
npm config set fetch-retries 3
npm config set fetch-retry-mintimeout 15000
npm config set fetch-retry-maxtimeout 90000
```

## Setting up NUGET

Sample [nuget.config](client-config/nuget.config) in repo needs copying to `.nuget/NuGet/NuGet.Config`
