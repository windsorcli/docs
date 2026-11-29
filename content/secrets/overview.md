---
title: Overview
description: Put secret() references in Terraform inputs, values.yaml, .env files, or Kubernetes Secrets. Learn when Windsor decrypts them and where the values go.
---

Windsor supports importing secrets from secure vaults. Both SOPS and 1Password are currently supported. Secrets may be referenced in templates, allowing sensitive values to be passed securely into both Terraform inputs and injected as Kubernetes secrets.

Secrets providers are configured in a context's `values.yaml` file under the `secrets:` key.

Each provider has its own configuration block. This context turns on SOPS and declares a single 1Password vault:

```yaml
# contexts/local/values.yaml
secrets:
  sops:
    enabled: true
  onepassword:
    vaults:
      development:
        url: my-company.1password.com
        name: Development
```

A context can use several providers and vaults at once. Windsor resolves a reference when a command needs the value, and does not write unencrypted sensitive values to disk. [SOPS](sops.md) covers using encrypted secrets files, and [1Password](1password.md) covers vaults and sign-in.

## Write a reference

You can reference secrets from most Windsor managed files including the `values.yaml` and `blueprint.yaml`. The form of the secrets reference is as follows:

```text
${secret("<vault>", "<item>", "<field>")}
```

Depending on the provider, fields take on slightly different meanings. For SOPS, only two fields are used: `sops` and the dot-path of a key. See [Reference a key](sops.md#reference-a-key) for SOPS and [Reference an item](1password.md#reference-an-item) for 1Password.

The following example injects secrets directly into your environment, with two examples from SOPS and 1Password respectively:

```yaml
environment:
  DB_PASSWORD: ${secret("sops", "database.password")}
  STRIPE_KEY: ${secret("development", "stripe", "api_key")}
```

If you reference a vault that is non-existent or not configured properly, the variable holds an error marker instead of a value. `windsor env --decrypt` shows it, as described in [Troubleshooting](#troubleshooting):

```text
No secrets provider handles the vault "sops".
```

## Where to use a secret

A reference can go in five places:

- [Terraform inputs](#terraform-inputs) in a facet or `blueprint.yaml`
- [Values in values.yaml](#values-in-valuesyaml), for a property that the blueprint marks `sensitive`
- [Provider credentials in terraform/.env](#provider-credentials-in-terraformenv)
- [Shell environment](#shell-environment), through `environment:` or `contexts/<context>/.env`
- [Kubernetes Secrets](#kubernetes-secrets) on a flux system

### Terraform inputs

Terraform input variables can be marked as `sensitive` and will accept and mask sensitive inputs. Windsor can pipe secrets directly into Terraform commands using just-in-time environment variable injection as `TF_VAR_sensitive_input` values. For example, in a facet or `blueprint.yaml` file:

```yaml
terraform:
- path: example/my-app
  inputs:
    api_token: ${secret("development", "stripe", "api_key")}
```

When a `windsor apply` command applies Terraform's `example/my-app` component, it passes `TF_VAR_api_token=<unencrypted value>` to the Terraform process. Your own shell gets the variable only from the [shell hook](../contexts/environment-injection.md#set-up-the-shell-hook), while your working directory is `terraform/example/my-app`.

### Values in values.yaml

Inputs to a blueprint can be marked as sensitive in the `schema.yaml`. These values may then reference and pass secrets into the facet composition phase. Facets map these secrets to Terraform sensitive inputs and Kubernetes secrets. For example, the Hetzner provider gets its API key via the `values.yaml` as follows:

```yaml
# contexts/production/values.yaml
hetzner:
  token: ${secret("development", "hetzner", "token")}
```

### Provider credentials in terraform/.env

You can write `.env` files in the context folder to set contextual environment variables, as described in [Terraform folders and tfvars](../contexts/environment-injection.md#terraform-folders-and-tfvars). These files can also accept secrets references. To inject a credential into Terraform, you could create a `contexts/production/terraform/.env` file and include the following:

```text
VSPHERE_PASSWORD=${secret("development", "vsphere", "password")}
```

> [!NOTE]
> `.env` files are included in the `.gitignore` file by default, and should be created with file mode `0600`. You will be warned otherwise:

```text
Warning: contexts/local/terraform/.env is readable by group/other; it may contain credentials. Consider running: chmod 600 contexts/local/terraform/.env
```

### Shell environment

Environment variables may also be configured directly in the `values.yaml` file. In this case, secrets references work as follows:

```yaml
# contexts/local/values.yaml
environment:
  DB_PASSWORD: ${secret("sops", "database.password")}
```

> [!WARNING]
> Injecting secrets as environment variables is not recommended. Where possible, use more direct methods such as Terraform inputs or Kubernetes secrets.

### Kubernetes Secrets

You can map secrets from a provider directly to a Kubernetes secret on a [flux system](../blueprints/flux-systems.md). In either a facet or a `blueprint.yaml`, the following entry creates a Secret named `hetzner-dns` in the `system-pki` namespace:

```yaml
flux:
- name: pki
  secrets:
    hetzner-dns:
      namespaces: [system-pki]
      data:
        token: ${secret("development", "hetzner", "token")}
```

Windsor resolves the reference when it applies the blueprint, and it never writes the value to a file. Without `namespaces:`, the Secret goes to the one namespace that the system's kustomization creates. [Kubernetes Secrets](../blueprints/facets.md#kubernetes-secrets) covers the Secret types.

### Kustomize substitutions

Do not put a secret in a Kustomize `substitutions:` entry. Windsor writes substitutions to a ConfigMap, which is plain text, so it rejects a facet substitution that references a `sensitive` property:

```text
error: Substitution "hcloud_token" references sensitive property "hetzner.token".
hint: Move the value to the secrets: key of the flux system. Windsor writes a plaintext substitution to a ConfigMap.
```

Windsor does not check a `secret()` call in a substitution, or a substitution in the context's own `blueprint.yaml`. Use a [Kubernetes Secret](#kubernetes-secrets) for those values instead.

Windsor guards secrets in other places too. It never writes a resolved value to [`terraform.tfvars`](#where-the-value-goes), it [masks](#masking) resolved values in its output, and it refuses a plaintext [`secrets.yaml`](sops.md#file-names). Git ignores `.env` through `contexts/<context>/.gitignore`, and Windsor warns when other users can read a `.env` file.

## Troubleshooting

If secrets fail to render properly, this is indicated at runtime or, if injected into your environment, will be indicated on the value itself. If using the Windsor hook, you can investigate using the following:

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

The shell hook reports either kind of failure at your prompt:

```text
windsor: environment loaded with errors in API_KEY. Run 'windsor env --verbose' for details.
```

Run `windsor env --verbose` to show the failing expression for each error marker.

## Choosing a provider

If you would like a quick and cheap way to securely store secrets in git, look into [SOPS](sops.md). If you are already a [1Password](1password.md) user, it's the one to use and tends to be operationally simpler than SOPS. Otherwise, you may inject sensitive values as environment variables on your own.

## Under the hood

```mermaid
flowchart LR
  subgraph Config["Config files"]
    Refs["values.yaml · blueprint.yaml<br/>.env · terraform/.env<br/>secret() references"]
  end
  subgraph Windsor["Windsor"]
    Cmd["plan · apply · up · bootstrap · exec<br/>shell hook"]
  end
  subgraph Stores["Secret stores"]
    SOPS[("SOPS file<br/>decrypted in memory")]
    OP[("1Password<br/>op CLI or SDK")]
  end
  subgraph Dest["Receives the value"]
    TF["Terraform process<br/>its own TF_VAR_name and env"]
    Env["Shell<br/>environment and .env variables"]
    K8s["Kubernetes Secret<br/>flux system secrets"]
  end
  Tfvars["terraform.tfvars<br/>comment only"]
  State["Terraform state<br/>when a resource uses the value"]
  Out["Command output<br/>shown as ********"]

  Refs -->|read| Cmd
  Cmd -->|decrypt| SOPS
  Cmd -->|fetch| OP
  Cmd --> TF
  Cmd --> Env
  Cmd -->|up · bootstrap| K8s
  Cmd -.->|no value| Tfvars
  TF --> State
  TF --> Out
```

### When Windsor decrypts

Windsor decrypts sensitive values conservatively and only in moments when they are needed. Part of the responsibility of helping limit scope lies with the blueprint author, ensuring sensitive inputs are marked `sensitive` and map directly to the components that need them.

The main Windsor lifecycle commands, including `plan`, `apply`, `up`, `destroy`, `bootstrap`, and `install`, resolve a component's inputs when they reach that component, and pass them only to that component's Terraform process as `TF_VAR_<input>`. Every Terraform process also receives `terraform/.env`, for provider credentials. Values in `environment:` and `contexts/<context>/.env` apply everywhere: your shell, `windsor exec`, every Terraform process, and every other tool Windsor runs. `up` and `bootstrap` also resolve each Kubernetes Secret's references before the first Terraform apply, so a missing item stops the run before anything changes.

`windsor exec` decrypts the references in `environment:` and `.env`, and passes the values to the command it runs. `windsor env` prints `********` for each reference unless you add `--decrypt`. The [shell hook](../contexts/environment-injection.md#set-up-the-shell-hook) runs `windsor env --decrypt --hook`, which injects the values into your shell's session.

Composing the blueprint leaves each `secret()` call as written, so `windsor show blueprint` prints the reference:

```yaml
- path: example/my-app
  inputs:
    api_token: ${secret("sops", "database.password")}
```

### Where the value goes

Terraform variables files (`*.tfvars`) are generated on-the-fly during a blueprint deployment. These files do not receive sensitive values, so no secrets are written to file. Terraform only receives secrets as environment variables like `TF_VAR_sensitive_input`.

If secrets are wired into Terraform resources, these values may also be stored in the Terraform backend state. It is suggested to use secure, encrypted Terraform backends. On AWS, Azure, and GCP, core provisions an encrypted bucket or storage account for state by default. On other platforms, state is a local file at `.windsor/contexts/<context>/.tfstate/<module>/terraform.tfstate`.

In place of each input that holds a reference, the generated file has a comment. For a variable that the module declares `sensitive = true`, the comment reads `(sensitive)`; for any other variable, it reads `null`:

```text
# api_token = "(sensitive)"

# plain_token = null
```

### Caching

To keep from re-fetching secrets from the backend, values you wish to inject as context level environment variables are not retrieved if they are already present. Consequently, if you change a secret value, you may need to force a refresh. To do so, set the `NO_CACHE` environment variable as follows:

```bash
export NO_CACHE=1
```

Every prompt fetches again until you run `unset NO_CACHE`. The cache also applies to commands you run from that shell: `windsor plan`, `windsor apply`, and `windsor exec` reuse the values the hook exported. Prefix one command with `NO_CACHE=1` to fetch new values for that run only. `windsor env` without `--hook` never uses the cache.

### Masking

All outputs from the CLI are actively scrubbed for sensitive data. If a secret value is present, its output is redacted with `********`.

```text
Changes to Outputs:
  + plain_token     = "********"
  + plain_token_b64 = "cm90YXRlZC1wYXNzd29yZA=="
```

> [!WARNING]
> Converting a sensitive value to a base64 encoded string risks exposing sensitive values. Ensure that Terraform input values and schema are marked `sensitive` where applicable.
