# Maintaining this repository

**Rebase on `upstream`, then take anything newer from `fork`.** Both, in that
order, every time. Neither remote alone is current.

## The remotes, and why there are four

| remote | points at | role |
| ------ | --------- | ---- |
| `origin` | `forgejo.bobbalisa.org/pillarsdotnet` | where this repository lives |
| `pillarsdotnet` | `github.com/pillarsdotnet` | the GitHub mirror, forked from `upstream` |
| `upstream` | `github.com/martinbaillie/vault-plugin-secrets-github` | the original, Vault-targeted |
| `fork` | `github.com/rknightion/openbao-plugin-secrets-github` | what the code here is a copy of |

The working tree is the **fork's** history, not the original's. The GitHub
mirror is nonetheless a fork of the **original**, so the fork relationship on
GitHub points where the project really came from.

## `main` tracks the forge, and GitHub is mirrored to

`git status`, `git pull` and `git push` all reach `origin`, the forge.
`branch.main.remote` is `origin` and no `pushRemote` is set, so nothing here
is split across two remotes any more.

**Do not push to `pillarsdotnet`.** A Forgejo push mirror keeps that copy
current -- on every commit, and every 8 hours regardless. Its branch filter
is empty, so it carries *every* branch the forge has, and because the remote
is registered `--mirror=push` it also deletes any branch GitHub has that the
forge does not. Push a branch to the forge and it appears on GitHub by
itself; push one straight to GitHub and the next sync removes it.

`upstream` and `fork` are fetch-only, the two sources for the rebase named at
the top of this file. `gh repo set-default` points at `martinbaillie`, the
original, so `gh pr create` still needs no arguments even though the mirror's
default branch is `main` and the original's is `master`.

## Why both, and not just one

Each is ahead of the other in a different direction, measured 2026-12-21:

- `fork` carries what makes this usable on OpenBao, and that is not only the
  SDK swap. It seal-wraps the App private key (`SealWrapStorage` on the config
  path, absent upstream), binds revocation to the issuer, forwards token
  minting from standby nodes to the active one, supports OpenBao's
  `ListPage` pagination, and tests against a real `bao` in CI.
- `upstream` is where new behaviour lands first and where the larger audience
  finds bugs. At the fork point `0ee76ab` it was 11 commits ahead; the fork
  had back-ported the four substantive ones and was missing one real feature
  (`33e1e76`, skipping inaccessible repositories when minting constrained
  tokens).

So `fork` lagging `upstream` is normal and expected, and a rebase that takes
only `upstream` would silently drop the OpenBao work.

## Building

**The ldflags are not optional.** `projectName` is injected at build time and
sets the HTTP User-Agent. Built without it, GitHub rejects every request with
"Request forbidden by administrative rules ... make sure your request has a
User-Agent header", which reads like a network or policy fault rather than a
missing build flag. Measured on 2026-12-21: adding the flag moved the error to
a proper GitHub-side 401.

```
go build -ldflags "-X $MODULE/github.projectName=... -X $MODULE/github.projectVersion=..." .
```

## Verified on OpenBao 2.7.4

Both codebases load and run: registered in the plugin catalog, `secrets enable`
completes the gRPC handshake, the config path withholds the key on read
(`prv_key <configured>`), and a token request signs a JWT and reaches
`api.github.com`. With a throwaway key both end at the same honest error,
`401 A JSON web token could not be decoded`.

## Licence

Apache-2.0, upstream's own. It stays that way: this is somebody else's work
with changes on top, so the GPLv3 that covers what is owned outright here does
not apply.
