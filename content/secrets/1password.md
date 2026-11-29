---
title: 1Password
description: Read 1Password item fields through the op CLI on a workstation or a service account in CI, and use them as Terraform inputs or other secret references.
---

Teams who use 1Password may rely on it as their central secrets store when providing sensitive values as blueprint inputs. The following guide will walk you through including a 1Password vault in your project.

Before reading the following you should familiarize yourself with the basics of secrets management in the [Secrets overview](overview.md).

## Declare the vaults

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

Reference 1Password secrets by using the `secret()` helper and passing the three part argument format.

```yaml
terraform:
- path: example/my-app
  inputs:
    api_token: ${secret("development", "stripe", "api_key")}
```

If you leave out the field, the reference fails before Windsor calls `op`, and the variable holds this error:

```text
The secret("development", "stripe") call names no field, which a 1Password vault needs.
```

## Sign-in

Windsor projects may be built initially from a local workstation. As a project matures, and you begin managing production infrastructure, these contexts tend to be managed from a CI/CD environment. Authenticating to 1Password differs depending on these scenarios.

### On a workstation

When on a local workstation, Windsor commands call out to the [`op` CLI](https://www.1password.dev/cli), version 2.15.0 or later, which is required when a 1Password vault is configured. To sign in to 1Password, run:

```bash
op signin --account <url>
```

With the 1Password desktop app integration on, the app asks you to approve the request when the first secret is resolved. If the request waits for more than 3 seconds, Windsor prints a reminder:

```text
Waiting for 1Password (my.1password.com) to resolve secret "op://Development/stripe/api_key". Approve the request in the 1Password app if it is asking.
```

Secrets resolution defaults to a 30s timeout. To increase the timeout, set `WINDSOR_OP_TIMEOUT` to a duration such as `2m`. If a request times out, you will receive an error:

```text
Timed out after 30s waiting for 1Password (my.1password.com) to resolve secret "op://Development/stripe/api_key".
```

### In CI

In CI, set `OP_SERVICE_ACCOUNT_TOKEN` to a [service account](https://www.1password.dev/service-accounts) token. The service account should have read access to the vaults you wish to use. When the variable is set, Windsor commands use the 1Password SDK, and authenticate and retrieve secrets directly with the token. The `url` key in the vault configuration is ignored in this case, as the url is determined implicitly by the token. 1Password's [CI/CD integrations](https://www.1password.dev/ci-cd) cover setting the token in GitHub Actions and other CI systems.

When using a service account token, you will not be able to pull secrets from multiple 1Password accounts as you can in a context you deploy from a local workstation.

## Check access before a run

Commands that run Terraform, such as `plan`, `apply`, `up`, and `destroy`, check access to each 1Password account before they start. If an account is not signed in, the command stops with the following error:

```text
1Password isn't signed in for my-company.1password.com. op said: [ERROR] 2026/11/26 19:54:07 account is not signed in
Run `op signin --account my-company.1password.com`.
```

## Performance

Retrieving a secret from a remote provider is an expensive operation. Each secret performs a single round-trip request to 1Password. If secrets are injected as [environment variables](overview.md#shell-environment), using the Windsor [hook](../contexts/environment-injection.md#set-up-the-shell-hook) would slow down every prompt refresh. To improve performance, these values are cached in the environment and only loaded once per session. To break the cache, set `NO_CACHE=1`, as described in [Caching](overview.md#caching).

## Troubleshooting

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

- [Secrets overview](overview.md): reference syntax, where references go, caching, masking
- [SOPS](sops.md): the other provider
