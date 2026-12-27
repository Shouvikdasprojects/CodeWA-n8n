# Contributing to CodeWA n8n Nodes

Thank you for helping improve **@shouvikdasprojects/n8n-nodes-codewa**! Every contributor is automatically credited in the [Contributors section](./README.md#-contributors) once a pull request is merged.

## How to Contribute

1. Fork [Shouvikdasprojects/CodeWA-n8n](https://github.com/Shouvikdasprojects/CodeWA-n8n) and create a branch from `main`.
2. Make your changes and add or update tests in `test/`.
3. Rebuild and run the checks:
   ```bash
   npm run build
   npm run lint
   npm test
   ```
   *(Commit the updated `dist/` directory so GitHub installs stay in sync.)*
4. Use [Conventional Commits](https://www.conventionalcommits.org/) for PR titles (`feat: ...`, `fix: ...`).
5. Open a pull request describing what changed and the CodeWA version you tested against.

## Ground Rules

- Follow our [Code of Conduct](./CODE_OF_CONDUCT.md).
- Report security issues privately per [SECURITY.md](./SECURITY.md).
- Never commit API keys, webhook secrets, or personal phone numbers.
