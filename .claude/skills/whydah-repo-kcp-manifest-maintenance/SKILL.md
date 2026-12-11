---
name: whydah-repo-kcp-manifest-maintenance
description: Explains how this repo's knowledge.yaml (2 units, ed25519-signed), .well-known/kcp.json, and the sign-kcp.yml GitHub Actions workflow actually relate — including which fields are truly consumed for trust versus pure documentation. Use when editing README.md, CLAUDE.md, or knowledge.yaml in Cantara/Whydah, or when a push to knowledge.yaml doesn't produce the signature refresh you expected.
---

# Whydah KCP Manifest & Signing Mechanics

Covers the exact signing setup in **this repo** (Cantara/Whydah): `knowledge.yaml`,
`knowledge.yaml.sig`, `.well-known/kcp.json`, and `.github/workflows/sign-kcp.yml`.
Everything below was read directly from this repo's history and from the KCP CLI
source at `/src/cantara/knowledge-context-protocol` (`cli/src/sign.ts`,
`guides/kcp-enable-a-github-repo.md`) — not inferred from the spec in the abstract.

## The four files

- `knowledge.yaml` — root manifest, `kcp_version: "0.26"`, 2 units:
  - `readme` → `README.md`, `scope: global`, `hints.token_estimate: 3400`
  - `claude` → `CLAUDE.md`, `scope: global`, `hints.token_estimate: 400`
  - both `validated: "2026-03-15"` — neither file has changed since (README.md's
    last edit is `6c4ece3`, 2023-04-19; CLAUDE.md's is `a049be1`, 2026-03-09), so
    the dates still happen to be honest. They won't survive the next real edit —
    see the checklist below.
- `knowledge.yaml.sig` — detached signature, currently a **bare base64 string**
  (`NORlVKK...`), not a JSON object.
- `.well-known/kcp.json` — discovery pointer, `"manifest": "/knowledge.yaml"`.
- `.github/workflows/sign-kcp.yml` — fires `on: push` to `branches: [main, master]`,
  `paths: [knowledge.yaml]`, and calls the org-level reusable workflow
  `Cantara/.github/.github/workflows/sign-kcp.yml@main` with `secrets: inherit`.
  That reusable workflow's own steps are **not** in this repo and were not read
  for this skill — treat its exact behavior as unverified.

## The path filter only covers knowledge.yaml — by design, for now

`sign-kcp.yml`'s `paths: [knowledge.yaml]` means editing `README.md` or
`CLAUDE.md` alone **does not** retrigger signing. That's consistent with the next
point, not a bug to fix reflexively.

## Neither unit has `content_hash` — so the signature doesn't bind doc content

Commit `87d54d3` ("KCP 0.26 — repair manifest YAML") deliberately **stripped**
`content_hash: {algorithm: sha256, value: ""}` blocks from both units because the
empty placeholder values broke YAML parsing. Today the signature covers only
`knowledge.yaml`'s own bytes — not `README.md`/`CLAUDE.md` content. This is why
the narrow path filter above is currently correct: there's nothing content-bound
for a doc edit to invalidate.

If this repo ever adds `content_hash` back, follow the canonical pattern in
`knowledge-context-protocol/guides/kcp-enable-a-github-repo.md` (§7+§9) exactly:
1. Add `content_hash: {algorithm: sha256, value: "0"}` placeholders.
2. Run `kcp sign knowledge.yaml --key <key> --key-id <id> --update-hashes` (never
   hand-write the digest — that's what broke the manifest the first time).
3. **Widen** `sign-kcp.yml`'s `paths:` to also include `README.md` and
   `CLAUDE.md`, mirroring the guide's own example
   (`paths: ['knowledge.yaml', 'README.md', 'ops/**']`). Skipping this step is
   the single most likely way to reintroduce silent drift: a doc edit would pass
   CI while `kcp validate`/`kcp render` downstream reports a hash mismatch.

## The manifest's `signing:` block is informational, not enforced

```yaml
signing:
  scheme: ed25519
  scope: this-manifest
  public_key: "MCowBQYDK2VwAyEAuipgusnqU9vjf3p2yPVLD/DmERT6tBbLOqEETdxAhMU="
  signature: "https://raw.githubusercontent.com/Cantara/Whydah/master/knowledge.yaml.sig"
```

Checked: neither `cli/src/validator.ts` nor `cli/src/render.ts` in the KCP CLI
reference a `signing` key at all — the current spec (`SPEC.md`) has no `signing:`
block either. This block is a human-facing pointer only (put there per the
guide's step 10, "add a `signing:` block pointing at the key and `.sig` URLs").
The actual trust path is: the separate `.sig` file + a *consumer's own*
`trusted-keys.yaml` allowlist (outside this repo). Don't assume hand-editing
`public_key`/`signature` here changes verification behavior anywhere — it's
documentation, update it for humans but it has no CLI-side effect.

## The committed `.sig` is a legacy format — expect it to change shape

`knowledge.yaml.sig` today is a bare base64 string. The current `kcp sign` CLI
instead writes a JSON envelope `{key_id, algorithm: "EdDSA", public_key,
signature}` (`cli/src/sign.ts`, `signManifestFile`). That file's own header
comment says explicitly: *"the repo's CI workflow (sign-manifests.yml) writes
raw-base64 signatures, a different detached profile predating this command."*
`sign-manifests.yml` is the exact name of Whydah's **old, now-deleted** workflow
(removed in `7915f05`, "remove broken sign-manifests.yml (pre-rotation, missing
base64 -d)") — it's what produced the currently-committed raw-base64 `.sig`.

The *current* `sign-kcp.yml` instead delegates to
`Cantara/.github/.github/workflows/sign-kcp.yml@main`, a separate org repo not
checked out locally, so its output format wasn't verified here. Don't be
surprised if the next push that actually touches `knowledge.yaml` flips
`knowledge.yaml.sig` from a bare base64 string to a JSON object — that would be
the reusable workflow using the modern CLI, not a problem.

## Commit history, for context

- `f914fde` — added manifest v0.11 + `.well-known/kcp.json`.
- `9b0dd80` — bumped to v0.12 ("Governance Release").
- `73dab1b` / `0e15b79` — "v0.21 gold standard" pass; re-added the `signing:`
  block and the `[skip-sign]` commit-message convention (used by the old
  self-committing workflow to avoid signing its own re-sign commit in a loop).
- `87d54d3` — bumped to v0.26; stripped the malformed empty `content_hash`
  blocks; added the `serving:` block (SPEC §3.12 — authoritative manifest URL +
  `mcp.cantara.no/mcp`). `updated:` was **not** bumped in this commit — see
  drift note below.
- `9491969` — replaced the repo's self-contained signing workflow with the
  current thin wrapper calling the org reusable workflow.
- `7915f05` — deleted the old `sign-manifests.yml` for restoring the signing key
  with plain `printf` instead of `base64 -d` (implies `KCP_SIGNING_KEY` was, or
  became, base64-encoded in the secret store — a raw `printf` would silently
  write a corrupt key).

## Known existing drift (low priority, fix opportunistically)

- `knowledge.yaml`'s top-level `updated: "2026-06-20"` is stale against the file's
  actual last edit (`87d54d3`, 2026-07-14) — that commit changed the manifest but
  never bumped `updated`.
- `.well-known/kcp.json` still says `"kcp_version": "0.11"`, never bumped since
  creation even though `knowledge.yaml` itself is now at `"0.26"`.

## Checklist: editing README.md or CLAUDE.md here

1. Edit the file as normal.
2. In the **same commit**, open `knowledge.yaml` and bump that unit's `validated`
   date, and `hints.token_estimate` if the size changed meaningfully.
3. Bump the top-level `updated:` field too (don't repeat the `87d54d3` miss).
4. Pushing just that commit will **not** trigger `sign-kcp.yml` — the path filter
   is `knowledge.yaml`-only and there's no content-hash binding today. That's
   expected, not a failure to debug.
5. Only a commit that also touches `knowledge.yaml` fires the workflow and gets a
   fresh `.sig`. If you want doc edits to force a re-sign on their own, you need
   the `content_hash` + path-filter changes described above first.
