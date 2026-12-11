---
name: whydah-multirepo-dev-quickstart
description: Explains how to use the Whydah umbrella repo's dev-quickstart/*.sh scripts (getSource.sh, getSourceHttp.sh, buildFullWhydah.sh, pullFullWhydah.sh, pullRebaseFullWhydah.sh, startFullWhydah.sh, bootstrapAndRunWhydah.sh, upgradeAllToLatest.sh) to clone, build, pull and start the full multi-repo Whydah stack locally, including the directory-naming mismatch that makes some of these scripts silently incompatible with each other. Use this when someone needs to bootstrap a local multi-repo Whydah dev environment, is debugging why pullRebaseFullWhydah.sh or startFullWhydah.sh can't find a module directory, or is deciding which dev-quickstart script to run next.
---

# Whydah dev-quickstart script set

`dev-quickstart/` in the `Whydah` umbrella repo is a flat collection of shell
scripts for standing up the whole Whydah platform as sibling checkouts in one
parent directory. They were written at different times and were never
reconciled, so **they disagree with each other about what the module
directories are called.** Mixing scripts from the two naming schemes is the
single most likely way this tooling wastes your time — it fails quietly
(`cd` into a nonexistent dir under `sh`, or a no-op `git pull` in the wrong
place) rather than loudly.

## The two incompatible naming schemes

**Full repo-prefixed names** — used by `getSource.sh`, `getSourceHttp.sh`,
`buildFullWhydah.sh`, `pullFullWhydah.sh`, and `startFullWhydah.sh`:

```
Whydah-UserIdentityBackend  Whydah-TypeLib        Whydah-Java-SDK
Whydah-Admin-SDK            Whydah-SecurityTokenService
Whydah-SSOLoginWebApp       Whydah-UserAdminService
Whydah-UserAdminWebApp      Whydah-CRMService
Whydah-StatisticsService    Whydah-SPAProxyService
Whydah-OAuth2Service
```

**Short legacy names** — used ONLY by `pullRebaseFullWhydah.sh`:

```
sts        → (would-be) Whydah-SecurityTokenService
ssologin   → (would-be) Whydah-SSOLoginWebApp
uas        → (would-be) Whydah-UserAdminService
uawa       → (would-be) Whydah-UserAdminWebApp
uib        → (would-be) Whydah-UserIdentityBackend
crmservice → (would-be) Whydah-CRMService
```

`pullRebaseFullWhydah.sh` is the odd one out: it's a leftover from before the
repos were renamed with the `Whydah-` prefix, and nobody updated it. If you
cloned with `getSource.sh` (which gives you `Whydah-SecurityTokenService/`
etc.) and then run `pullRebaseFullWhydah.sh`, every `cd sts`, `cd ../uas`, …
fails under `sh` with "No such file or directory" and the script just moves
on to the next line — **it never pulls anything, and `set -e` isn't on, so
it doesn't even stop to tell you clearly.** Conversely, if you have old
checkouts actually named `sts`, `uib`, etc., none of the other scripts
(`buildFullWhydah.sh`, `startFullWhydah.sh`, `pullFullWhydah.sh`) will find
them either. **Rule of thumb: pick one naming scheme for your checkout
directory and never run `pullRebaseFullWhydah.sh` against a
`getSource.sh`-produced tree.** In practice, prefer plain `git pull` per repo,
or `pullFullWhydah.sh`, over `pullRebaseFullWhydah.sh` unless you've renamed
your checkouts to match it.

## What each script actually does

All of these assume you run them from a parent directory that will hold the
sibling repo checkouts (they `cd ../<other-repo>` relative to each other), and
all are `sh`, not `bash` — no `set -e`, so a failed `cd` or `mvn` does not
stop the script.

- **`getSource.sh`** — `git clone git@github.com:Cantara/...` (SSH) for 12
  repos: `Whydah-UserIdentityBackend`, `Whydah-TypeLib`, `Whydah-Java-SDK`,
  `Whydah-Admin-SDK`, `Whydah-SecurityTokenService`, `Whydah-SSOLoginWebApp`,
  `Whydah-UserAdminService`, `Whydah-UserAdminWebApp`, `Whydah-CRMService`,
  `Whydah-StatisticsService`, `Whydah-SPAProxyService`,
  `Whydah-OAuth2Service`. Right after cloning `Whydah-UserIdentityBackend` it
  also creates two symlinks inside it: `prodInitData ->
  src/main/resources/prodInitData/` and `testdata ->
  src/test/resources/testdata/`. Needs a GitHub SSH key set up.
- **`getSourceHttp.sh`** — identical clone list, but over `https://` instead
  of `git@`. Use this one if you don't have (or don't want to use) an SSH key
  for GitHub; otherwise the two scripts are interchangeable.
- **`buildFullWhydah.sh`** — `cd`s into each of the 12 repos in dependency
  order (`Whydah-TypeLib` → `Whydah-Java-SDK` → `Whydah-Admin-SDK` →
  `Whydah-UserAdminService` → `Whydah-UserAdminWebApp` →
  `Whydah-SecurityTokenService` → `Whydah-SSOLoginWebApp` →
  `Whydah-UserIdentityBackend` → `Whydah-CRMService` →
  `Whydah-StatisticsService` → `Whydah-SPAProxyService` →
  `Whydah-OAuth2Service`) and runs `mvn clean package` in each. Comment at
  the top says JDK 7 or 8, Maven 3, and `wget` as prerequisites, and flags
  that module builds have been reported to fail on OSX from the shell
  (though they work from inside an IDE) — unresolved as of this script.
- **`pullFullWhydah.sh`** — same repo-prefixed names, `git pull` in only 9 of
  the 12: it skips `Whydah-Admin-SDK`, `Whydah-SPAProxyService` and
  `Whydah-OAuth2Service` (they were added to `getSource.sh`/
  `buildFullWhydah.sh` later and this script was never updated to match).
- **`pullRebaseFullWhydah.sh`** — see naming-mismatch section above. Covers
  only 6 modules (`sts`, `ssologin`, `uas`, `uawa`, `uib`, `crmservice`) via
  `git pull --rebase`; doesn't touch TypeLib, the SDKs, StatisticsService,
  SPAProxyService or OAuth2Service even by its own naming.
- **`startFullWhydah.sh`** — starts 7 of the 12 services, in this order,
  each via that repo's own `./start-service.sh` (not present in this
  umbrella repo — it lives inside each individual service repo, so it only
  exists once you've actually cloned that repo):
  - `Whydah-SecurityTokenService`: `IAM_MODE=TEST_LOCALHOST`
  - `Whydah-SSOLoginWebApp`: `IAM_MODE=TEST_LOCALHOST`
  - `Whydah-UserAdminService`: `env_vars='-DCONSTRETTO_TAGS=DEV'`
  - `Whydah-UserAdminWebApp`: `IAM_MODE=TEST_LOCALHOST`
  - `Whydah-UserIdentityBackend`: `env_vars='-DCONSTRETTO_TAGS=DEV'`
  - `Whydah-CRMService`: `env_vars='-DCONSTRETTO_TAGS=DEV'`
  - `Whydah-StatisticsService`: `env_vars='-DCONSTRETTO_TAGS=DEV'`

  All seven are launched with `Version=FROM_SOURCE ./start-service.sh` (no
  backgrounding operator in the script — each `start-service.sh` is expected
  to detach itself), then the script `sleep 15`s and prints the smoke-test
  URL: `http://localhost:9997/sso/welcome` with `u:useradmin pw:useradmin567`.
  It does **not** start `Whydah-SPAProxyService` or `Whydah-OAuth2Service` —
  those two newer modules are cloned and built by the other scripts but
  never wired into the start sequence.
- **`bootstrapAndRunWhydah.sh`** — a true one-shot bootstrap for a brand-new
  machine: it doesn't use the local copies of the other scripts at all.
  Instead it `wget`s exactly three scripts straight from
  `https://raw.githubusercontent.com/Cantara/Whydah/master/dev-quickstart/`
  — `getSource.sh`, `buildFullWhydah.sh`, `startFullWhydah.sh` — `chmod 755`s
  them, and runs all three in sequence. It silently assumes you want the SSH
  clone (`getSource.sh`, not the Http variant) and does not fetch
  `pullFullWhydah.sh`, `pullRebaseFullWhydah.sh`, `getSourceHttp.sh` or
  `upgradeAllToLatest.sh` — if you want those, use the checked-out copies in
  this repo directly rather than re-deriving them from this bootstrap script.
- **`upgradeAllToLatest.sh`** — **not a local dev script.** Its own comment
  says it's "a copy of a convenience script we use to automate daily
  integration and systemtests," and it shells out to fixed paths under
  `/home/ec2-user/` (`upgrade-SecurityTokenService.sh`,
  `upgrade-CRMService.sh`, `upgrade-UserAdminWebApp.sh`, etc. — none of which
  exist in this repo) plus `sudo /etc/init.d/postgresql restart` and a couple
  of `wget -qO- http://localhost:.../health` checks at the end. It documents
  what a Cantara integration server does, not something you can run as-is
  from a laptop checkout. Treat it as reference/archaeology, not a step in
  the local quickstart flow.

## Recommended path for a fresh local checkout

```sh
mkdir whydah-dev && cd whydah-dev
sh dev-quickstart/getSourceHttp.sh   # or getSource.sh if your GitHub SSH key is set up
sh dev-quickstart/buildFullWhydah.sh
sh dev-quickstart/startFullWhydah.sh
```

To update later, use `sh dev-quickstart/pullFullWhydah.sh` (knowing it misses
3 of the 12 modules — `git pull` those by hand) rather than
`pullRebaseFullWhydah.sh`, unless your checkout directories happen to be
named `sts`/`ssologin`/`uas`/`uawa`/`uib`/`crmservice`.

## Why this is a separate skill

The per-repo skills (`whydah-sts-development`, `whydah-uib-development`,
`whydah-frontend-development`, `whydah-sdk-development`,
`whydah-support-services`, `whydah-core-backend`, `cantara-whydah`) cover
building and developing inside one module. None of them document this
specific `dev-quickstart/` script set, its env-var conventions
(`Version=FROM_SOURCE`, `IAM_MODE=TEST_LOCALHOST`, `CONSTRETTO_TAGS=DEV`), or
the directory-naming inconsistency between scripts — that's an
orchestration concern that only shows up when you try to stand up the whole
11+-module stack at once from the umbrella repo.
