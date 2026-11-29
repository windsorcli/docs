---
title: SOPS
description: Keep a context's secrets in a SOPS-encrypted file that you commit, and reference its keys from values.yaml, blueprint inputs, and .env files.
---

[SOPS](https://getsops.io) allows for storing encrypted secrets directly in a git repository. This approach is easy to operate, and removes the need for a third party for secrets sharing in your projects.

## Enable the provider

To use SOPS, you must [install](https://github.com/getsops/sops/releases) the `sops` CLI, version 3.10.0 or later. Only a single SOPS vault is allowed for a given context, and it can be enabled in the `values.yaml` file:

```yaml
# contexts/local/values.yaml
secrets:
  sops:
    enabled: true
```

## Create the file

Follow the [SOPS documentation](https://getsops.io/docs/) to establish your encryption option and configure your `.sops.yaml` file. This rule encrypts every context's secrets files for one age recipient:

```yaml
# .sops.yaml
creation_rules:
  - path_regex: contexts/.*/secrets(\.enc)?\.ya?ml$
    age: age1ufz7ckwlg4qkcmqp59c2cclkajhv0tgawm6sqcw39vr2g0mdffws6j9frc
```

You can then use SOPS to open a text editor for editing the context's secrets file:

```bash
sops contexts/local/secrets.enc.yaml
```

Your secret values can be placed in a YAML format organized by keys:

```yaml
database:
  password: example-password
```

The encrypted SOPS file that results does not store plain text secrets:

```yaml
database:
    password: ENC[AES256_GCM,data:6QXqXk8wrnjSZf0Sp/qANQ==,iv:...,type:str]
sops:
    age:
```

## Reference a key

Use the `secret()` helper in your `values.yaml` to reference SOPS secrets using the two-argument format:

```yaml
# contexts/local/values.yaml
environment:
  DB_PASSWORD: ${secret("sops", "database.password")}
```

If the secret is not stored at the corresponding location in the context's secrets files, you will receive an error:

```text
The SOPS secrets files have no value at database.api_key.
```

## Change a value

You can run the `sops` command to modify encrypted files:

```bash
sops contexts/local/secrets.enc.yaml
```

When you modify a value, you must re-run `windsor apply`. If you are relying on the Windsor hook functionality, you should add `NO_CACHE=1` to the command in order to bust the cache and re-inject the new secret, as described in [Caching](overview.md#caching):

```bash
NO_CACHE=1 windsor apply
```

## File names

Windsor supports a specific set of files for use with the SOPS provider:

1. `secrets.yaml`
2. `secrets.yml`
3. `secrets.enc.yaml`
4. `secrets.enc.yml`

Windsor loads the files in this order from `contexts/<context>/`. When two files define the same key, values are overridden from later files. These files are not included by default in the `.gitignore`, so will be checked in to source control.

Windsor decides whether a file is encrypted by trying to decrypt it, so `secrets.yaml` must be encrypted. A plaintext file throws an error:

```text
error: Windsor does not load the unencrypted secrets file /path/to/project/contexts/local/secrets.yaml.
hint: Encrypt the file with sops and save it as secrets.enc.yaml.
```

To encrypt a plaintext file in place, run:

```bash
sops -e -i contexts/local/secrets.yaml
```

Renaming a plaintext file to `secrets.enc.yaml` does not encrypt it. Always check to ensure sensitive files have been encrypted before pushing code.

## Troubleshooting

| Message starts with | Cause |
|---|---|
| `No secrets provider handles the vault "sops".` | `secrets.sops.enabled` is not `true` in the context's `values.yaml`. |
| `SOPS >= 3.10.0 is required but was not found on PATH.` | Install `sops` 3.10.0 or later. |
| `Windsor does not load the unencrypted secrets file` | `secrets.yaml` or `secrets.yml` is plain text. Encrypt it with `sops -e -i`. |
| `Windsor cannot decrypt the secrets file` | Your key cannot decrypt an `.enc` file. Run the `sops --decrypt` command from the hint to see the key SOPS looked for. |
| `The SOPS secrets files have no value at` | No file defines that dot-path. |

A file encrypted only for keys that you do not have fails with:

```text
error: Windsor cannot decrypt the secrets file /path/to/project/contexts/local/secrets.enc.yml: sops decryption failed: Failed to get the data key required to decrypt the SOPS file.
hint: Make sure that your sops key can decrypt the file. Run 'sops --decrypt /path/to/project/contexts/local/secrets.enc.yml' to see the full error.
```

To give a teammate access, add their key to `.sops.yaml`. Then someone whose key can already decrypt the file re-encrypts it for the new key list:

```bash
sops updatekeys contexts/local/secrets.enc.yml
```

## See also

- [Secrets overview](overview.md): reference syntax, where references go, caching, masking
- [1Password](1password.md): the other provider
