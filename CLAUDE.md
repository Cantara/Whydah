# Whydah

**This repo has no application source code.** It is a documentation umbrella,
Docker packaging (`config/Docker/`), multi-repo dev-orchestration scripts
(`dev-quickstart/`, `scripts/`), and the KCP manifest (`knowledge.yaml`) for the
~12 separate `Whydah-*` component repos. Don't go hunting here for Java/JS
application code — it lives in those component repos instead.

**Default branch:** `master` (confirmed via `gh repo view Cantara/Whydah`).

**`README.md` is stale — it says so itself.** Line 17: "Overview (Not really
maintained and updated)". Its release-log line ("Whydah 2.13 (2022-08)
released") is four-plus years out of date. Treat specific claims in it
(versions, build-status badges, the repo list) as "probably true in outline,
unverified in detail" — cross-check against https://scp.cantara.no or the
individual component repos before citing it as current. See the
`whydah-ecosystem-component-map` skill for the verified repo/port map.

## Purpose
Top-level umbrella repository for the Whydah Identity and Access Management (IAM) and Single Sign-On (SSO) solution. Provides project-level documentation, architectural overviews, Docker quickstart, and build status dashboards for all Whydah components.

## Tech Stack
- Language: N/A (documentation and Docker compose only)
- Build: N/A
- Docker: `whydah/whydah-all-in-one-image` for local development

## Architecture
Whydah is a distributed IAM/SSO system composed of multiple microservices:
- **Core:** SSOLoginWebApp, SecurityTokenService (STS), UserAdminService (UAS), UserIdentityBackend (UIB), UserAdminWebApp (UAW)
- **SDKs:** Whydah-Java-SDK, Whydah-Admin-SDK, Whydah-TypeLib
- **Extensions:** CRMService, StatisticsService, OAuth2Service, SPAProxyService
- **Example:** TestWebApp with integration examples (JavaScript, Django, SharePoint, Spring Security, Mobile)

## Key Entry Points
- `README.md` - Full component listing with build status
- Docker quickstart for all-in-one local deployment
- http://getwhydah.com - Feature overview
- https://wiki.cantara.no/display/whydah/ - Architecture and development docs

## Development
```bash
# Quick start with Docker
docker pull whydah/whydah-all-in-one-image
docker run -it -p 80:9999 -p 9990:9990 -p 9992:9992 -p 9995:9995 -p 9996:9996 -p 9997:9997 -p 9998:9998 whydah/whydah-all-in-one-image

# Verify
curl http://localhost:9998/tokenservice/health
curl http://localhost:9997/sso/health
curl http://localhost:9992/useradminservice/health
```

### Full health-check map (per `scripts/getWhydahStatus.sh`)
The three checks above cover only the all-in-one image's core ports. The
from-source dev setup also runs these extension services, on ports that are
**not** in the 999x range and aren't documented in README.md at all:

| Port | Service | Health path |
|---|---|---|
| 9998 | SecurityTokenService (STS) | `/tokenservice/health` |
| 9997 | SSOLoginWebApp | `/sso/health` |
| 9992 | UserAdminService (UAS) | `/useradminservice/health` |
| 9996 | UserAdminWebApp (UAW) | `/useradmin/health` |
| 4901 | StatisticsService | `/reporter/health` |
| 12121 | CRMService | `/crmservice/health` |
| 9898 | OAuth2Service | `/oauth2/health` |

### Multi-repo dev-quickstart — script-pairing gotcha
`dev-quickstart/*.sh` scripts were written at different times and don't all
agree on directory names: `getSource.sh`/`getSourceHttp.sh` clone into
full `Whydah-*` directory names, but `pullRebaseFullWhydah.sh` expects short
aliases (`sts`, `ssologin`, `uas`, `uawa`, `uib`, `crmservice`) that don't
exist unless you renamed the clones yourself — it will silently fail to find
the module directories. Use `pullFullWhydah.sh` instead, which matches
`getSource.sh`'s actual directory names. See the
`whydah-multirepo-dev-quickstart` skill before running these scripts.

## Domain Context
Enterprise identity and access management. Whydah provides user management, application management, role-based access control (RBAC), SSO, OAuth2/OpenID Connect, and flexible integration points for enterprise applications.

## Skills
See `.claude/skills/` for 5 topic-specific skills (Docker image layout, the
ecosystem/port map, legacy EC2 ops scripts, the dev-quickstart script set,
and this repo's KCP manifest/signing mechanics) — load the relevant one
before working in its area rather than relying on this file alone.
