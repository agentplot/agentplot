# Verification

The checks pass, all tasks are done, and the work meets every requirement and scenario. Verified at 546f9d3, against the bolt `services-keep-their-secret-files-private` at 736be4e.

## Checks

- `sluice exec bolt/services-keep-their-secret-files-private`: passed, 1 task (`nix flake check`, on aarch64-darwin; it omits the other systems).
- `openspec instructions apply --change service-secret-files-are-private --json`: 12 of 12 tasks complete.
- `openspec validate service-secret-files-are-private --strict`: valid.
- The check command of each task, 1.1 to 3.4, run as written: all 12 exit 0.

## Requirements

| Requirement | Scenario | Evidence |
|---|---|---|
| Services take their secrets from clan vars | Service starts | Each script reads its values from the clan vars' paths; checks 1.1 to 1.5, 2.1 and 2.2 find the var's value in the files written |
| | Secret changes | By reading: each script reads the vars anew on every run and rewrites its files; nothing is kept from an earlier run |
| Copies of a secret are private from creation | Env file of a system service | Checks 1.1 to 1.5: mode 0600 with `chmod` disabled and a starting umask of 022. Owned by root by reading: the units that write them set no `User` |
| | Env file of the openclaw gateway | Check 2.1: file 0600, `RuntimeDirectoryMode` 0700; written by a user unit of `openclaw` |
| | Readable copy from an earlier release | Checks 1.1 to 1.5 start from a 0644 file and end with a 0600 one; `rm -f` comes before the first write in every script |
| No copy of a secret at a fixed path in /tmp | Gateway env file is outside /tmp | Check 2.1: the gateway reads `%t/openclaw-provider-env/env`; the only `/tmp` path left in the six services is the removal of the old file |
| | Old gateway env file is removed | Check 2.1: the old file is gone after the script runs |
| Secrets stay off command lines | openclaw node writes its config | Check 2.2: the trace shows no program with the token in its arguments; the config holds the token at mode 0600 |

By reading, the startup scripts of the other services hand secrets only to `printf` and `echo`, which are bash builtins, and to a here-document.

The four repaired specs (`ogham-server`, `ogham-client`, `subcog-server`, `subcog-client`) change only in their headers, and `services/CLAUDE.md` states the rule.

## Limits

- No systemd or podman was started. The first deploy confirms that the services start, as the design says.
- Outside this change's scope: the clan vars generator `subcog-jwt-token` passes the JWT secret to `openssl dgst -hmac` as an argument. It runs when vars are generated, not at a service's startup or activation, so the requirement does not cover it.
