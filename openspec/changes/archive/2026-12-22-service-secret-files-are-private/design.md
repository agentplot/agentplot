# Design

## Context

See proposal.md for the motivation. How the copies are made today:

| Service | Written by | Copies | Read by |
|---|---|---|---|
| linkding | `podman-linkding` `preStart`, as root | `/run/linkding-db.env`, `/run/linkding-oidc.env` | podman, as root |
| miniflux | `miniflux-env` oneshot, as root | `/run/miniflux-db.env`, `/run/miniflux-admin.env`, `/run/miniflux-oidc.env` | systemd, as root |
| ogham-mcp | `ogham-mcp-env` oneshot, as root | `/run/ogham-mcp.env` | systemd, as root |
| paperless | `paperless-env` oneshot, as root | `/run/paperless.env` | systemd, as root |
| subcog | `subcog-env` oneshot, as root | `/run/subcog.env` | systemd, as root |
| openclaw server | `openclaw-provider-env` user oneshot, as `openclaw` | `/tmp/openclaw/provider-env` | the user's systemd, as `openclaw` |
| openclaw node | Home Manager activation, as the node's user | a `mktemp` file moved to `openclaw.json` | openclaw, as the same user |

Two facts shape the approach:

- systemd reads `EnvironmentFile` before it drops to the service's user, and podman reads `--env-file` as root. No service user needs access to a file in `/run`.
- Writing to a file that exists keeps its mode. A stricter umask alone leaves an old 0644 file readable until the next reboot.

The clan var files are already private (root's own at 0440, openclaw's owned by its user), so only the copies change.

## Goals / Non-Goals

**Goals:**
- One short pattern for every env file a root unit writes.
- The upgrade itself closes the exposure, without a reboot.

**Non-Goals:**
- Replacing env files with systemd credentials.
- Rotating secrets that were readable before this change.
- Changing which secrets a service takes. The paperless web process uses the secret key that nixpkgs' module generates in its data directory, over the one in `/run/paperless.env`; that stays as it is.
- Repairing the headers of specs other than ogham's and subcog's, or correcting what those four say.

## Decisions

### Root units: `umask 077`, then `rm -f`, then write

Each script starts with `umask 077` and `rm -f` of every env file the service can write, before its first write. The redirections, paths and variables stay as they are. The umask makes each new file 0600; the removal keeps an old file's mode from surviving. linkding and miniflux remove their OIDC file also when OIDC is off, so a stale one does not stay. The umask in linkding's `preStart` does not reach the container, since systemd runs `preStart` as its own process.

Alternatives:
- `chmod 600` after the write: the copy is readable until the `chmod` runs.
- `UMask=0077` on the unit: for linkding it would also apply to podman itself, and it does not solve the old file.
- `RuntimeDirectory` with mode 0700: works, but moves five services' paths and leaves the old files in `/run`.
- `LoadCredential`: these programs take their secrets from environment variables, so each would need a wrapper.

### openclaw server: a runtime directory of the user unit

`openclaw-provider-env` declares `RuntimeDirectory = "openclaw-provider-env"` and `RuntimeDirectoryMode = "0700"`, and writes `"$RUNTIME_DIRECTORY/env"` under `umask 077`. The gateway reads `EnvironmentFile = "%t/openclaw-provider-env/env"`; `%t` is the user's `/run/user/<uid>`, which is private to that user. `RemainAfterExit` keeps the directory while the gateway runs.

The script first runs `rm -f /tmp/openclaw/provider-env` and no longer makes `/tmp/openclaw`. It leaves the directory alone, because nix-openclaw makes and uses it for logs.

Alternative: `/persist/openclaw`, which is private too, but would put the secrets in the backups.

### openclaw node: `sed` reads its script from standard input

The activation passes the token inside `sed`'s arguments. `printf`, a bash builtin with no process of its own, pipes the substitution to `sed -f -` instead. The `mktemp` file is already 0600 under a random name, and the move keeps that mode, so the rest stays.

### The rule is one new capability

`service-secret-files` holds the rule for all six services. linkding has no server spec, and a copy of the rule in each service's spec would drift.

It also lets this change archive. OpenSpec refuses a delta to `ogham-server` or `subcog-server` while their requirements stand outside a `## Requirements` section, and a delta cannot add that header. A task adds the headers to the main specs directly; no requirement in them changes.

### The checks run the real scripts and add nothing to the repository

Each service's task carries one command. It evaluates the role, points the script's paths at a scratch folder that holds a readable old copy, runs the script with umask 022, and looks at the files' modes and contents. `chmod` does nothing during the run, so a file that is restricted after the write fails. The commands run on macOS and Linux from the repository's root.

## Risks / Trade-offs

- [Something outside this repository reads an env file as another user] → No reader exists here. The paths in `/run` stay, so root's readers keep working.
- [Values were readable before the upgrade] → The operator decides whether to rotate them; the clan vars generators do that without a code change.
- [The checks do not start systemd or podman] → They cover the scripts and the unit settings. The first deploy confirms that the services start.

## Migration Plan

Deploy as usual. The changed units restart, remove the old copies and write private ones. To roll back, deploy the previous revision; it writes `/tmp/openclaw/provider-env` again, and the `/run` files keep mode 0600 until a reboot.
