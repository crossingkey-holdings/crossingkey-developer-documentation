# Security Policy

## Reporting a vulnerability

Do not disclose suspected vulnerabilities, credentials, customer data, or sensitive operational details in public issues or pull requests. Use the private contact route published on https://crossingkeyintelligence.com to request a secure reporting channel.

Include the affected repository and revision, a concise impact description, and reproduction details that do not expose third-party data. Do not probe systems without explicit authorization.

## Public repository boundary

Never commit API keys, access tokens, passwords, private keys, signing material, session cookies, production environment files, database exports, customer records, private hostnames, privileged access URLs, internal runbooks, or unreleased proprietary source.

Use environment variables or the hosting provider's secret manager for runtime credentials. Example files must contain placeholder names and non-sensitive values only.

## Incident response

If a credential may have been exposed, revoke or rotate it with its issuer immediately. Removing a value from the latest commit does not remove it from Git history, forks, caches, or clones. Review history cleanup separately after rotation.

## Scope

This policy applies to this public repository. It does not authorize testing production services or other CrossingKey systems.
