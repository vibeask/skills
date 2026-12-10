# Security policy

## Supported versions

The latest commit on the default branch is the supported version. The plugins connect to the VibeAsk service at https://vibeask.io.

## Reporting

Report a vulnerability privately through https://vibeask.io/contact. Do not include credentials, private media, personal data, exploit payloads, or Customer or Participant records in a public issue.

## Scope boundaries

This repository holds plain JSON and Markdown with no code: plugin manifests, the MCP server's address, and, once the CLI is released, the Skill. The MCP server signs in with the user's own VibeAsk account. Nothing here may instruct an agent to:

- create Human Approval, fund a wallet, raise a Study ceiling, or request a payout;
- treat a host's approval prompt or an agent token as VibeAsk Human Approval;
- connect directly to a VibeAsk database, storage bucket, provider, or internal service;
- print or store tokens, private paths, or private comments;
- present AI feedback as Human feedback, or add the two together.
