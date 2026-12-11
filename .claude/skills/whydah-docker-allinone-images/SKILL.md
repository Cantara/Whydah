---
name: whydah-docker-allinone-images
description: Explains the Docker packaging tree under config/Docker in the Whydah repo — the three all-in-one images, the five per-service Dockerfiles (uas/sts/ssolwa/uawa/uib), which variants are current vs. clearly legacy, the supervisord process model inside the all-in-one images, and the bundled CSV/JSON test fixtures used to seed a local instance. Use this when building, debugging, or modernizing anything under config/Docker, when picking which Dockerfile to base new work on, or when seeding a local Whydah instance with test users/apps/orgs.
---

# Whydah `config/Docker` packaging layer

This tree builds container images that run the whole Whydah stack (or one
service) under `supervisord`. It is packaging-only: none of the Java code
lives here, just Dockerfiles, `supervisord.conf` files, and CSV/JSON seed
data copied into the UserIdentityBackend (UIB) at build time.

## Directory map

```
config/Docker/
├── README.txt                 # original "docker run ... /usr/bin/supervisord" quickstart
├── group.yml                  # old multi-container compose-style file, points at totto/whydah-* Docker Hub images
├── socketplaneconfig.txt      # dead cruft — defunct Socketplane overlay-network CLI, not Docker Compose
├── all-in-one-snapshot-image/                       # CURRENT all-in-one, full service set
├── all-in-one-minimal-jdk9-snapshot-image/           # JDK9-preview, minimal service set
├── all-in-one-with-extensions-minimal-jdk9-snapshot-image/  # same base as above + more users, CRM still disabled
├── uas/                        # UserAdminService, standalone image
├── uawa/                       # UserAdminWebApp, standalone image
├── sts/                        # SecurityTokenService, standalone image
├── ssolwa/                     # SSOLoginWebApp, standalone image
└── uib/
    ├── uib-all-in-one/          # UserIdentityBackend-only image, its own smaller testdata set
    └── uib-ldap/                # UIB backed by OpenLDAP (slapd.conf, init-ldap.sh) — separate concern, not an all-in-one image
```

## Current vs. clearly legacy

Verified from `git log -1 --format=%ad` on each `Dockerfile` (dates are last-touch, not "today"):

| Path | Base image | Last touched | Status |
|---|---|---|---|
| `all-in-one-snapshot-image/Dockerfile` | `cantara/zulu` (Debian, `apt-get`) | 2020-04-14 | **Current** — 9 services + Postgres, full `supervisord.conf` |
| `all-in-one-snapshot-image/Dockerfile.ubuntu` | `azul/zulu-openjdk:latest` (`apt-get`) | 2015-01-15 | Legacy — only 6 services, points at the old `github.com/altran/Whydah-*` fork, not `cantara/` |
| `all-in-one-snapshot-image/Dockerfile.centos` | `azul/zulu-openjdk-centos:latest` (`yum`) | 2015-01-15 | Legacy — same `altran` fork, CentOS |
| `all-in-one-snapshot-image/Dockerfile.centos_need_fix` | `cantara/alpine-zulu-jdk9` (Alpine) | 2016-09-05 | **Broken, not just old** — despite the `need_fix` name and an Alpine base (`apk add wget httpd`, line 8), it still runs `RUN yum install -y openssh-server` (line 13) and `RUN /usr/sbin/sshd-keygen` (line 19) — `yum` does not exist on Alpine, so this Dockerfile cannot build as written |
| `all-in-one-minimal-jdk9-snapshot-image/Dockerfile` | `cantara/alpine-zulu-jdk9` | 2018-09-17 | Current-ish JDK9 preview, Alpine, minimal (UIB + Apache + sshd only) |
| `all-in-one-with-extensions-minimal-jdk9-snapshot-image/Dockerfile` | `cantara/alpine-zulu-jdk9` | 2016-05-12 | Same shape as minimal-jdk9 but older; adds a `StatisticsService` Linux user — **CRMService install is fully commented out** (lines 79–84) despite the directory name implying extensions are enabled |
| `uas/`, `sts/`, `ssolwa/`, `uawa/Dockerfile` | `azul/zulu-openjdk-centos:latest` (`yum`) | all 2015-06-26 | Legacy — single-service CentOS images, untouched since the same day, still point at `github.com/cantara/Whydah-*` (not `altran`, unlike the old all-in-one variants) |
| `uib/uib-all-in-one/Dockerfile` | `cantara/zulu` (Debian) | 2020-05-22 | **Current** — the only per-service Dockerfile that was modernized alongside the main all-in-one image; uses `useradd`/`COPY` instead of `adduser --force-badname`/`wget` |

Practical takeaway: if you need a working single-service image, `uib/uib-all-in-one/Dockerfile` is the only per-service one that isn't an untouched 2015 CentOS/yum relic. For the full stack, build from `all-in-one-snapshot-image/Dockerfile` (no suffix); the `.centos`/`.ubuntu`/`.centos_need_fix` siblings in that same directory are kept for reference/history, not for building.

## Supervisord process model (all-in-one-snapshot-image)

`supervisord.conf` runs everything as one PID-1 process tree, one `[program:X]` block per service, each pinned to the Linux user the Dockerfile created for it with `adduser --force-badname <Service>`:

```ini
[program:UserIdentityBackend]
command=/usr/bin/java -DCONSTRETTO_TAGS=DEV -jar UserIdentityBackend.jar
user=UserIdentityBackend
directory=/home/UserIdentityBackend
```

Programs: `httpd` (Apache reverse proxy, config fetched from
`config/apache/whydah.conf` in this same repo), `sshd`, `SecurityTokenService`,
`UserAdminService`, `UserAdminWebApp`, `UserIdentityBackend`, `CRMService`,
`StatisticsService`, `TestWebApp`, `SSOLoginWebApp`, `PostgreSQL`,
`SPAProxyService`. Each Java program is launched directly with `java -jar`
(not via each service's own `start-service.sh`) — the `start-service.sh`
scripts downloaded into each user's home are only used for the one-shot
`RUN su - <user> -c "...start-service.sh &"` during image build (and are
commented out in every current Dockerfile — they install but don't start
inside the build step).

**PostgreSQL version mismatch**: the Dockerfile edits
`/etc/postgresql/12/main/postgresql.conf` (line ~119: `listen_addresses='*'`),
but `supervisord.conf`'s `[program:PostgreSQL]` command points at
`/usr/lib/postgresql/10/bin/postgres -D /var/lib/postgresql/10/main
--config-file=/etc/postgresql/10/main/postgresql.conf`. Whichever Postgres
major version `apt-get install postgresql` actually resolves to at build
time, these two hardcoded paths (`12` vs `10`) can't both be right — check
what version lands before assuming CRMService's DB will actually come up.

The minimal-jdk9 images (`all-in-one-minimal-jdk9-snapshot-image` and its
with-extensions sibling) only run UIB + Apache + sshd under supervisor, and
additionally **overwrite** UIB's downloaded `start-service.sh` with their own
`start-service-uib-dev-contretto.sh` (`ADD` after the `wget`/`update-service.sh`
step), which just runs `java -DCONSTRETTO_TAGS=DEV -jar UserIdentityBackend.jar`
instead of whatever PROD-mode command the stock script would have used.

## Bundled test fixtures — two incompatible schemas, same filenames

Every all-in-one image `COPY`/`ADD`s a `testdata/` folder into
`UserIdentityBackend`'s `testdata/` *and* `prodInitData/` directories, used
to seed users/roles/orgs/apps on first boot. **The three top-level
all-in-one images and `uib/uib-all-in-one/` do not share the same fixture
format** even though several filenames match:

- `all-in-one-snapshot-image/testdata/{users,rolemappings,organizations}.csv` + `applications.json` — the richer, current schema. `applications.json` is a JSON array of app objects with `roles[]`, `organizationNames[]`, `security{}` (secret, DEFCON level, session timeout, IP allowlist), and `acl[]`.
- `uib/uib-all-in-one/testdata/{users,rolemappings,organizations}.csv` + **`applications.csv`** — a flat, older 5-column CSV (`applicationId, applicationName, defaultRole, defaultOrgName, applicationSecret`), not JSON. Don't copy one image's `testdata/` into the other expecting it to parse.

CSV columns (from the header comments, all comma-separated, no quoting):
```
users.csv:         #userId, username, password, firstName, lastName, email, cellPhone, personRef
rolemappings.csv:  #userId, applicationId, applicationName, organizationName, roleName, roleValue
organizations.csv: #applicationId, organizationName
```

`users.csv` content differs by image and signals the "minimal" vs
"with-extensions" naming: `all-in-one-minimal-jdk9-snapshot-image` strips the
sample users down to just `admin`; `all-in-one-with-extensions-minimal-jdk9-snapshot-image`
adds ten more (`erik.drolshammer`, `miley.cyrus`, `joan`, `coolj`, `stokkd`,
`pit`, `atle`, `alm`, `ull`, `william`) on top of the base set. The standard
login for every image's seeded `admin` user is `admin` / `whydahadmin`.

## Things this skill deliberately does not cover

- Each service's own build/runtime (its JAR, its `start-service.sh`/`update-service.sh` contract, its `.properties` config) — see `whydah-core-backend`, `whydah-sts-development`, `whydah-uib-development`-equivalent skills for that.
- `uib/uib-ldap/` — a separate OpenLDAP-backed UIB variant (its own `slapd.conf`, `init-ldap.sh`, `create-data.sh`); it is not one of the all-in-one images and has its own README.
- `group.yml` and `socketplaneconfig.txt` are left in the tree but reference `totto/whydah-*` Docker Hub images and the long-defunct Socketplane overlay-network tool — don't use them as a template for a real multi-container setup (use `all-in-one-snapshot-image` or build each per-service Dockerfile instead).
