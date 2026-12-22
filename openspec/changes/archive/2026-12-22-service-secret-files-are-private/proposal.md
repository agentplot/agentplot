# Proposal

## Why

linkding, miniflux, ogham-mcp, paperless and subcog copy their passwords and tokens into env files under `/run` at startup, and openclaw's gateway copies its own into `/tmp/openclaw/provider-env`. None of them sets permissions, so each copy is readable by every user and process on the machine, and openclaw's sits at a path in `/tmp` that any user can create first.

## What Changes

- Each env file that linkding, miniflux, ogham-mcp, paperless and subcog write at startup can be read only by root from the moment it exists. systemd or podman, running as root, hands its values to the service.
- openclaw's gateway env file moves out of `/tmp` into a private runtime directory of the `openclaw` user.
- The openclaw node puts the gateway token into its config without showing it on a command line, where any user can read it.
- A readable copy left by an earlier release is removed when the service next starts, not at the next reboot.
- Every password and token still comes from the clan var it comes from today. No option, generator or variable name changes.
- The ogham-mcp and subcog specs get the `## Purpose` and `## Requirements` headers OpenSpec needs to update them. Their requirements keep their words.
- `services/CLAUDE.md` says how a server role writes an env file that holds a secret.

No check or script is added to the repository.

## Capabilities

### New Capabilities
- `service-secret-files`: where the services' passwords and tokens come from, and who can read the copies the services make of them.

### Modified Capabilities

None. The headers of `ogham-server`, `ogham-client`, `subcog-server` and `subcog-client` are repaired in the main specs directly, since no requirement of theirs changes.

## Impact

- Code: `services/{linkding,miniflux,ogham-mcp,openclaw,paperless,subcog}/default.nix`.
- Specs: headers of `openspec/specs/{ogham-server,ogham-client,subcog-server,subcog-client}/spec.md`.
- Docs: `services/CLAUDE.md`.
- Deployments: each service restarts once when a machine takes the change. Anything outside this repository that reads `/tmp/openclaw/provider-env`, or reads the `/run` env files as a user other than root, stops working.
