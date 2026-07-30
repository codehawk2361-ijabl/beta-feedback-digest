# Beta Feedback Digest

> Cluster raw **beta / early-access** feedback into themes, severity, backlog candidates, and honest sample limits.

**中文简介：** 内测反馈主题简报 + backlog 候选 — 详见 [README.zh.md](./README.zh.md).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

## What this skill does

- Clusters feedback into **≤7 themes** (default)  
- Separates **loud vs severe**  
- Proposes **P0/P1/park** backlog items  
- States **n, bias, limits**  

## Install

```bash
npx skills add <github-user>/<repo> --skill beta-feedback-digest
```

Local monorepo: `skills/beta-feedback-digest/`.

## Options

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `horizon` | `weekly` · `milestone` · `ad-hoc` | `weekly` |
| `max_themes` | `5` · `7` · `10` | `7` |
| `include_quotes` | `true` · `false` | `true` |
| `audience` | `pm-eng` · `exec` · `beta-community` | `pm-eng` |

## When to use

| Use | Don't |
|-----|--------|
| Weekly beta prioritization | Fake statistical claims |
| Pre-GA triage | Unconsented public quotes |
| Input to PRD / changelog | Auto social posting |

## Deliverable

Theme digest + backlog candidates + limits + next questions.

## Example

See `../../output/samples/beta-feedback-digest-example-01.md`.

## License

MIT
