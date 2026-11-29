---
title: 1Password
description: Read 1Password item fields through the op CLI on a workstation or a service account in CI, and use them as Terraform inputs or other secret references.
---

<!--
- for teams that already keep credentials in 1Password (scope; no claim)
- one field of one item per reference (live, claim 4)
- workstation: the `op` CLI with the user's own sign-in; link `https://developer.1password.com/docs/cli/` (live, claim 4)
- CI: the 1Password SDK with a service account; link `https://developer.1password.com/docs/service-accounts/` (live, claim 9; bogus token only)
- `op` 2.15.0 or later on `PATH` whenever a context declares a vault (source, claim 3)
-->

Teams who use 1Password may rely on it as their central secrets store when providing sensitive values as blueprint inputs. The following guide will walk you through including a 1Password vault in your project.

Before reading the following you should familiarize yourself with the basics of secrets management. <!-- ai: need a link or someting here -->

## Declare the vaults

<!--
- each vault an entry under `secrets.onepassword.vaults` in the context's `values.yaml` (live, claim 1)
- the entry's key is the first `secret()` argument (live, claim 1)
- `name`: the vault's name in 1Password (live, claim 1)
- `url`: sign-in address of the account holding the vault (live, claim 1)
- `op` picks the account by `url` through `--account`, so one context can mix accounts (source, claim 5; one account run)
- set both on every vault (live, claim 1)
- `id` replaces the key as the alias; the reference calls it the vault ID; leave off or ask (source, claim 2, Known problems)
-->

1Password secrets vaults can be configured under the `secrets.onepassword.vaults` key as follows:

```yaml
# contexts/production/values.yaml
secrets:
  onepassword:
    vaults:
      personal:
        url: my.1password.com
        name: Personal
      development:
        url: my-company.1password.com
        name: Development
```

The section key, in this case either `personal` or `development`, is the first entry to the `secret()` helper, _e.g._ `${secret('personal', 'The Criterion Channel', 'password')}`.

## Reference an item

<!--
- three arguments: vault key, item name, field label (live, overview claim 3)
- field: the label shown in the item: `password`, `username`, a custom field label (live, claim 6: custom field on a Secure Note)
- no field: fails before any `op` call, `The secret("<vault>", "<item>") call names no field, which a 1Password vault needs.` (live, claim 12)
- where references go: link `overview.md#where-to-use-a-secret`
-->

Reference 1Password secrets by using the `secret()` helper and passing the three part argument format.

```yaml
terraform:
- path: example/my-app
  inputs:
    api_token: ${secret("development", "stripe", "api_key")}
```

If you fail to provide the correct number of arguments, Windsor commands will return an error:

```text
The secret("development", "stripe") call names no field, which a 1Password vault needs.
```

## Sign-in

<!--
- client from the environment: no `OP_SERVICE_ACCOUNT_TOKEN` → `op`; set → SDK (live, Defaults)
-->

Windsor projects may be built initially from a local workstation. As a project matures, and you begin managing production infrastructure, these contexts tend to be managed from a CI/CD environment. Authenticating to 1Password differs depending on these scenarios.

### On a workstation

<!--
- per reference, `op item get --vault <name> --fields <field> --reveal --account <url> -- <item>` (live, claim 4)
- `op` must be signed in to the `url` account (source, claim 5)
- desktop app integration on: `op` asks the app to unlock (source, claim 7)
- otherwise `op signin --account <url>` first (live: preflight remediation text)
- after 3 s of waiting, the approval reminder (source, claim 7)
- each call times out after 30 s (source, claim 8)
- `WINDSOR_OP_TIMEOUT` in Go duration syntax, `45s`, `2m` (live, claim 8: `1ms`)
-->

When on a local workstation, Windsor commands call out to the `op` CLI, which is required when a 1Password vault is configured. To sign in to 1Password, run:

```
op signin --account <url>
```

If you are not signed in, you will be prompted when the first secret is resolved. Secrets resolution defaults to a 30s timeout. To increase the timeout, set `WINDSOR_OP_TIMEOUT` to a duration such as `2m`. If a request times out, you will receive an error:

```text
Waiting for 1Password (my.1password.com) to resolve secret "op://Development/stripe/api_key". Approve the request in the 1Password app if it is asking.
```

### In CI

<!--
- `OP_SERVICE_ACCOUNT_TOKEN` set to a service account token (live, claim 9)
- SDK path, never prompts (source, claim 9)
- the service account must read every declared vault (source, claim 9)
- the SDK ignores `url`; the token determines the account (source, claim 9)
- one token for every vault; vaults in two service accounts cannot mix (source, Limits)
-->

In CI, Windsor commands use the 1Password SDK, and can authenticate and retrieve secrets directly using the `OP_SERVICE_ACCOUNT_TOKEN` in the CI environment. The `url` key in the vault configuration is ignored in this case, as the url is determined implicitly by the token. <!-- ai: reference 1Password for CI/CD docs, or refer to the 1Password action? -->

When using a service account token, you will not be able to pull secrets from multiple 1Password accounts as you can in a context you deploy from a local workstation.

## Check access before a run

<!--
- `plan`, `apply`, `up`, `destroy`, `bootstrap`, `upgrade` check each account once before changing anything (live, claim 10)
- `op`: `op whoami --account <url>`; SDK: a vault list (source, claim 10)
- step label `Checking 1Password access (<url>)`, or `(service account)` (live, claim 10)
- a failure stops the command and lists every account that failed (live, claim 10)
- shipped in v0.10.0 (source, d01364c8e)
-->

Access to relevant 1Password vaults is checked before a process uses a secret. If the process is not able to authenticate and retrieve a secret, you will receive the following error:

```text
1Password isn't signed in for my-company.1password.com. op said: [ERROR] 2026/11/26 19:54:07 account is not signed in
Run `op signin --account my-company.1password.com`.
```

## Performance

<!--
- each reference is a separate `op` or SDK call; many references slow a new shell or a command (source, claim 11)
- the hook caches each value for the life of the shell (live via SOPS, claim 11)
- after an item changes: a new shell, or one prompt with `NO_CACHE=1`; link `overview.md#caching` (live via SOPS, claim 11)
-->

<!-- ai: provide links below where relevant -->

Retrieving a secret from a remote provider is an expensive operation. Each secret performs a single round-trip request to 1Password. If secrets are injected as environment variables, using the Windsor hook would slow down every prompt refresh. To improve performance, these values are cached in the environment and only loaded once per session. To break the cache, set `NO_CACHE=1`.

## Troubleshooting

<!--
- a failed reference leaves an error marker; finding markers: link `overview.md#troubleshooting` (live, overview claim 23)
- each message names the cause, then `op said: <stderr>` (live, claim 13)
- `op` stderr truncated to 300 characters (source, Limits)
- the message table (Prepared blocks)
- a typo in `url` gives "no account" from a reference but "isn't signed in" from the access check (live, Known problems)
-->

| Message starts with | Cause |
|---|---|
| `No secrets provider handles the vault "<key>".` | The first argument is not a key under `secrets.onepassword.vaults`. |
| `The secret(...) call names no field` | The reference has two arguments. 1Password requires the field too. |
| `1Password has no such item or vault` | The item name, or the vault's `name`, does not match 1Password. |
| `1Password has no such field` | The item has no field with that label. |
| `1Password has no account <url>.` | `op` knows no account at `url`. Check the `url`, or run `op account add --address <url>`. |
| `1Password isn't signed in for <url>.` | Run `op signin --account <url>`. |
| `Couldn't reach the 1Password desktop app` | Unlock 1Password, and check that Settings > Developer > Integrate with 1Password CLI is on. |
| `Timed out after 30s waiting for 1Password` | Nobody approved the request in time. Approve it, or raise `WINDSOR_OP_TIMEOUT`. |
| `1Password rejected the service account token` | `OP_SERVICE_ACCOUNT_TOKEN` is not a valid service account token. |
| `Failed to read secret "op://..." from 1Password (<url>).` | Any other `op` failure. Read the `op said:` text. |

## See also

<!--
- `overview.md`: reference syntax, where references go, caching, masking
- `sops.md`: the other provider
-->
