# ❓ FAQ

### Is Envilder a secrets manager?

No. It does not replace Vault, Infisical, Doppler, AWS SSM, or Azure Key Vault: it works on top of
the last two. Envilder does not store secrets, proxy requests, or add a SaaS control plane. Your
cloud provider stays the source of truth; Envilder is the mapping and resolution layer.

### Which providers are supported?

AWS SSM Parameter Store (the default) and Azure Key Vault. GCP Secret Manager is on the [[Roadmap]].

### Can I use my own secret store, or a fake in tests?

In the runtime SDKs (1.2+), yes: pass any provider to the fluent builder with `withSecretProvider()`
(`with_secret_provider()` in Python, `WithSecretProvider()` in .NET). The map file and contract
validation work as usual. See the [custom provider guide](https://envilder.com/docs/providers/custom/) and the
[runnable examples](https://github.com/macalbert/envilder-examples#bring-your-own-secret-store-a-custom-provider).
The CLI and the GitHub Action support AWS SSM and Azure Key Vault only.

### How do I choose the provider?

Add a `$config` section to `envilder.json`:

```json
{
  "$config": { "provider": "azure", "vaultUrl": "https://my-vault.vault.azure.net" },
  "API_KEY": "myapp-prod-api-key"
}
```

CLI flags and GitHub Action inputs override `$config`, which overrides the defaults (AWS).
See the [map file reference](https://envilder.com/docs/map-file/).

### Why do my Azure secret names change?

Key Vault names only allow letters, digits, and hyphens. Envilder normalizes them: slashes and
underscores become hyphens, so `/myapp/db/password` becomes `myapp-db-password`.

### Do I need a `.env` file?

No. Use [`envilder exec`](https://envilder.com/docs/cli/exec/) to run any command with the secrets in its environment
(nothing written to disk), or a runtime SDK to load them in memory at startup.

### How does secret rotation work?

Rotate the value in your cloud provider and keep the same name in `envilder.json`. A generated
`.env` updates the next time Envilder runs; runtime consumers must restart or resolve again.

### How do I use multiple AWS accounts?

Set `"profile"` in `$config` (or pass a profile on the CLI) to pick the AWS CLI profile.

### Can I get autocomplete for `envilder.json`?

Yes. It is optional: add `"$schema": "https://envilder.com/schema/map-file.v1.json"` to the file to get IDE autocomplete and validation.

### What do I need installed?

Node.js v22.12+ for the CLI, plus credentials with read access to your provider. See the
[requirements](https://github.com/macalbert/envilder/blob/main/docs/requirements-installation.md).

### Can AI coding assistants read the docs?

Yes. Envilder is on [Context7](https://context7.com/macalbert/envilder): add `use context7` to
your prompt, or reference `/macalbert/envilder`.
