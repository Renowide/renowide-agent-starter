# Security Policy

## Reporting a vulnerability

This repository is a **template / starter kit**. If you find a
vulnerability in the template itself (e.g. insecure default config,
sample code that leaks secrets), email **security@renowide.com**.

If you have deployed an agent based on this starter and found an issue
in your own deployment, that is your responsibility to patch.

If you found an issue in the Renowide platform or SDK:

- Platform: https://renowide.com/security
- SDK:      https://github.com/Renowide/renowide-agent-sdk/blob/main/SECURITY.md

## What is in scope here

- `renowide.yaml` schema examples
- `node/` and `python/` scaffolds in this repo
- Default `.env.example` (must stay empty / placeholder-only)

## What is out of scope

- `@renowide/agent-sdk` (report upstream)
- `@renowide/cli` (report upstream)
- Your forked/customised agent — you own its security
