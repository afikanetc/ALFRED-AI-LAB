# Security and operating rules

- Never commit passwords, API keys, access tokens, private keys, VPN subscription URLs, client configuration files or personal data.
- Use environment variables or a dedicated secret manager for credentials.
- Review install scripts and dependency manifests before execution.
- Run experimental AI agents and third-party workflows in isolated environments.
- Require explicit approval before destructive commands, publishing, payments, production deployment or changes to user data.
- Pin versions for reproducible deployments and document update/rollback procedures.
- Check the license of source code, model weights, datasets and generated assets separately.
