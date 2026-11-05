# 🗝️ Envilder wiki

**One secret mapping for local dev, CI/CD, and runtime.** Define secrets once in `envilder.json`
and resolve them consistently from AWS SSM Parameter Store or Azure Key Vault.

> 📖 The full, up-to-date documentation lives at **[envilder.com/docs](https://envilder.com/docs/getting-started/)**.
> This wiki is a map to it, plus answers to common questions.

## Start here

| I want to... | Go to |
| --- | --- |
| Try Envilder in 2 minutes | [Getting started](https://envilder.com/docs/getting-started/) |
| Write an `envilder.json` | [Map file reference](https://envilder.com/docs/map-file/) |
| Generate a `.env` file | [`envilder pull`](https://envilder.com/docs/cli/pull/) |
| Run my app without a `.env` file | [`envilder exec`](https://envilder.com/docs/cli/exec/) |
| Upload local values to my cloud | [`envilder push`](https://envilder.com/docs/cli/push/) |
| Check every secret exists before a deploy | [`envilder validate`](https://envilder.com/docs/cli/validate/) |
| Load secrets in CI/CD | [GitHub Action](https://envilder.com/docs/github-action/) |
| Load secrets at app startup | [.NET](https://envilder.com/docs/sdks/dotnet/) · [Python](https://envilder.com/docs/sdks/python/) · [Node.js](https://envilder.com/docs/sdks/nodejs/) |
| Set up my cloud provider | [AWS SSM](https://envilder.com/docs/providers/aws-ssm/) · [Azure Key Vault](https://envilder.com/docs/providers/azure-key-vault/) |
| See runnable examples | [envilder-examples](https://github.com/macalbert/envilder-examples) |

## 60-second version

```json
{
  "API_KEY": "/myapp/prod/api-key",
  "DB_PASSWORD": "/myapp/prod/db-password"
}
```

```bash
npx envilder                     # writes .env from envilder.json
npx envilder exec -- npm run dev # or run a command with the secrets in memory
npx envilder validate            # check the map file and that every secret exists
```

## More

- ❓ [[FAQ]]: what Envilder is (and is not), providers, rotation, `.env` vs. in-memory
- 🗺️ [[Roadmap]]: what is shipped and what is next
- 🤝 [[Contributing]]: how to help
- 📝 [Changelog](https://envilder.com/changelog/) · 🔐 [Security policy](https://github.com/macalbert/envilder/blob/main/docs/SECURITY.md)
