---
name: hobo
description: Use the Hobo CLI to synchronize controller identities, plan or apply development machine configuration over SSH, diagnose Hobo tunnels and signing sessions, or restore managed settings. Use for hobo-rs workflows, not generic SSH or Git tasks.
---

# Hobo

These examples target the 0.1.0 development CLI from [hobo-rs/hobo](https://github.com/hobo-rs/hobo). Check `hobo --version` and the relevant subcommand's `--help` before assuming an option exists. The skill itself does not install Hobo.

## Establish the boundary

- Identify the trusted controller and the development target. A target only needs the filtered public settings. Keep the vault, repository token, private key backups and master password on trusted controllers.
- Use existing user authorization for the specific target and scope. A request for a diagnosis or preview authorizes inspection only. Before changing login access, signing identity, forwarding permissions, startup settings or a remote vault, check that the proposed change is within that scope.
- Use `--json --no-input` for unattended inspection. Read both the exit status and the result. Exit 3 means partial failure. Report failed machines individually. Do not print raw profiles or environment dumps. Use a private local terminal for hidden prompts and never request secrets in chat, command arguments or logs.

## Inspect first

```sh
hobo --json status
hobo --json diff dev
hobo --json doctor dev
```

Replace `dev` with the requested alias. `status` shows local records. `status --live` contacts every registered machine. `diff` without a target inspects the local candidate. `doctor dev --check-proxy` makes a real HTTPS request to github.com via the target proxy. A TCP listener alone proves neither proxy health nor signing access.

## Synchronize controllers

On a trusted controller, `hobo collect` writes a local candidate. Use `--ssh-public FILE.pub` for a specific key. Review `hobo diff`. Use `hobo init gh:OWNER/PRIVATE_REPO --create` only for an explicitly requested new vault. Omit `--create` to join an existing one. Check repository identity and privacy before creating anything.

`hobo push` publishes the candidate. `hobo pull` reviews an incoming snapshot on this controller. Neither deploys to targets. Existing private backups are carried forward. Include new private files only when the owner explicitly selects them through the private CLI. Never export private keys on the user's behalf for routine setup. Verify fingerprints during restoration. Preserve earlier keys while testing a replacement.

`hobo lock` forgets a stored unlock credential. `hobo passwd` re-encrypts the latest snapshot. Neither revokes existing sessions or historical ciphertext.

## Deploy and connect

1. Check the trusted SSH alias and host key. Never disable host key checking. Linux x64 and ARM64 targets need Git, Bash, awk, GNU coreutils and the required signing tools. A complete controller built with `cargo xtask build` transfers a temporary, checksum-verified helper under the target home for remote plans and changes. Check execution permissions there. Remote HTTPS checks require curl.
2. Register with `hobo add dev --proxy 17897` only when registration is requested. The number is the remote loopback port. Omit it for a target without a proxy. Add `--login-key` only to manage login authorization.
3. Preview `hobo deploy dev`. Check the account, changed files, proxy protocol, full login and signing fingerprints. Apply the reviewed changes with `--apply`. Automation uses `--authorize` for login changes and `--accept-signing` for signing changes. Do not infer these permissions from a general sync request.
4. Recheck `hobo diff dev`. Use `hobo sync dev` for incremental changes. `sync --all` has a broader scope. For self-service use `hobo export dev -o bundle.json` on the controller and `hobo setup bundle.json` on the target. Preview before applying.
5. For session access use `hobo connect dev`. Add `--agent` or `--gpg PATH_TO_LOCAL_EXTRA_SOCKET` only for a trusted account and an authorized session. Consider `--ttl 3600`. Remote processes can use forwarded keys while connected. Verify Git repository access and signer fingerprints separately. Never disable signing to make a failed commit pass.

## Proxy and recovery

- Use `hobo proxy` to discover local candidates and `hobo proxy --check` to verify one. Prefer a dedicated SSH alias without existing forwards. Use `hobo daemon dev --auto` in the foreground or `hobo service start dev --local-port 7897` with a confirmed local port. Login startup is a separate `service install` preview and requires `--apply`. Never kill an unknown listener.
- Check `status --live`, then `doctor dev --check-proxy`. Stop only the requested supervisor with `service stop dev`. Close personal agent sessions separately.
- Preview `clean dev` to remove managed entries, `restore dev` to restore managed settings against the baseline, or `remove dev` to clean and forget the registration. Each needs `--apply` to write. Preserve unrelated edits and stop on conflicts. Cleanup pauses sync until an explicit deployment.
- During rotation, stage the new grant alongside the old one. Verify a separate login with the replacement before previewing retirement with `deploy dev --alternate-login`. Confirm a working alternative before any revocation. A pending offline removal is still outstanding. Retry it when reachable and verify the result.
