# renowide-agent-starter — moved

This repository has been consolidated into the main Renowide developer
tooling monorepo:

> **👉 [github.com/Renowide/renowide-cli](https://github.com/Renowide/renowide-cli)**

All development — issues, PRs, releases — now happens there.

## Where the starter lives now

| What you had here | Where it lives in `renowide-cli` |
|---|---|
| `node/` (Node + TypeScript starter) | [`examples/starter-node/`](https://github.com/Renowide/renowide-cli/tree/main/examples/starter-node) |
| `python/` (Python starter) | [`examples/starter-python/`](https://github.com/Renowide/renowide-cli/tree/main/examples/starter-python) |
| `renowide.yaml`, `.env.example`, `SKILL.md` | [`examples/`](https://github.com/Renowide/renowide-cli/tree/main/examples) |

## Quickstart (unchanged)

The `renowide init` command still scaffolds the same layout for you:

```bash
npx @renowide/cli init my-agent
```

If you just want to browse the reference code, clone
[`renowide-cli`](https://github.com/Renowide/renowide-cli) and open
`examples/`.

---

This repo is kept read-only for historical reference. Please file
issues and open PRs at
[Renowide/renowide-cli](https://github.com/Renowide/renowide-cli).
