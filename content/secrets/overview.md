---
title: Overview
description: Put secret() references in Terraform inputs, values.yaml, .env files, or Kubernetes Secrets. Learn when Windsor decrypts them and where the values go.
---

Windsor supports importing secrets from secure vaults. Both SOPS and 1Password are currently supported. Secrets may be referenced by in templates, allowing for sensitive values to be passed securely in to both Terraform inputs and injected as Kubernetes secrets.

Secrets providers are configured in a context's `values.yaml` file under the `secrets:` key.

<!-- ai: expand on this with examples as necessary, no need to overlap with the individual provider docs, link as necessary, be tasteful -->

<!--
- config files are in git; a plaintext credential in `values.yaml` or `blueprint.yaml` gets committed (problem; no claim)
- the file holds a `secret()` reference; the value stays in a secret store (live, claim 1)
- resolved only by commands that ask for values (live, claims 11–14)
- never written back to a file, `terraform.tfvars` included (live, claim 16)
- two providers: SOPS, encrypted files in the context; 1Password, vault items (live, claims 2–3)
- one context can use both (live, claim 30)
-->

## Write a reference

You can reference secrets from most Windsor managed files including the `values.yaml` and `blueprint.yaml`. The form of the secrets reference is as follows:

```
${secret("<vault>", "<item>", "<field>")}
```

Depending on the provider, fields take on slightly different meanings. For SOPS, only two fields are used (see below). <!-- ai: improve the reference or anchor to the right section -->

The following example injects secrets directly in to your environment, with two examples from SOPS and 1Password respectively:

<!--
- form: `${secret("<vault>", "<item>", "<field>")}` (live, claim 1)
- 2 or 3 string arguments (live, claim 1)
- vault `sops`, any case: item is the dot-path of a key (live, claim 2)
- SOPS third argument joined to the item with a dot: `"database.admin", "user"` reads `database.admin.user` (live, claim 2; optional detail)
- any other vault: a key under `secrets.onepassword.vaults`; third argument, the field label, required (live, claim 3)
- the first provider that owns the vault resolves the reference (live, claim 4)
- no owner: `No secrets provider handles the vault "<vault>".` (live, claim 4)
- wrong argument count: `The secret() helper takes 2 or 3 arguments, but the call has <n>.` (source, error table)
- SOPS enabled and each 1Password vault declared in `values.yaml`: link the provider pages (live, SOPS claim 1, 1Password claim 1)
-->

```yaml
environment:
  DB_PASSWORD: ${secret("sops", "database.password")}
  STRIPE_KEY: ${secret("development", "stripe", "api_key")}
```

If you reference a vault that is non-existent or not configured properly, you will receive an error on `windsor init` and other commands expecting secret resolution:

```text
No secrets provider handles the vault "sops".
```

## Where to use a secret

<!-- ai: list the exact places -->
<!--
- five places, one consumer each (claims 5–8, 27)
-->

### Terraform inputs

<!--
- component `inputs:` in `blueprint.yaml` (live, claim 5)
- `plan` and `apply` pass the input as `TF_VAR_<input>` (live, claim 5)
- hook sets `TF_VAR_<input>` inside `terraform/<module>`, unsets it at the root (live, Commands: Hook in and out of a module folder)
- link for the hook: `../contexts/environment-injection.md#set-up-the-shell-hook`
-->

Terraform input variables can be marked as `sensitive` and will accept and mask sensitive inputs. Windsor can pipe secrets directly into Terraform commands using just-in-time environment variable injection as `TF_VAR_sensitive_input` values. For example, in a facet or `blueprint.yaml` file:

```yaml
terraform:
- path: example/my-app
  inputs:
    api_token: ${secret("development", "stripe", "api_key")}
```

When a `windsor apply` command applies Terraform's `example/my-app` component, it injects the variable `TF_VAR_api_token=<unencrypted value>` in to the active session.

### Values in values.yaml

Inputs to a blueprint can be marked as sensitive in the `schema.yaml`. These values may then reference and pass secrets in to the facet composition phase. Facets map these secrets to Terraform sensitive inputs and Kubernetes secrets. For example, the Hetzner provider gets its API key via the `values.yaml` as follows:

<!--
- a credential property takes a reference as its value (source, claim 6)
- core marks `hetzner.token` `sensitive: true` (source, claim 6, core `contexts/_template/schema.yaml:432-435`)
- the blueprint passes the value to the components that read the property (source, claim 6)
- `windsor show values` printed the reference as written, not `<sensitive>` (live, Known problems)
-->

```yaml
# contexts/production/values.yaml
hetzner:
  token: ${secret("development", "hetzner", "token")}
```

### Provider credentials in terraform/.env
<!-- ai: Make sure to link to docs that talk about .env files in more detail -->

You can write `.env` files in the context folder to set contextual environment variables. These files can also accept secrets references. To inject a credential in to Terraform, you could create a `contexts/production/terraform/.env` file and include the following:
<!--
- providers read credentials from env vars: `HCLOUD_TOKEN`, `VSPHERE_PASSWORD` (live, claim 7)
- file: `contexts/<context>/terraform/.env` (live, claim 7)
- exported to Terraform in `plan` and `apply`; to the shell only inside a module folder (live, claim 7)
- the file holds references, so a team can share it; each person's SOPS key or 1Password sign-in supplies the values (follows from claims 2–3)
- `contexts/<context>/.gitignore` ignores `.env`, which also matches `terraform/.env` (live, claim 9)
- `!terraform/.env` in that `.gitignore` to commit it (follows from claim 9; not run)
- macOS and Linux: warning when group or other can read a `.env` (live, claim 10)
- `chmod 600` clears it; no check on Windows (live, claim 10)
-->

```text
VSPHERE_PASSWORD=${secret("development", "vsphere", "password")}
```

**NOTE:** `.env` files are included in the `.gitignore` file by default, and should be created with file mode `0600`. You will be warned otherwise:

```text
Warning: contexts/local/terraform/.env is readable by group/other; it may contain credentials. Consider running: chmod 600 contexts/local/terraform/.env
```

### Shell environment

Environment variables may also be configured directly in the `values.yaml` file. In this case, secrets references work as follows:

<!--
- `environment:` in `values.yaml` and `contexts/<context>/.env` reach every shell in the context (live, claim 8)
- hook resolves each reference at the first prompt of a new shell (live, claim 14)
- every process started from that shell can read the value (live, claim 12: `exec` child saw a 64-character token)
- each 1Password reference is one `op` call; many references slow the first prompt (source, 1Password claim 11)
-->

```yaml
# contexts/local/values.yaml
environment:
  DB_PASSWORD: ${secret("sops", "database.password")}
```

**WARNING:** Injecting secrets as environment variables is not recommended. Where possible, use more direct methods such as Terraform inputs or Kubernetes secrets.

### Kubernetes Secrets

<!-- ai: link to docs on flux systems -->

You can map secrets from a provider directly to a Kubernetes secret on a flux system. In either a facet or a `blueprint.yaml`, the following entry would result in a secret being created in the XYZ namespace <!-- ai: Find a good example that looks like something you'd expect in core -->

<!--
- `flux:` system's `secrets:` block (source, claim 27)
- each entry a Kubernetes Secret whose `data` values are references (source, claim 27)
- resolved at apply time, never written to a file (source, claim 27)
- link: `../blueprints/facets.md#kubernetes-secrets`
-->

### Kustomize substitutions

<!-- ai: Validate this and lets file a bug if this is something we can prevent. Go ahead and write a light paragraph about where secrets are blocked, how we protect secrets being fed to the wrong places, etc... and lets make sure the code enforces some of this -->
<!--
- Windsor writes substitutions to a ConfigMap, plain text (live, claim 26)
- a facet substitution that references a `sensitive` property is rejected (source, claim 26)
- a `secret()` call in a substitution is not checked; it lands in the ConfigMap as written (live, claim 26)
- a top-level `substitutions:` entry in the context's `blueprint.yaml` was not rejected (live, Known problems)
-->

```text
Substitution "hcloud_token" references sensitive property "hetzner.token".
```

## Under the hood

<!-- ai: update this because the kubernetes secrets are new -->

<!--
- diagram: config files → Windsor command → secret stores → Terraform process and shell; `terraform.tfvars` gets no value (Prepared blocks)
-->

```mermaid
flowchart LR
  subgraph Config["Config files"]
    Refs["values.yaml · blueprint.yaml<br/>.env · terraform/.env<br/>secret() references"]
  end
  subgraph Windsor["Windsor"]
    Cmd["plan · apply · up · exec<br/>shell hook"]
  end
  subgraph Stores["Secret stores"]
    SOPS[("SOPS file<br/>decrypted in memory")]
    OP[("1Password<br/>op CLI or SDK")]
  end
  subgraph Dest["Receives the value"]
    TF["Terraform process<br/>TF_VAR_name and env"]
    Env["Shell<br/>environment and .env variables"]
  end
  Tfvars["terraform.tfvars<br/>comment only"]
  State["Terraform state<br/>when a resource uses the value"]
  Out["Command output<br/>shown as ********"]

  Refs -->|read| Cmd
  Cmd -->|decrypt| SOPS
  Cmd -->|fetch| OP
  Cmd --> TF
  Cmd --> Env
  Cmd -.->|no value| Tfvars
  TF --> State
  TF --> Out
```

### When Windsor decrypts

<!--
- composition leaves each `secret()` call as written; `windsor show blueprint` prints the reference (live, claim 15)
- `plan`, `apply`, `up`, `destroy`, `bootstrap`, `install`: every reference in the context (live, claim 13)
- every reference means inputs, `terraform/.env`, `environment:`, and `contexts/<context>/.env`; the Terraform process sees all of them (live, claim 13, phase 1b)
- `windsor exec`: always decrypts `environment:` and `.env` for the child (live, claim 12)
- the hook runs `windsor env --decrypt --hook` at each prompt (live, claim 14)
- the hook resolves `environment:` and `.env`; inside a module folder also that component's inputs and `terraform/.env` (live, claim 14)
- `windsor env`: `********` per reference; `windsor env --decrypt`: the value (live, claim 11)
- `up` and `bootstrap` resolve every Kubernetes Secret's references before the first Terraform apply; a missing item stops the run before any change (source, claim 28; not in v0.10.0)
- Terraform commands check 1Password access first: link `1password.md#check-access-before-a-run` (live, claim 29)
-->

Windsor decrypts sensitive values conservatively and only in moments when they are needed. Part of the responsibility of helping limit scope lies with the blueprint author, ensuring sensitive inputs are marked `sensitive` and map directly to the components that need them.

<!-- ai: prove the below and correct it as necessary -->

The main Windsor lifecycle commands including `plan`, `apply`, `up`, `destroy`, `bootstrap`, and `install`, all decrypt secrets at the moment a Terraform module is applied or a Kubernetes secret is injected.

Both the `env` and `exec` commands will decrypt secrets referenced as environment variables, and inject them immediately in to the shell's session.

```yaml
- path: example/my-app
  inputs:
    api_token: ${secret("sops", "database.password")}
```

### Where the value goes

<!--
- generated `.windsor/contexts/<context>/terraform/<module>/terraform.tfvars` never holds the value (live, claim 16)
- module declares `sensitive = true`: `# <name> = "(sensitive)"`; otherwise `# <name> = null` (live, claim 16)
- Terraform receives `TF_VAR_<name>` for the length of the run (live, claim 5)
- a resource that uses the value puts it in Terraform state (live, claim 19)
- default local backend: `.windsor/contexts/<context>/.tfstate/<module>/terraform.tfstate` (live, claim 19)
- keep state in an encrypted backend (advice; no claim)
- SOPS: decrypted in memory, through the SOPS library (source, claim 31)
- 1Password: the `op` CLI or the SDK returns the value to Windsor (source, claim 31)
-->

Terraform variables files (`*.tfvars`) are generated on-the-fly during a blueprint deployment. These files do not receive sensitive values, so no secrets are written to file. Terraform only receives secrets as environment variables like `TF_VAR_sensitive_input`.

If secrets are wired in to Terraform resources, these values may also be stored in the Terraform backend state. It is suggested to use secure, encrypted Terraform backends. By default, Windsor creates and uses encrypted object stores for backend state.

<!-- ai: I don't know what these examples are for but you can carry out some documentation around them if it flows well -->

```text
# api_token = "(sensitive)"

# plain_token = null
```

### Caching

<!--
- the hook keeps each resolved value in the shell; no provider call at later prompts (live, claim 20)
- covers `environment:`, `.env`, `terraform/.env`, a component's `TF_VAR_` variables (source, claim 21)
- a new shell resolves everything again (live, claim 20)
- after a change, an open shell keeps the old value (live, claim 20: `example-password` after the `sops` edit)
- `NO_CACHE=1` or `NO_CACHE=true` for one prompt fetches again (live, claim 20)
- `windsor exec` and `windsor env` without `--hook` never use the cache; they set `NO_CACHE=true` when unset (live, claim 22)
- a variable that failed holds an error marker; the hook retries it at every prompt (live, claim 23)
- a provider slow to fail slows every prompt (follows from claim 23)
-->

To keep from re-fetching secrets from the backend, values you wish to inject as context level environment variables are not retrieved if they are already present. Consequently, if you change a secret value, you may need to force a refresh. To do so, set the `NO_CACHE` environment variable as follows:

```bash
export NO_CACHE=1
```

### Masking

<!--
- each resolved value becomes `********` in printed output: plans, applies, error messages, `exec` output (live, claims 12, 17)
- exact match only; a base64 encoding of the value printed in full (live, claim 17)
- provider values masked at any length; plain `.env` values have a length floor (source, claim 18)
- do not rely on masking alone (advice; follows from claim 17)
-->

All outputs from the CLI are actively scrubbed for sensitive data. If a secret value is present, its output is redacted with `********`.

```text
Changes to Outputs:
  + plain_token     = "********"
  + plain_token_b64 = "cm90YXRlZC1wYXNzd29yZA=="
```

**WARNING:** Converting a sensitive value to a base64 encoded string risks exposing sensitive values. Ensure that Terraform input values and schema are marked `sensitive` where applicable.

## Troubleshooting

<!--
- a failed reference leaves `<ERROR: ...>` in its variable (live, claim 23)
- find markers: `env | grep '<ERROR'` (live, claim 24)
- PowerShell: `Get-ChildItem Env: | Where-Object { $_.Value -like '*<ERROR*' }` (not run; from the old page)
- the hook prints no errors, so a broken project cannot break the prompt (live, claim 25: 0 bytes, exit 0)
- `windsor env --decrypt` prints markers with the error text (live, claim 25)
- a failure that stops the whole command prints `error:` and `hint:` and exits 1, with or without `--verbose` (live, claim 25)
- `--verbose` adds the failing expression and a caret (live, claim 25)
-->

If secrets fail to render properly, this is indicated at runtime or, if injected in to your environment, will be indicated on the value itself. If using the Windsor hook, you can investigate using the following:

```bash
env | grep '<ERROR'
```

For example, if a value is missing or misspelled:

```text
API_KEY=<ERROR: failed to evaluate expression '${secret("sops", "database.api_key")}': failed to evaluate expression 'secret("sops", "database.api_key")': The SOPS secrets files have no value at database.api_key. (1:1)
```

If you fail to encrypt a file, putting plain text secrets directly in a `secrets.yaml` file, you will also receive an error, and are instructed to remediate by encrypting it with sops:

```text
error: Windsor does not load the unencrypted secrets file /path/to/project/contexts/local/secrets.yaml.
hint: Encrypt the file with sops and save it as secrets.enc.yaml.
```

## Choosing a provider

<!-- ai: add links -->

If you would like a quick and cheap way to securely store secrets in git, look into SOPS. If you are already a 1Password user, it's the one to use and tends to be operationally simpler than SOPS. Otherwise, you may inject sensitive values as environment variables on your own.

<!--
- SOPS: secrets in the repository, encrypted; versioned and reviewed like any file; no external service (live, SOPS claims 3, 9)
- 1Password: vaults the team already manages; rotate by editing the item (live, 1Password claim 4)
- one context can use both (live, claim 30)
- links: `sops.md`, `1password.md`
-->
