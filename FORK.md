# Fork-Specific: Travelsats Deployment

This repository is a fork of [`gitroomhq/postiz-app`](https://github.com/gitroomhq/postiz-app)
maintained for the Travelsats platform deployment at `social.xplorers.ar`.

## Branch model

| Branch | Role |
|---|---|
| `main` | Pure mirror of `upstream/main`. **Never commit here.** |
| `travelsats` | Deployment branch: an upstream release tag plus the patches below. |
| `fix/*` | One branch per patch, cut from `main`, kept isolated and reviewable. |

Every patch lands as its own `fix/*` branch, kept reviewable in isolation, and
is then cherry-picked onto `travelsats`.

**These patches are not being sent upstream.** Contributing to `gitroomhq`
requires applying through a form, signing a CLA, and declaring that no AI was
used to write the code — none of which is worth the friction for two bug
fixes. The practical consequence: divergence here does **not** tend toward
zero the way it does in the `alby-lite` fork. Both Nostr patches will be
carried across every rebase onto a newer release, indefinitely. Budget for
that when upgrading.

## Differences from upstream

`travelsats` is currently based on `v2.23.0` and carries:

1. **`fix(nostr): convert hex private key to Uint8Array before signing`**
   — `finalizeEvent()` expects a `Uint8Array`, but the provider passed the HEX
   private key through as a string, so signing failed with
   `expected Uint8Array, got type=string`. Extracted a `toSecretKey()` helper
   and reused it across `authenticate()`, `post()` and `comment()`.
   Not sent upstream (see branch model) — would fix [#1891](https://github.com/gitroomhq/postiz-app/issues/1891)
   and [#1610](https://github.com/gitroomhq/postiz-app/issues/1610).

2. **`fix(nostr): return the real event id so threads can be linked`**
   — `publish()` tried to learn the id of the note it had just sent by
   subscribing to the relay with an unrestricted filter, so it captured an
   older note or nothing. Replies were then signed against a wrong or
   `undefined` `['e', ...]` tag and threads never linked. `finalizeEvent()`
   already computes the id locally, so the relay round trip was dropped.
   Not sent upstream (see branch model). No issue filed upstream for this one.

3. **Infrastructure-only changes** (not for upstream):
   - `.github/workflows/build-containers.yml` — amd64 only, publishes to this
     fork's own GHCR package. Upstream builds amd64 + arm64 and stitches a
     multi-arch manifest; the Travelsats deployment is a single x86 host.
   - `Dockerfile.dev` — `pnpm install --frozen-lockfile` so rebuilds cannot
     silently re-resolve transitive dependencies. This is what protects
     against #1891 resurfacing on a fresh build.

No changes to business logic, database schema, or the public API surface.

## Production environment

- **Platform:** Coolify (self-hosted) on a Hetzner VPS — `cool.xplorers.ar`
- **Service:** `postiz-travelsats` (`isw888w8g4s8c8wswgg8kk08`), a Coolify
  one-click service bundling postiz + temporal + elasticsearch + redis +
  postgres.
- **Public URL:** https://social.xplorers.ar
- **Image:** `ghcr.io/cardugarte/postiz-app:<tag>` (was
  `ghcr.io/gitroomhq/postiz-app:v2.21.8`)

Only the `image:` line of the `postiz` container changes. Temporal, redis and
both postgres volumes are untouched, so rollback is just pointing the image
back at the upstream tag and redeploying.

## Release workflow

```bash
# Tag the deployment branch; the tag push triggers the build workflow,
# which publishes ghcr.io/cardugarte/postiz-app:<tag> and :latest
git checkout travelsats
git tag v2.23.0-ts.1
git push origin travelsats --tags
```

Then update the image tag on the `postiz` container in Coolify and redeploy.

Tag naming: `<upstream version>-ts.<n>` so the upstream base is always legible.

## Keeping the fork in sync with upstream

```bash
# One-time:
git remote add upstream https://github.com/gitroomhq/postiz-app.git

# Refresh the mirror:
git fetch upstream --tags
git checkout main && git merge --ff-only upstream/main && git push origin main

# Move the patches onto a newer release:
git checkout travelsats
git rebase v2.24.0
git tag v2.24.0-ts.1 && git push origin travelsats --tags --force-with-lease
```
