---
name: whydah-ecosystem-component-map
description: Maps the Whydah umbrella repo's stale-but-authoritative README to the ~11-13 separate Whydah-* repos, their default ports, and their actual health-check paths (which diverge from the README in three cases) — use this before touching any Whydah component to find which of the other Whydah skills (cantara-whydah, whydah-core-backend, whydah-sdk-development, whydah-sts-development, whydah-frontend-development, whydah-uib-development, whydah-support-services) actually owns it, or before trusting a port/health-endpoint claim about Whydah.
---

# Whydah Ecosystem Component Map

This repo (`Cantara/Whydah`) is not a service — it has no source code, no build, no
tests. It is a documentation umbrella whose only real content is `README.md`,
`scripts/getWhydahStatus.sh`, `dev-quickstart/*.sh`, and `config/Docker/*`. Its job is to
be the index that tells you which of the ~12 real component repos to go clone/build/fix,
and which specialized skill already covers that repo. This skill is about that indexing
role itself — not about any one component's internals (those live in the 7 skills listed
in the frontmatter).

## 1. The README is the authoritative index, and it says so itself

`README.md` line 20 literally says:

> Overview (Not really maintained and updated)

Treat every specific claim in it as "probably still true in outline, verify before
relying on it for anything load-bearing." Concretely stale, verified by reading the file:

- The release log section (`README.md` ~line 29) says `Whydah 2.13 (2022-08) released` —
  four-plus years stale as of this writing.
- The README's own repo index is **incomplete**, not just outdated. It lists 12 repos
  (Core 5 + SDKs 3 + Extensions 4) plus TestWebApp = 13 total. It does **not** mention
  `Whydah-StatisticsDashboard`, `Whydah-HelidonProvider`, or `Whydah-UserStateService` —
  three repos that exist in the org and are already covered by other skills' context
  (`cantara-whydah`'s skill file lists 15+ repos; `whydah-support-services` explicitly
  covers `StatisticsDashboard`). If you're hunting for a repo and it's not in this
  README, check the other skills before concluding it doesn't exist — the README is
  under-inclusive, not over-inclusive.

Despite the staleness, the README is still the right *first* read for this repo's job:
nothing else in the umbrella repo lists all the components in one place.

## 2. The canonical repo list (verified against `dev-quickstart/getSource.sh`)

`dev-quickstart/getSource.sh` is a stronger source than the README's prose for "what
actually gets cloned to run Whydah from source" — it's a literal list of `git clone`
commands, in dependency-build order (matches `dev-quickstart/buildFullWhydah.sh`):

1. `Whydah-UserIdentityBackend` (UIB)
2. `Whydah-TypeLib`
3. `Whydah-Java-SDK`
4. `Whydah-Admin-SDK`
5. `Whydah-SecurityTokenService` (STS)
6. `Whydah-SSOLoginWebApp` (SSOLWA)
7. `Whydah-UserAdminService` (UAS)
8. `Whydah-UserAdminWebApp` (UAWA)
9. `Whydah-CRMService`
10. `Whydah-StatisticsService`
11. `Whydah-SPAProxyService`
12. `Whydah-OAuth2Service`

`Whydah-TestWebApp` is not in `getSource.sh` (it's an example/integration-test app, built
separately) but is listed in the README under "Example app and integration examples."

### Which skill owns which repo

| Repo | Group (per README) | Owning skill |
|---|---|---|
| Whydah-SSOLoginWebApp, Whydah-UserAdminWebApp | Core | `whydah-frontend-development` |
| Whydah-SecurityTokenService | Core | `whydah-sts-development` |
| Whydah-UserAdminService, Whydah-UserIdentityBackend, Whydah-Admin-SDK, Whydah-TypeLib | Core/SDK | `whydah-core-backend` |
| Whydah-Java-SDK, Whydah-TypeLib | SDK | `whydah-sdk-development` |
| Whydah-CRMService, Whydah-StatisticsService, Whydah-OAuth2Service, Whydah-SPAProxyService, Whydah-StatisticsDashboard | Extensions | `whydah-support-services` |
| Whydah-TestWebApp | Example | not dedicated — covered only in passing by `cantara-whydah` |
| Whydah (this repo) | Umbrella | `cantara-whydah` (architecture/overview) + this skill (indexing/navigation) |

Note the overlaps already baked into the skill set: `Whydah-TypeLib` and
`Whydah-UserIdentityBackend` are each claimed by two skills (`whydah-core-backend` plus
`whydah-sdk-development` or `whydah-uib-development` respectively). If both skills
surface, prefer `whydah-uib-development` for UIB internals and `whydah-sdk-development`
for TypeLib's role as the client-side data model — `whydah-core-backend` covers them from
the server-cluster/build-config angle instead.

## 3. Default ports — and a real trap in `getWhydahStatus.sh`

The README's Docker quickstart (`docker run -p 80:9999 -p 9990:9990 -p 9992:9992
-p 9995:9995 -p 9996:9996 -p 9997:9997 -p 9998:9998 ...`) maps seven ports for the
all-in-one image: **9990, 9992, 9995, 9996, 9997, 9998, 9999**. The README's own
"Startus of local Whydah" section documents health paths for only four of those seven:

| Port | Service | Health path (per README) |
|---|---|---|
| 9998 | SecurityTokenService (STS) | `/tokenservice/health` |
| 9997 | SSOLoginWebApp | `/sso/health` |
| 9992 | UserAdminService (UAS) | `/useradminservice/health` |
| 9996 | UserAdminWebApp (UAW) | `/useradmin/health` |

Ports **9990, 9995, 9999** are forwarded by the docker command but have **no documented
health path anywhere in this repo**. Don't assume a service is up on one of those three
just because the port is open — this repo gives you no way to verify it.

**The trap:** `scripts/getWhydahStatus.sh` (a separate, from-source health-check script,
not the Docker quickstart) checks the same four core endpoints above, *plus* three more
— and those three use completely different ports, **not** in the 999x range at all:

```sh
echo "StatisticsService"
wget -qO- http://localhost:4901/reporter/health
echo "CRMService"
wget -qO- http://localhost:12121/crmservice/health
echo "OAuth2Service"
wget -qO- http://localhost:9898/oauth2/health
```

So: StatisticsService on **4901** (path `/reporter/health`, not `/statisticsservice/...`),
CRMService on **12121**, OAuth2Service on **9898**. If you go looking for these three
extension services on a 999x port because that's the pattern the core services follow,
you will not find them — and this script is the only place in the repo that states their
ports at all; they're absent from the README entirely. `Whydah-SPAProxyService` and
`Whydah-UserIdentityBackend` have no health check in either the README or
`getWhydahStatus.sh` — if you need their health status, you have to go into those repos
directly (`whydah-uib-development`, `whydah-support-services`).

## 4. Practical use of this map

- Someone asks "is Whydah running / which service owns port X" → check the table above
  first; if the port isn't 9990/9992/9995/9996/9997/9998/9999/4901/12121/9898, it isn't
  in this repo's documented set at all.
- Someone asks to fix/extend a specific component → use the "which skill owns which
  repo" table to route there directly instead of starting from this umbrella repo's
  (stale) README each time.
- Don't cite this repo's README as current-state truth for release versions, build
  status badges, or the full repo list — treat its *structure* (grouping: Core/SDK/
  Extensions/Example) as the stable part, and its *specifics* (versions, exhaustive repo
  list, badge status) as potentially stale.
