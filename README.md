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

* `WATCHTOWER_SCHEDULE` - when Watchtower checks for updated images. A 6-field cron expression with seconds first. Default `0 6 * * * *` (6 minutes past every hour).

Watchtower removes the old images after updating a container.

## Egress firewall

`install` runs `egress/configure`, which loads one nftables table, `inet dpc_egress`, limiting what the host (`host_out`) and the containers (`docker_fwd`) may connect to: the package upstreams the proxies are configured with (api.nuget.org, the NuGet search host azuresearch-ussc.nuget.org built into the NuGet proxy, the FunFair S3 feeds, registry.npmjs.org, builds.dotnet.microsoft.com), GitHub, ghcr.io and Docker Hub, the reverse proxies, DNS, NTP and central logging. CDN-fronted names are resolved every minute by `devpkg-egress-refresh.timer`, asking every fleet DNS server as well as the host's resolver, because the servers hand out different CDN addresses (api.nuget.org comes from two Akamai pools) and a container may use a different server from the host; each address stays allowed for 2 hours after it was last seen, as an nftables element timeout (the same window as `/var/lib/credfeto-dev-package-cache/egress-resolved.json`, which restores the elements when the table is reloaded), so rotated Akamai addresses age out instead of piling up, and a refresh replaces the resolved sets' elements in one transaction; GitHub, Cloudflare and AWS S3 eu-west-1 use their published ranges, refreshed daily by the `Repo: Update egress ranges` workflow. `devpkg-firewall-sync.timer` re-applies the firewall when `egress/` changes (it does not pull: `update` does).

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
