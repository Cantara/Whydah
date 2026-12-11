---
name: whydah-legacy-ec2-ops-scripts
description: Explains the historical single-EC2-host, Upstart-based production deployment pattern captured in scripts/dev-test-server-scripts-automation-example/ and dev-quickstart/upgradeAllToLatest.sh — per-service Linux users, /etc/init/*.conf Upstart jobs, su_to_*/upgrade-*.sh wrappers, and Apache proxy path-routing. Use this when an agent is reading those scripts, asked to "set up a Whydah server like the old scripts", or about to propose reviving, copying, or modernizing this pattern — it is dead reference material, not a current ops runbook (today's path is the Docker all-in-one image in CLAUDE.md/README.md).
---

# Whydah legacy EC2 ops scripts (historical reference only)

`scripts/dev-test-server-scripts-automation-example/` and `dev-quickstart/upgradeAllToLatest.sh`
capture a **historical** single-host production deployment of the full Whydah stack on
an EC2 instance running **Upstart** (Ubuntu's pre-systemd init, see the `# Ubuntu upstart
file, http://upstart.ubuntu.com/cookbook/` header on every `.conf`), with Apache doing
path-based proxying in front. The `.conf` files carry real author emails (`stig.lau@altran.com`,
`bard.lind@gmail.com`), so this is a genuine captured production setup, not a built fixture —
but it predates systemd adoption and is not how Whydah is run today. **Do not propose reviving,
copying, or "modernizing in place" this pattern** — point instead at the Docker all-in-one
image (`docker pull whydah/whydah-all-in-one-image`, documented in the repo's `CLAUDE.md` and
`README.md`) for anything resembling a current runbook ask.

## The topology it documents

One EC2 host ran the whole stack except UIB. From `dev-quickstart/upgradeAllToLatest.sh`:

> "Here we run all modules except UIB on one server, using apache proxypass as path-routing"

So UserIdentityBackend (UIB) was deliberately excluded from this single-host topology, and
routing between services was Apache `mod_proxy` path-routing — not a service mesh, not
per-service reverse proxies, not the container networking the Docker image uses today.

The same host also co-hosted non-Whydah Cantara services: `upgradeAllToLatest.sh` restarts
`ConfigService`, `CS-Dashboard`, `JAU` and `JAU2` after the Whydah upgrades, so this was a
shared ops box, not a Whydah-dedicated one.

## Per-service Linux-user pattern

Each service ran as its **own dedicated OS user** (`SecurityTokenService`, `CRMService`,
`UserAdminService`, `UserAdminWebApp`, `SSOLoginWebApp`, `StatisticsService`,
`Whydah-OAuth2Service`), provisioned by `create-service.sh`:

- Creates the user (`sudo useradd -m $username`) if missing.
- Writes `su_to_<ServiceName>.sh` (just `sudo su - <username>`) as the human's way into that
  service's shell — see `_home_ec2-user/su_to_SecurityTokenService.sh`.
- Writes `/home/<username>/start-service.sh` running `nohup java -jar /home/<user>/<service>.jar`.
- Writes `/home/<username>/update-service.sh` by downloading a **template** from
  `https://raw.githubusercontent.com/Cantara/devops/master/scripted_deploy/update-service-template.sh`
  and substituting `{artifact-id}` / `{group-id}` — i.e. the per-service `update-service.sh`
  files aren't hand-written, they're generated from an external devops repo template.

Note: `create-service.sh` as committed is itself a pasted terminal transcript, not clean
source — line 24 is a literal captured shell prompt
(`[ec2-user@ip-10-30-1-158 ~]$ more create-service.sh`), after which the same script body
repeats a second time (lines 25–93 duplicate lines 1–23). Don't mistake this for a bug to fix;
it's an artifact of how the example was captured.

## Upstart jobs (`_etc_init_/*.conf`)

Each `.conf` is an Upstart job (lives at `/etc/init/<Name>.conf` on the real host — the `_etc_init_`
directory name is a filesystem-path stand-in, same convention as `_home_ec2-user` and
`_home_SecurityTokenService`). Pattern shared by all of them:

```
start on runlevel [2345]
stop on runlevel [06]
script
    su -c "nohup /usr/bin/java -DIAM_MODE=PROD ... -jar /home/<Service>/<Service>.jar" -s /bin/sh - <ServiceUser>
end script
```

Service-specific JVM flags worth knowing if you ever need to read these for history:
- `SecurityTokenService.conf` additionally passes `-Dhazelcast.config=hazelcast.xml` and an
  `-DIAM_CONFIG=.../securitytokenservice.PROD.properties` file.
- `StatisticsService.conf` and `Whydah-OAuth2Service.conf` (both authored by `baardl`) use
  `-DCONSTRETTO_TAGS=DEV` even though `IAM_MODE=PROD` — a real inconsistency in the captured
  config, not something to "fix" since this isn't live.
- `CRMService.conf` has no author header and no `IAM_CONFIG`/properties flag at all — the
  thinnest of the six job files.

Starting/stopping used Upstart's `initctl`, e.g. `_home_ec2-user/more restart-SecurityTokenService.sh`
(filename literally includes `more ` — another terminal-paste artifact):
```
sudo initctl stop SecurityTokenService
sudo initctl start SecurityTokenService
```
Not `systemctl` — if an agent is asked to "restart it the way the old scripts did," `initctl`
is the real historical answer, but it won't work on a modern systemd host.

## Upgrade pipeline

Two layers:

1. **`/home/<Service>/update-service.sh`** (per service, e.g.
   `_home_SecurityTokenService/update-service.sh`) — downloads the jar from Cantara's own repo
   (`http://mvnrepo.cantara.no/content/repositories/{releases,snapshots}`), resolving the
   latest `SNAPSHOT` build via `maven-metadata.xml` when `V=SNAPSHOT`, or a pinned release
   version otherwise. Maintains a stable `<artifactId>.jar` symlink pointing at the versioned
   jar, and prunes old jars keeping only the 4 newest plus the symlink
   (`ls $jar -A1t | tail -n +6 | xargs rm`).
2. **`/home/ec2-user/upgrade-<Service>.sh`** (root-ish orchestration, e.g.
   `_home_ec2-user/upgrade-SecurityTokenService.sh`) — runs step 1 as the service's own user
   via `sudo su -c "/home/<Service>/update-service.sh" -s /bin/sh - <Service>`, then does the
   Upstart stop/start.

`upgradeAllToLatest.sh` chains nine `upgrade-*.sh` calls (STS, CRM, TestWebApp,
UserAdminWebApp, OID-SSOLoginWebApp, SSOLoginWebApp, UserAdminService, StatisticsService,
OAuth2Service), restarts Postgres for CRMService's sake, restarts the other Cantara services
on the box, then health-checks everything by curling each service's health endpoint in turn.
There are **two near-duplicate copies** of this file in the repo:
`dev-quickstart/upgradeAllToLatest.sh` (the one with the explicit "apache proxypass"
comment and the header docstring, and also the one that restarts the other-Cantara
services — `ConfigService`, `CS-Dashboard`, `JAU`, `JAU2`) and
`scripts/dev-test-server-scripts-automation-example/_home_ec2-user/upgradeAllToLatest.sh`
(captured from the live host — no header comment, no other-Cantara-services restarts,
but a longer list of post-upgrade health checks: all 7 services instead of just the
first 2). Treat both as the same historical pattern; don't treat one as more "current"
than the other.

## Port map (legacy, host-level — do not reuse as current)

`getWhydahStatus.sh` is the authoritative list of health endpoints for *this* single-host
layout:

| Service | Port | Health path |
|---|---|---|
| SecurityTokenService | 9998 | `/tokenservice/health` |
| SSOLoginWebApp | 9997 | `/sso/health` |
| UserAdminService | 9992 | `/useradminservice/health` |
| UserAdminWebApp | 9996 | `/useradmin/health` |
| StatisticsService | 4901 | `/reporter/health` |
| CRMService | 12121 | `/crmservice/health` |
| OAuth2Service | 9898 | `/oauth2/health` |

Compare against the **current** Docker all-in-one quickstart in the repo's `CLAUDE.md`, which
maps a different, overlapping-but-not-identical port set (`80, 9990, 9992, 9995, 9996, 9997,
9998`) onto one container. The overlap on 9992/9996/9997/9998 is coincidental continuity of
service port conventions, not evidence the two deployment models are interchangeable — don't
cite legacy ports as the current container's port map or vice versa.

## When this skill matters

Reach for this when:
- Reading or summarizing anything under `scripts/dev-test-server-scripts-automation-example/`
  or `dev-quickstart/upgradeAllToLatest.sh`.
- An agent (or a person) asks to set up a new Whydah host "the way the old EC2 scripts did,"
  or to port `su_to_*.sh`/`upgrade-*.sh`/Upstart `.conf` patterns onto a current box.
- Something references Upstart, `initctl`, `mvnrepo.cantara.no`, or per-service Linux users in
  a Whydah context and it's unclear whether that's current infra.

In all these cases: this is **legacy reference material** documenting how Whydah used to be
deployed, not a runbook to execute or modernize. For current setup, point to the Docker
all-in-one image and the per-component dev skills (`whydah-core-backend`,
`whydah-sts-development`, `whydah-sdk-development`, `whydah-frontend-development`,
`whydah-uib-development`, `whydah-support-services`, `cantara-whydah`).
